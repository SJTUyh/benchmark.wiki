# Harbor 如何接入 Agent

下面我围绕"agent 是怎么接入到 harbor 体系里"逐层拆开。

## 1. 抽象层：`BaseAgent`

入口是 [agents/base.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/base.py)。所有 agent 都继承 `BaseAgent(ABC)`，核心契约只有 4 个方法 + 1 个 hook：

```python
class BaseAgent(ABC):
    SUPPORTS_ATIF: bool = False          # 是否支持 ATIF 轨迹格式
    SUPPORTS_WINDOWS: bool = False       # 是否支持 Windows 容器

    def __init__(self, logs_dir, model_name=None, logger=None,
                 mcp_servers=None, skills_dir=None, extra_env=None, ...)

    @abstractmethod
    def name() -> str                     # AgentName 枚举值

    @abstractmethod
    def version() -> str | None

    @abstractmethod
    async def setup(self, environment: BaseEnvironment) -> None

    @abstractmethod
    async def run(self, instruction, environment, context: AgentContext) -> None

    def populate_context_post_run(self, context: AgentContext) -> None  # 钩子，可选
```

四个 hook 含义：

- **`setup(environment)`** —— 装环境：在容器内安装 agent 二进制、注册 MCP、写配置文件等。一次 trial 跑一次。
- **`run(instruction, environment, context)`** —— 真正让 agent 开始解题。Trial 在调用前后会发 `AGENT_START` / `AGENT_END` hook，调用本身受 `asyncio.wait_for(..., timeout)` 保护。
- **`populate_context_post_run(context)`** —— 在 agent 跑完、日志同步到 host 之后被调用。Agent 拿到自己的日志/轨迹文件，反向回填 token 消耗、cost、rollout 详情等。
- **`extra_env` / `mcp_servers` / `skills_dir`** —— Trial 传给 agent 的扩展资源，agent 在 `setup()` 时把它们灌进容器里。

`logs_dir` 是 agent 唯一需要关心的 host 路径，Trial 在启动时把它指向 `trial_dir/agent/`（与容器内 `/logs/agent` 通过 bind mount 一一对应）。

## 2. `AgentConfig`：agent 的配置载体

