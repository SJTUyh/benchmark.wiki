# Harbor 架构综合分析

Harbor 是 Terminal-Bench 团队推出的 agent 测评框架，核心目标是"在成百上千个隔离环境里并发跑 Agent 并打分"。下文围绕你关心的 5 个能力展开。

## 0. 顶层目录与核心抽象

[README.md](file:///d:/for_developing/syh_benchmark/harbor/README.md) 和 [AGENTS.md](file:///d:/for_developing/syh_benchmark/harbor/AGENTS.md) 是入口。关键代码组织：

```
src/harbor/
├── agents/            # BaseAgent + 内置 agent 实现
│   ├── base.py
│   ├── installed/     # 在容器内跑 CLI 的 agent
│   └── terminus_2/ oracle/ nop/ ...
├── environments/      # BaseEnvironment + docker/daytona/modal/e2b ...
├── models/
│   ├── task/          # Task, task.toml
│   └── trial/         # TrialConfig, TrialPaths
├── tasks/             # TaskClient, 下载逻辑
├── trial/             # Trial / TrialQueue / hooks
├── viewer/            # FastAPI 实时查看器
├── job.py             # Job：编排一组 trial
└── exec/executor.py   # 顶层入口（compile→run→reduce）
```

四个核心对象是理解全部机制的钥匙：

| 对象 | 含义 | 文件 |
|---|---|---|
| **Task** | 一个 case（评测题） | [task.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/models/task/task.py) |
| **Agent** | 被测对象 | [base.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/base.py) |
| **Environment** | 容器/沙箱 | [base.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/environments/base.py) |
| **Trial** | 一次 (agent, task, attempt) 的执行 | [trial.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/trial/trial.py) |
| **Job** | 一组 trial 的集合 | [job.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/job.py) |

---

## 1. Case（Task）的定义

Harbor 里的"case"叫 **Task**，是一个**自包含的目录**，通过文件系统约定来声明。结构：

```
my-task/
├── task.toml         # 元数据：超时/资源/网络/作者…
├── instruction.md    # 给 agent 的自然语言指令
├── environment/
│   ├── Dockerfile    # 或 docker-compose.yaml
│   └── …
├── tests/            # 验证脚本
│   └── test.sh       # 必须把 reward 写到 /logs/verifier/reward.txt
└── solution/         # 可选：参考解
```

关键点：

- [Task 类](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/models/task/task.py) 用 `is_valid_dir()` 校验结构，含 `task.toml` 的 `EnvironmentConfig` 决定 docker image、cpu/memory/gpu、网络策略等。
- `task.checksum` 是 `task.toml + environment/` 的 SHA256，做内容寻址（缓存/去重）。
- 验证（reward）通过 `/logs/verifier/reward.txt`（或 `reward.json`）传回 host——`SingleStepTrial._run_verifier()` 读取这个文件。
- 网络策略粒度很细：`NetworkPolicy` 支持 `NO_NETWORK` / `ALLOWLIST` / `PUBLIC`，agent 与 verifier 阶段可以**分别**设置（`_phase_network_policies`）。

## 2. Harbor 如何"获取"Case

统一入口是 [TaskClient](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/tasks/client.py)，支持三种来源：

1. **本地路径** `LocalTaskId`：直接指向磁盘上的任务目录。
2. **Git 仓库** `GitTaskId`：通过 **sparse-checkout** 只拉取需要的子路径，避免克隆整个仓。
3. **包/Registry** `PackageTaskId`：从 Supabase Storage 下载（异步 + semaphore 控并发）。

Task ID 是判别联合类型，URI 形如 `local:foo/bar` / `git+https://…/repo@ref//path` / `pkg:org/name@version`。

`TaskClient.download_tasks()` 解析 → 下载 → 落到本地缓存目录（按 `checksum` 去重）→ 后续 Trial 直接复用。`Job.create()` 在开头一次性把整组 task 下载完成。

## 3. 测评如何"拉起"

调用链：

```
Executor.execute()  [exec/executor.py]
   └─ Compiler.compile()          # 把 task 目录复制到工作目录
   └─ Job.create()                # 解析 task config / metrics / agent
   └─ Job.run()                   # 启动 Live UI + 启动 trials
        └─ TrialQueue.submit_batch(coroutines)
             └─ asyncio.TaskGroup 创建 N 个 trial task
                  └─ Trial.create() → Trial.run()
                       └─ emit START
                       └─ _prepare()   : start env, install agent
                       └─ _run()       : 真正的 agent+verifier
                       └─ _finalize()  : 写 result.json
```

关键细节：

- `Job._init_trial_configs()` 做**笛卡尔积**：`n_attempts × tasks × agents`，每个组合生成一个 `TrialConfig(trial_name, task_id, agent_config, ...)`。
- `Job.run()` 用 `rich.live.Live(Group(loading_progress, running_progress), refresh_per_second=10)` 实时刷新 CLI UI。
- `Trial._run_agent_phase()` 用 `asyncio.wait_for(..., timeout)` 强杀超时。
- Agent 通过 `agent.run(instruction, environment, context)` 启动；对 `BaseInstalledAgent`（如 Claude Code），`run()` 实际是 `await environment.exec("claude …")`，把 agent 当成容器内的子进程。
- 跑完 agent 之后是 verifier：`_run_verifier()` 在 verifier 容器里执行 `tests/test.sh`，读取 `/logs/verifier/reward.txt` 作为最终得分。

## 4. 并行如何管理

并发控制集中在 [trial/queue.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/trial/queue.py) 的 `TrialQueue`：

```python
self._semaphore = asyncio.Semaphore(n_concurrent)
self._agent_pool_semaphores: dict[str, asyncio.Semaphore] = {}
```

两层节流：

1. **全局并发**：`n_concurrent`（CLI 默认 4/8，由 provider 容量决定）。所有 trial 进入 `submit_batch()` → `async with self._semaphore: return await self._execute_trial_with_retries(...)`。
2. **每 Agent 并发**：`n_concurrent_for_agent(agent_name)` 给每个 agent 单独的 semaphore，避免单个 agent 把 provider 配额打满。`_acquire_agent_permit` / `_release_agent_permit` 在 `AGENT_START` / `AGENT_END` hook 里被调用。

启动方式：`Job._run_trials_with_queue()` 一次性把全部 trial coroutine 包进 `asyncio.TaskGroup`——**所有 trial 同时被调度**，`asyncio.Semaphore` 才是真正卡并发的那把锁。retry 逻辑也在 queue 里（`--max-retries` + `--retry-include` 错误类型过滤，例如只对 `ApiRateLimitError` 重试）。

Hook 系统（[trial/hooks.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/trial/hooks.py)）让 queue 与 trial 解耦：

```
TrialEvent: START / ENVIRONMENT_START / AGENT_START / AGENT_END /
            VERIFICATION_START / END / CANCEL
```

每个事件携带 `TrialHookEvent(trial_name, trial_id=UUID, task_name, config, result, lock)`，queue 和 Job 都注册 hook 监听。

## 5. 实时落盘 Traj 等执行信息

这一题是 Harbor 设计的精髓。核心思路：**容器里的 `/logs/agent` 目录直接 bind-mount 到 host 的 `trial_dir/agent/`**，所以 agent 进程每次写文件，host 端立即可见——**不需要等 trial 结束**。

落盘结构由 [TrialPaths](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/models/trial/paths.py) 定义：

```
trial_dir/                          # 每个 trial 一个目录
├── config.json                     # 启动时写
├── lock.json                       # 运行时 lock（多进程安全）
├── result.json                     # 跑完写：TrialResult
├── trial.log                       # 整场 trial 的 host 侧 logger 输出
├── agent/                          # ↔ 容器内 /logs/agent （实时同步）
│   ├── trajectory.json             # ATIF 格式轨迹
│   ├── session.jsonl               # agent 自己的事件流
│   ├── setup/                      # 安装 agent 的日志
│   └── …
├── verifier/                       # ↔ /logs/verifier
│   ├── reward.txt
│   └── test.sh.stdout.log
└── artifacts/                      # ↔ /logs/artifacts
```

具体有几条线协同保证"实时"：

1. **Bind mount 实时同步**：`EnvironmentPaths` 定义 `/logs/agent`、`/logs/verifier`、`/logs/artifacts` 三个容器内路径；`TrialPaths` 在 host 侧生成对应目录，并通过 mount config（`ServiceVolumeConfig`）在 docker compose / daytona 等环境里把 host 目录直接挂进容器。Agent 任何 `write` 立即出现在 host。
2. **host 侧 logger 实时追加**：`Trial._init_logger()` 在 trial 启动时为这个 trial 创建一个 `FileHandler`，写到 `trial.log`——任何从 host 视角的 print/debug/exec 输出都按行追加，不缓存。
3. **非挂载环境兜底**：对云端沙箱（无法 bind mount 的），`SingleStepTrial._sync_agent_output()` 在 agent 跑完后调用 `_download_agent_logs()`，把容器内的 `/logs/agent` 拉回 host 的 `trial_dir/agent/`。
4. **结构化轨迹**：以 [ClaudeCode agent](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/installed/claude_code.py) 为例，agent 跑完后 `_convert_events_to_trajectory()` 把 session 事件转成 ATIF（Agent Trajectory Interchange Format），写到 `logs_dir / "trajectory.json"`——也就是 `trial_dir/agent/trajectory.json`。
5. **Result 落盘**：`Trial._finalize()` 在 trial 结束（含成功/失败/取消）时把 `TrialResult` 序列化写到 `trial_dir/result.json`。

> 关键洞察：**trajectory 是 agent 自己写在自己 logs_dir 下的**（host 通过挂载或下载得到），Trial 框架本身不"实时解析"它——但因为挂载和 logger 都是同步 I/O，从 host 看就实现了实时落盘。

## 6. 实时刷新分数

实时分数由"**写一次文件 + 读一次文件**"两端配合实现，写端在 [job.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/job.py)：

```python
# 注册在 TrialEvent.END 上的回调
def _on_trial_completed(event: TrialHookEvent):
    self._live_rewards[evals_key].append(reward)
    self._refresh_metrics_for_eval(evals_key, dataset_name)   # 重算指标
    self._update_metric_display(metric_value)                 # 更新 progress bar
    asyncio.create_task(self._write_job_result_async(exclude_trial_results=True))
```

`_write_job_result_async()` 走 `asyncio.to_thread()` 把 JSON 序列化放到线程池，**不阻塞** event loop；写出的 `result.json` 是"当前已完成 trial 的聚合视图"（包含 stats、各 eval 的 metrics 摘要、live rewards 列表）。

读端在 [viewer/server.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/viewer/server.py) + [viewer/scanner.py](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/viewer/scanner.py)：

- `JobScanner` 每次 API 请求都重新**读磁盘**：`list_jobs()` 扫 job 目录；`get_job_result()` 读 `result.json`；`get_trial_result()` 读 `trial_dir/result.json`。
- 前端轮询这些 HTTP endpoint（轮询周期由前端决定），每次都拉到最新落盘的聚合分数。
- 由于写端在每个 trial 完成时**都**刷一次 `result.json`，所以延迟 = 一个 trial 的 verifier 执行时间 + 文件 I/O。

CLI 端用 `rich.live.Live(..., refresh_per_second=10)` 实现"10 Hz 进度刷新"；它在 `_update_metric_display()` 里被持续重绘。

整体数据流是：

```
Trial 完成
   ↓
Job hook (_on_trial_completed)
   ↓
asyncio.to_thread(write result.json)   ←——— host 磁盘
   ↓                                       ↓
下次前端轮询 / CLI tick               JobScanner 读
   ↓                                       ↓
更新 progress bar / UI 卡片           返回最新 stats
```

---

## 流程一图概览

```
┌─────────────┐    ┌──────────────┐    ┌────────────────────────┐
│  TaskClient │ →  │   Job.run()  │ →  │   TrialQueue (Sem)     │
│  下载 case  │    │ 笛卡尔积生成 │    │ n_concurrent + per-    │
│  (local/git │    │ TrialConfig  │    │ agent semaphore        │
│  /pkg)      │    │ 列表         │    │ + retry policy         │
└─────────────┘    └──────────────┘    └────────┬───────────────┘
                                                ↓
        ┌───────────────────────────────────────────────────────┐
        │  Trial (并发执行，asyncio.TaskGroup)                  │
        │  ├── start env (bind-mount /logs/agent → host)       │
        │  ├── install agent                                   │
        │  ├── agent.run()       ←── 输出实时写到 host         │
        │  ├── sync logs                                       │
        │  ├── verifier (读 /logs/verifier/reward.txt)         │
        │  └── result.json (Trial 结束)                        │
        └─────────────────────────┬─────────────────────────────┘
                                  ↓ TrialEvent.END
        ┌─────────────────────────────────────────────────────┐
        │  Job._on_trial_completed                            │
        │  ├── 聚合 _live_rewards                             │
        │  ├── _refresh_metrics_for_eval                      │
        │  ├── _update_metric_display  →  CLI 10Hz 刷新      │
        │  └── asyncio.to_thread(write result.json)           │
        └─────────────────────────┬───────────────────────────┘
                                  ↓
        ┌─────────────────────────────────────────────────────┐
        │  Viewer (FastAPI)                                   │
        │  JobScanner 每次请求读 result.json / trial 目录     │
        │  前端轮询 → 实时看到分数                             │
        └─────────────────────────────────────────────────────┘
```

---

## 几个值得注意的设计选择

1. **挂载 + 文件 = 实时落盘**：没有用消息队列、日志服务或数据库；落盘靠 bind mount + FileHandler，简单可靠，重启一个 trial 就能从磁盘恢复。
2. **Hook 模式代替回调地狱**：`TrialEvent` + `TrialHookEvent` 把"并发控制、日志、统计、UI 刷新"全解耦，Job/Queue 只注册自己关心的。
3. **Provider 抽象**：`BaseEnvironment` 不绑死 Docker，Daytona / Modal / E2B / GKE / Local 都能换；这让 harbor 既能本地 docker compose 跑，也能用云端沙箱跑到几千并发。
4. **多阶段网络策略**：`NetworkPolicy` 允许 agent 阶段可联网，verifier 阶段断网，避免 agent 偷看测试答案。
5. **Retry + 错误分类**：`BaseInstalledAgent.ERROR_PATTERNS` 把 agent 进程的非零退出码分类成 `ApiRateLimitError` / `NetworkConnectionError` 等，配合 `--max-retries --retry-include` 只对"可重试"错误重试。

如果你要二次开发，最常改的三处是：
- 加新 agent：实现 [BaseAgent](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/base.py) 或 [BaseInstalledAgent](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/installed/base.py)，在 [AgentFactory](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/agents/factory.py) 注册。
- 加新环境：实现 [BaseEnvironment](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/environments/base.py)。
- 加新 metric / dataset：改 `models/metrics/`，参考 [Job._refresh_metrics_for_eval](file:///d:/for_developing/syh_benchmark/harbor/src/harbor/job.py)。