[AgentConfig](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/models/trial/config.py#L61) 是 Pydantic 模型，定义"这次跑用哪个 agent、怎么跑"。核心字段：

| 字段 | 含义 |
|---|---|
| `name` / `import_path` | 二选一：内置名（`AgentName` 枚举） 或 `module.path:Class` 自定义类 |
| `model_name` | 模型名，解析成 `provider/name` 两段 |
| `n_concurrent` | per-agent 并发上限（语义小于 `n_concurrent_trials`） |
| `concurrency_group` | 共享并发池的名字 |
| `override_timeout_sec` / `max_timeout_sec` / `override_setup_timeout_sec` | 覆盖 task 里的默认超时 |
| `kwargs` | 透传给 agent 构造函数的自定义参数 |
| `env` | 注入容器的环境变量 |
| `mcp_servers` | 任务级 + agent 级的 MCP 服务配置 |
| `skills` | 技能目录（local path / git URL / `org/name[@ref]` 简写） |
| `include_logs` / `exclude_logs` | agent 日志的 glob 过滤 |

`concurrency_key` 属性把除 `concurrency_group` 之外的字段序列化+SHA256，得到一个 agent 配置的"指纹"——同指纹的 agent 共享一把 semaphore。

`--agent` CLI 参数实际绑定到这个 `AgentConfig` 列表，允许多 agent 配比评估。

## 3. `AgentFactory`：agent 类的注册与创建

[agents/factory.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/factory.py) 维护一张 `AgentName → import_path` 的映射表（约 30+ 个内置 agent）：

```python
AgentName.CLAUDE_CODE  → "harbor.agents.installed.claude_code:ClaudeCode"
AgentName.TERMINUS_2   → "harbor.agents.terminus_2:Terminus2"
AgentName.NOP          → "harbor.agents.nop:NopAgent"
AgentName.ORACLE       → "harbor.agents.oracle:OracleAgent"
AgentName.ACP          → "harbor.agents.installed.acp:AcpAgent"
... (codex, cursor, aider, openhands, opencode, dspy_rlm …)
```

创建流程（[create_agent_from_config](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/factory.py#L126)）：

1. 解析 `name` vs `import_path`；ACP registry 简写（`acp/<spec>`）单独走分支。
2. 用 `import_class("module.path:ClassName")` 动态加载类。
3. `agent_class(logs_dir=..., model_name=..., **kwargs, **config.kwargs)` 实例化。
4. `extra_env` 通过 `resolve_env_vars` 解析变量引用。

> 这意味着 **任何继承 `BaseAgent` 的 Python 类都能直接接入**——只要在 sys.path 上，写 `--agent my_pkg.my_mod:MyAgent` 即可，无需改 harbor 源码。

## 4. 两种 agent 实现范式

### 4.1 In-Container CLI agent：`BaseInstalledAgent`

[agents/installed/base.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/installed/base.py) 是另一层抽象，面向"在容器内跑一个命令行工具"的 agent（Claude Code、Codex、Aider、Cursor CLI……）。它在 `BaseAgent` 之上加了三类声明式描述符：

```python
class BaseInstalledAgent(BaseAgent, ABC):
    CLI_FLAGS: ClassVar[list[CliFlag]]     # 描述 --max-turns=5 之类的 CLI 参数
    ENV_VARS:  ClassVar[list[EnvVar]]      # 描述要 export 的环境变量
    ERROR_PATTERNS: ClassVar[list[ErrorPattern]]  # 失败时把 stderr 分类成具体异常
```

#### 4.1.1 `CliFlag` / `EnvVar`：声明式参数映射

```python
CliFlag(kwarg="max_turns", cli="--max-turns", type="int",
        env_fallback="CLAUDE_CODE_MAX_TURNS")

EnvVar(kwarg="max_thinking_tokens", env="MAX_THINKING_TOKENS", type="int")
```

`__init__` 自动从 `kwargs` / `os.environ` / `default` 三层优先级取值并强制类型转换。`build_cli_flags()` 把所有 flag 拼成 `claude --max-turns 5 --effort high` 字符串。**改 agent 行为不需要改 Trial 框架**——只要在 agent 类里加一行 `CliFlag(...)` 就行。

#### 4.1.2 `ERROR_PATTERNS` → 失败分类

```python
ERROR_PATTERNS = [
    ErrorPattern(r"rate.?limit", ApiRateLimitError),
    ErrorPattern(r"specified API usage limits", ApiUsageLimitError),
    ErrorPattern(r"Could not resolve host", NetworkConnectionError),
    ...
]
```

`exec()` 执行命令时若返回非零，按 `ERROR_PATTERNS` 顺序用 regex 扫 stdout+stderr，匹配第一个就 raise 对应异常。Trial 的 retry 策略据此只对 `ApiRateLimitError` / `NetworkConnectionError` 等"可重试"错误重试，不会无脑重试 bug。

#### 4.1.3 `install()` vs `setup()`

- `BaseInstalledAgent.install(env)` 是抽象方法，子类实现"具体怎么装"（如 ClaudeCode 走 `curl -fsSL ... | bash`）。
- `BaseInstalledAgent.setup(env)` 是模板方法：先建 `/installed-agent` 目录、写 `logs_dir/setup/`，再 `await self.install(env)`，最后如果 `version` 是 None 就执行 `get_version_command()` 自动探测。

#### 4.1.4 ClaudeCode 完整链路

[ClaudeCode.run()](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/installed/claude_code.py#L1287) 是这个范式的范例——所有逻辑都打包进一个 shell 命令：

```python
# 1) 拼 env：API key / OAuth / Bedrock / 自定义 base_url
# 2) 解析 model_name（剥离 provider 前缀）
# 3) 准备 CLAUDE_CONFIG_DIR = /logs/agent/sessions
# 4) 准备 setup_command：建目录 + 写 skills + 写 memory + 写 .mcp.json
# 5) 把 CLI_FLAGS 拼成 --max-turns 5 --effort high ...
await self.exec_as_agent(env,
    'export PATH="$HOME/.local/bin:$PATH"; '
    f'claude --verbose --output-format=stream-json {flags}'
    f'--print -- {escaped_instruction} 2>&1 </dev/null | tee '
    f'/logs/agent/claude-code.txt')
```

`@with_prompt_template` 装饰器负责在调用前把 `instruction` 通过 `prompt_template_path` 渲染一遍，常见的用法是套个 `<task>...</task>` 包装。

### 4.2 In-Process agent：直接继承 `BaseAgent`

Terminus 2、Nop、Oracle、DSPy RLM、Computer 1 这类 agent 不依赖外部 CLI，直接在 Python 进程里执行 LLM 调用或别的逻辑。

- [NopAgent](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/nop.py) —— 空操作，常用于冒烟测试。`SUPPORTS_WINDOWS=True`。
- [OracleAgent](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/oracle.py) —— 把 task 自带的 `solution/solve.sh` 复制进容器里执行（用 `environment.exec`），验证 task 本身是否可解。常用于调试 + 设置 baseline 分数。`SUPPORTS_WINDOWS=True`。
- [Terminus2](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/terminus_2/terminus_2.py) —— 通过 `harbor.llms`（LiteLLM / Tinker 后端）直接调 LLM，在容器里开 tmux 跑命令。它把终端交互解析成 ATIF 轨迹，token/费用通过 Chat 对象实时累计到 `AgentContext`。

## 5. Trial 怎么把 agent 串起来

整个接入路径在 [Trial](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/trial/trial.py) 里。

### 5.1 初始化 agent

[`Trial._init_agent()`](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/trial/trial.py#L728) 负责"接上 agent"：

```python
mcp_servers = merge(task.config.environment.mcp_servers, config.agent.mcp_servers)
self.agent = AgentFactory.create_agent_from_config(
    self.config.agent,
    logs_dir=self.paths.agent_dir,         # ← trial_dir/agent/，与容器 /logs/agent 对应
    logger=self.logger,
    mcp_servers=list(mcp_servers.values()) if mcp_servers else None,
    skills_dir=self._effective_skills_dir,  # /harbor/skills 或 task 指定的
)
self.agent.session_id = f"{self.config.trial_name}__agent"   # 容器侧的人类可读 ID
self.agent.context_id = self._id                            # = trial 的 UUID
```

`Oracle` 这种特殊 agent 还会拿到 `task_dir` 和 `trial_paths`，方便它直接读 `solution/` 和写 `oracle.txt`。

### 5.2 环境就绪 + 装 agent

```python
# Trial._prepare()
await self._setup_agent_environment()     # 起容器 + healthcheck
await self._upload_injected_skills()      # 灌入 skills/
with self.agent_environment.with_default_user(task.config.agent.user):
    await self._setup_agent()             # agent.setup(env)，受 setup_timeout 保护
self.result.agent_info = self.agent.to_agent_info()   # 写 AgentInfo(name, version, model_info)
```

`_setup_agent()` 还会校验 `SUPPORTS_WINDOWS`：如果 task 是 Windows 容器而 agent 不支持，**fail fast**。

### 5.3 核心：`Trial._run_agent_phase()`

[这是 agent 真正被调用的地方](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/trial/trial.py#L415)：

```python
async def _run_agent_phase(self, *, target, instruction, timeout_sec, user, step_cfg=None):
    await self._emit(TrialEvent.AGENT_START)
    target.agent_result = AgentContext()
    target.agent_execution = TimingInfo(started_at=self._now())

    try:
        plan = self._network_plan(step_cfg)                       # agent 阶段网络策略
        with self.agent_environment.with_default_user(user):       # 切到任务声明的用户
            async with self._phase_network_policy(...):            # 动态切网络（NO_NETWORK 等）
                with self.agent_environment.scoped_exec_env(self.agent.extra_env):  # 注入 agent env
                    with self._log_context("agent", env, step_name):               # 流式日志回调
                        await asyncio.wait_for(
                            self.agent.run(                       # ★ 调用 agent
                                instruction=instruction,
                                environment=self.agent_environment,
                                context=target.agent_result,      # ★ agent 把 token 写进这里
                            ),
                            timeout=timeout_sec,
                        )
    except asyncio.TimeoutError as exc:
        raise AgentTimeoutError(...)
    finally:
        target.agent_execution.finished_at = self._now()
        await self._emit(TrialEvent.AGENT_END)
```

**几个关键包裹**：

1. **超时控制**：`asyncio.wait_for(timeout)` 强杀。Trial 默认用 `task.config.agent.timeout_sec`，可被 `AgentConfig.override_timeout_sec` 覆盖。
2. **网络策略切换**：`NO_NETWORK` / `ALLOWLIST` / `PUBLIC` 通过 `_phase_network_policy()` 动态切（要求环境支持 `dynamic_network_policy`）。
3. **环境变量作用域**：`scoped_exec_env(extra_env)` 用 `contextvars.ContextVar` 保证 agent env 只在 `agent.run()` 期间生效，不污染 verifier 阶段。
4. **默认用户**：`with_default_user(task.config.agent.user)` 把容器默认用户切到 task 声明的 agent user；agent 后续 `environment.exec()` 不传 `user` 时自动用这个。
5. **流式日志**：`scoped_output_callback` 接收 exec 输出的 chunk 转发给所有 `add_log_callback` 的订阅者，实现 UI 实时刷。
6. **上下文注入**：`target.agent_result` 是一个 `AgentContext`（Pydantic），agent 在跑的过程中就能往里写 `n_input_tokens` / `cost_usd` / `metadata`；即使 agent 被 timeout 强杀，已经写进去的指标不会丢。

### 5.4 跑完：拉日志 + 反向回填

`SingleStepTrial._run_agent()` 的 `finally` 块里：

```python
finally:
    await self._sync_agent_output(self.result)   # 下载日志 + 调 populate_context_post_run
```

`_sync_agent_output` → `_download_agent_logs()`：

```python
if self.agent_environment.capabilities.mounted:
    await self.agent_environment.prepare_logs_for_host()  # 仅修正权限
    return
# 否则用 download_dir / download_dir_filtered 把容器内 /logs/agent 拉回 host
```

然后 `_populate_agent_context(agent_result)` 在 `agent_result.is_empty()`（即 agent 没在跑的过程中写 token）时调 `agent.populate_context_post_run(agent_result)`，让 agent 解析自己的日志反算 token 成本。ClaudeCode 就用这个钩子把 `claude-code.txt` + `sessions/*.jsonl` 转成 `trajectory.json`（ATIF v1.7），同时把 `total_cost_usd` 填回 `AgentContext.cost_usd`。

## 6. Agent → Environment → Container 的完整数据通路

```
Trial.init  ──▶  AgentFactory.create
                 │
                 ▼
        ┌──────────────────┐        bind mount          ┌─────────────────┐
        │ self.agent       │  ◀────────────────────────▶ │ 容器内 /logs/   │
        │  .logs_dir =     │     /logs/agent ↔ host     │  agent/         │
        │  trial_dir/agent │                            │  ├ trajectory   │
        └──────────────────┘                            │  ├ sessions/    │
                │                                       │  ├ claude-code  │
                │ agent.run(env, instruction, ctx)     │  └ setup/       │
                ▼                                       └─────────────────┘
        ┌──────────────────┐
        │ 调用 env.exec()  │ ──▶ docker exec / daytona exec / modal exec ...
        │ (或 LLM API)     │
        └──────────────────┘
                │
                │ stdout/stderr
                ▼
        scoped_output_callback(emit)
                │
                ▼
        registered log callbacks (viewer / CLI progress)
```

**`logs_dir` 与容器内路径的双向映射**是整套机制的核心：

| Host 路径 | 容器内路径 | 谁在写 |
|---|---|---|
| `trial_dir/agent/` | `/logs/agent` | agent 自己（trajectory.json / session.jsonl …） |
| `trial_dir/verifier/` | `/logs/verifier` | verifier（reward.txt） |
| `trial_dir/artifacts/` | `/logs/artifacts` | agent 主动 publish 的产物 |

由于是 bind mount，agent 任何 write 立即可见——CLI / viewer / 文件 watcher 都能"实时"看到。

## 7. 实时刷新落盘与分数的全链路

```text
       ┌─────── agent 进程（容器内） ────────┐
       │ claude … 2>&1 | tee claude-code.txt│  ←─── 写到 /logs/agent/（bind mount）
       └─────────────────┬───────────────────┘
                         │ 任何 write
                         ▼
                 host 的 trial_dir/agent/  ←────────┐
                         │                          │ 实时可读
                         ▼                          │
       ┌───────── Trial 跑完 ──────────┐            │
       │ _sync_agent_output           │            │
       │   ↓ _download_agent_logs     │ (云端环境) │
       │   ↓ populate_context_post_run│            │
       │ result.json  ←── 写入 trial_dir/         │
       └─────────────┬─────────────────┘            │
                     │                             │
                     │ 触发 TrialEvent.END         │
                     ▼                             │
       ┌─────────── Job 监听 ─────────────┐        │
       │ _on_trial_completed              │        │
       │   ↓ _live_rewards.append         │        │
       │   ↓ _refresh_metrics_for_eval    │        │
       │   ↓ asyncio.to_thread(write job/result.json)
       │   ↓ _update_metric_display       │        │
       └─────────────┬────────────────────┘        │
                     │                             │
                     ▼                             │
       ┌─────────── Viewer (FastAPI) ─────────────┴──┐
       │ JobScanner.get_job_result() 读 job/result.json│
       │ 前端轮询 → 渲染实时分数                        │
       └──────────────────────────────────────────────┘
```

## 8. 给"接入 agent"做扩展时的 4 个常见入口

1. **新接一个 CLI agent**：继承 `BaseInstalledAgent`，写 `name()` / `install(env)` / `run(...)`，加 `CLI_FLAGS` / `ENV_VARS` / `ERROR_PATTERNS` 描述符，再在 `AgentFactory._AGENT_MAP` 加一行映射。
2. **接一个完全自定义的 agent**（不靠容器 exec）：继承 `BaseAgent` 直接实现 `run()`，传 `--agent my.module:MyAgent` 即可。
3. **让 agent 自己产生 ATIF 轨迹**：设 `SUPPORTS_ATIF = True`，重写 `populate_context_post_run(context)`，把日志解析成 `Trajectory` 写到 `logs_dir/trajectory.json`。
4. **在 agent 跑之前注入资源**：用 `agent.skills_dir` / `agent.extra_env` / `agent.mcp_servers`，Trial 在 `_prepare()` 阶段把它们灌进容器。Agent 在 `setup()` 里消费即可。