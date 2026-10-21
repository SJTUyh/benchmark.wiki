# 多机分布式 Agent 测评（ais_bench + Harbor）实现设计说明书

> 适用范围：测试平台基于 `ais_bench`（接入 Harbor 框架）对 `terminal-bench-2-1`（89 个 case）等 agent 数据集做多机并行测评、并合并为一份完整结果的实现设计。
> 代码基线：`harbor 0.21.0`（AISBench fork，见 [pyproject.toml](file:///d:/group_dev/adapt_harbor/harbor/pyproject.toml)）、`benchmark/ais_bench`、执行镜像 `benchmark/docker/agent_runtime`。

---

## 1. Story概述

### 1.1 背景

测试平台集成 ais_bench 做 agent 测评，通过 [harbor_agent_task.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/configs/agent_example/harbor_agent_task.py) 把 `HarborRunner + HarborAgentTask + HarborSummarizer` 接入 Harbor 框架，并在多台服务器上部署 ais_bench 提供的 agent 测评执行镜像 [agent_runtime](file:///d:/group_dev/adapt_harbor/benchmark/docker/agent_runtime)。

现状问题：`terminal-bench-2-1` 共 **89** 道题（[dataset.toml](file:///d:/group_dev/adapt_harbor/terminal-bench-2-1/tasks/dataset.toml) 中 89 个 `[[tasks]]`），单机一次性跑完全量。单机 CPU/内存/网段资源有限，`--n-concurrent` 无法开大（每个 trial 会拉起一个 case 容器，并同时向模型服务打流），导致整体 wall-clock 很长。

### 1.2 目标

| 编号 | 目标 | 验收口径 |
|---|---|---|
| G1 | 把 1 个数据集的测评任务分发到 N 台执行机并行执行 | 89 case 在 4 台机上并行，端到端时长显著下降 |
| G2 | 各分片结果可合并为**一份不可区分于单机跑**的完整结果 | 合并后的 `avg_score` / `reward_distribution` / `exception_distribution` / `pass_at_k` / `total_count` 与单机全量跑完全一致 |
| G3 | 数据集只读、单份维护 | 分片通过过滤参数实现，数据集目录不产生任何副本 |
| G4 | 可断点续测、可失败重试、可观测进度 | 分片级重试；异常 case 可原地续测；平台可见每分片进度 |

### 1.3 非目标

- 不做 trial 级别的跨机 work-stealing 调度（分片是最小调度单元）；
- 不改造 Harbor 内核；不改 ais_bench 的 CLI 语义；
- 不解决单 case 内部的并行（如单 case 内多模型对比）。

---

## 2. Story上下文

### 2.1 角色与依赖

- **测试平台控制面（Control Plane）**：新增分片清单生成、分片队列调度、进度采集、结果收集与合并、展示。
- **执行机（Runner Node）**：运行 `aisbench/agent-runtime:harbor-only` 容器，容器内用 ais_bench CLI 拉起 Harbor job。
- **共享存储（Shared Storage）**：数据集（只读）、分片清单、各分片产物目录（`--trials-dir`）。
- **模型服务（LLM Endpoint）**：OpenAI 兼容接口，`--api-base` / `--model` 指向它；所有分片必须指向同一个端点。
- **Harbor / ais_bench**：`HarborRunner` / `HarborAgentTask` / `HarborSummarizer`，提供过滤（切片）、执行、进度 HTTP 监控、结果落盘。

### 2.2 上下文关系图

```mermaid
flowchart TB
  subgraph CP["测试平台控制面"]
    UI["平台前端 (总览/分片看板/Case 明细)"]
    MS["ManifestBuilder 分片清单生成"]
    SM["ShardScheduler 分片调度"]
    MC["ResultMerger 结果合并"]
    DB[("平台库: 任务/分片/租约/进度")]
  end

  subgraph SS["共享存储"]
    DS["terminal-bench-2-1/tasks<br/>(89 个 case, 只读)"]
    MF["shards.json 分片清单"]
    OUT["/data/harbor-trials/&lt;shard_id&gt;/<br/>(产物)"]
  end

  subgraph EX["执行机集群 (4~N 台)"]
    R1["Runner-01<br/>agent-runtime 容器"]
    R2["Runner-02<br/>agent-runtime 容器"]
    R3["Runner-03<br/>agent-runtime 容器"]
    R4["Runner-04<br/>agent-runtime 容器"]
  end

  LLM["模型服务 (OpenAI 兼容 /v1)"]

  MS --> MF
  MS --> DB
  SM --> DB
  SM -- "下发分片执行命令" --> EX
  R1 -- "monitor HTTP 进度/心跳" --> SM
  EX -- "读写 trials-dir" --> OUT
  EX -- "读取 case 定义 (只读)" --> DS
  EX -- "agent 推理请求" --> LLM
  MC --> DB
  MC --> UI
  EX -- "上报分片产物路径" --> MC
```

### 2.3 关键接口清单（Story 涉及）

| 接口 | 方向 | 说明 |
|---|---|---|
| ais_bench CLI（`--include-task-name` / `-p` / `-w` / `--reuse` / `--monitor-port` 等） | 平台 → 执行机 | 切片与执行；见 §4.4.1 |
| Harbor Monitor HTTP（`/api/tasks/{model}/{dataset}` 等） | 平台 → 执行机 | 进度与中间态观测；见 §4.4.2 |
| `results/<model_abbr>/<dataset_abbr>.json` | 执行机 → 平台 | 分片汇总结果（合并输入） |
| `results/<model_abbr>/<dataset_abbr>/details/result.json` | 执行机 → 平台 | Harbor 原生 `JobResult`（**合并的权威输入**） |
| 平台内部 REST（测评任务 / 分片 / 结果） | 平台前端 ↔ 控制面 | 见 §4.4.3 |

---

## 3. 功能点分解

| 序号 | 功能点名称 | 功能点描述 |
|--|--|--|
| 1 | 分片清单生成（零拷贝切片） | 扫描数据集得到 case 全集与权重，按策略切成 K 个分片，产出 `shards.json`；每片以 **case 目录名清单** 表达，数据集目录保持只读、不做任何物理切分。利用 Harbor `DatasetConfig.task_names` 过滤能力实现"逻辑切片"。 |
| 2 | 加权分片算法 | 依据 `task.toml` 的 `estimated_duration_sec`（优先）或 `expert_time_estimate_min * 60`（退化）作为权重，采用 LPT 贪心使各分片预计时长尽量均衡，缓解 straggler。 |
| 3 | 分片队列调度（谁空谁领） | 分片数 K 显著大于机器数 N（89 题 → 16~23 片，每片 4~6 题）。分片进入中心队列，空闲执行机主动领取，近似 work-stealing，避免"慢片拖尾"。 |
| 4 | 执行机命令下发 | 按分片生成 run profile 固定的 CLI 命令（socket / dind 两种模式），注入 `--include-task-name` 清单、`-w` 分片独立工作目录、`--monitor-port`。 |
| 5 | 进度采集与心跳 | 通过 `--monitor-port` 暴露的 Harbor Monitor HTTP 端点拉取 trial 级进度；执行机定时心跳；平台落库并在前端展示。 |
| 6 | 失败重试与租约 | 分片与执行机之间建立**带过期时间的租约**；执行机掉线/超时 → 租约过期自动回收并重新入队；失败分片优先**原地 `--reuse` 续测**，否则换机重跑。 |
| 7 | 分片结果收集 | 分片结束后，平台从执行机产物目录收集 `results/<model_abbr>/<dataset_abbr>/`（含 `details/result.json`、`details/config.json`、trial 目录）到平台侧合并工作区。 |
| 8 | 分片一致性校验 | 校验：①分片任务并集 == 数据集全集；②无跨分片重复；③各分片 run profile（agent/deps/镜像族/`-k`/超时倍率/`-p`/模型端点）一致；④分片产物齐全。任一不满足则拒绝合并并报错定位。 |
| 9 | 结果合并 | 以各分片 `details/result.json`（Harbor `JobResult`）为权威输入，重算 `total_count` / `n_total_trials` / `n_errors` / `avg_score` / `reward_distribution` / `exception_distribution` / `pass_at_k`，并合成 `details/`。 |
| 10 | 合并产物落盘 | 输出**单文件** `<work_dir>/results/<model_abbr>/<dataset_abbr>.json`（原始 `dataset_abbr`，如 `harbor_terminal-bench-2-1`），使平台展示层（`HarborSummarizer`）与单机跑无差别。 |
| 11 | 平台展示 | 总览（总分/通过数/异常数）、分片看板（分片状态/进度/耗时/重试次数）、case 明细（逐题得分/异常/日志链接）。 |
| 12 | 断点续测 | 支持整个分片级 `--reuse [timestamp]` 续测、`--purge-exception-cases` 自动重跑异常 case。 |

---

## 4. 实现设计

### 4.1 功能实现思路

#### 4.1.1 设计原则

1. **零拷贝切片**：不对数据集做物理切分或复制。Harbor 的 `DatasetConfig` 原生支持 `task_names`（含过滤）、`exclude_task_names`（排除）、`n_tasks`（截取前 N），ais_bench CLI 用 `--include-task-name` / `--exclude-task-name` / `--n-tasks` 暴露。因此"切片"只是**过滤参数**，数据集目录始终只读、单份。
   - 证据：[config.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/job/config.py#L118-L152) 的 `_filter_task_ids`；[workers.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/cli/workers.py#L895-L897) 的 `include_task_name → task_names` 映射。
2. **切片粒度必须显式枚举**：`DatasetConfig` **没有 offset/skip 参数**，`n_tasks` 只能"从头截取"。因此分片清单必须由平台生成**完整 case 名列表**（取自 `dataset.toml`），不能靠 `n_tasks` 组合算出。
3. **分片数 >> 机器数**：若分片数等于机器数并静态分配，整体耗时会由最慢的那一片决定（straggler）。因此生成更多、更小的分片（每片 4~6 题），配合中心队列"谁空谁领"，天然负载再平衡。
4. **合并必须显式做，且以 Harbor 原生结果为权威**：
   - ais_bench 输出的 `<dataset_abbr>.json` 中 `avg_score` 已被 `round(..., 4)`，**不可再对分片 `avg_score` 求平均**（分片题数不等，会失真）；
   - 正确做法是读每个分片的 `details/result.json`（Harbor `JobResult`，含 `trial_results` 全量逐 trial 得分），**按 trial 重新聚合**。
   - 证据：[harbor_task.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/tasks/custom_tasks/harbor_task.py) 的 `_dump_eval_results`（`avg_score = round(sum(all_rewards)/len(all_rewards), 4)`）。
5. **一致性即可比性**：`avg_score` 与 `pass_at_k` 只在各分片 run profile 完全一致时才有意义。平台须在合并前强校验（见 §4.2.2 步骤 S8）。

#### 4.1.2 源码级边界确认（实现前必须知道的约束）

| # | 约束 | 结论 / 证据 |
|---|---|---|
| C1 | `--include-task-name` 的匹配对象是**什么名字**？ | 本地数据集走 `_get_local_task_configs` → `LocalTaskId(path=path)` → `get_name()` = `path.resolve().name`，即**case 目录名**（如 `fix-git`），**不是** `task.toml` 的 `[task] name`（`terminal-bench/fix-git`）。见 [id.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/task/id.py#L23-L32)。<br/>⚠️ [USAGE.md](file:///d:/group_dev/adapt_harbor/benchmark/docker/agent_runtime/USAGE.md#L345-L349) 中的示例写成 `"terminal-bench/fix-git"`，按当前代码在本地 `-p` 模式下**会匹配失败**。**分片清单必须携带 case 目录名**。 |
| C2 | `-p` 指向哪里？ | 指向"其**直接子目录**即 case 目录"的路径，即 `.../terminal-bench-2-1/tasks`（`_get_local_task_configs` 遍历 `self.path.iterdir()` 并 `TaskModel.is_valid_dir`）。若直接指向数据集根目录（子目录是 `tasks/`），不会识别到 case。 |
| C3 | 过滤结果为空会怎样？ | `_filter_task_ids` 直接 `raise ValueError(f"No tasks matched the filter(s) ... There are N tasks available ... Example task names: [...]")` → **写错分片清单会立刻快速失败**，不会静默空跑。 |
| C4 | 同一台机串行跑多个分片，产物会互相覆盖吗？ | 不会。[config_manager.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/cli/config_manager.py) 每次启动都会把 `work_dir` 追加时间戳子目录：`work_dir = <work_dir>/<timestamp>`。且 resume 判定依赖 `details/config.json` 是否存在，同机串行天然不会误触发 resume。 |
| C5 | 能指定确定性的产物目录吗？ | 可以：`-r <timestamp>` 会强制 `dir_time_str = <timestamp>`（见同文件 `_update_and_init_work_dir`）。否则平台需取 `<work_dir>` 下最新的时间戳子目录。 |
| C6 | trial 目录名是什么？ | `<任务短名前32字符>__<7位随机串>`，如 `fix-git__Ab3xK9p`。见 [config.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/trial/config.py) 的 `generate_trial_name`；目录位置是 `details/` 的直接子目录（`Trial(trial_dir=config.trials_dir / config.trial_name)`，`trials_dir = job_dir`）。<br/>⚠️ `harbor_monitor.py` / `harbor_task.py` 中的 `glob("trial_*")` 与该命名**不一致**，因此**不要依赖 `trial_*` 前缀发现 trial**，应以 `*/result.json` 或 `JobResult.trial_results[*].trial_name` 为准（风险项 R1）。 |
| C7 | 续测的约束？ | `-r/--reuse [timestamp]`，`JobConfig.__eq__` 排除了 `job_name`/`debug` → **续测时除 `job_name`/`debug` 外，配置必须与首次完全一致**，否则不视为同一 job。`--purge-exception-cases` 仅在 `--reuse` 时生效。 |
| C8 | `pass_at_k` 语义？ | 仅在**每个 trial 的 rewards 恰为单键且值为 0/1** 时才有值；分片值为"按 task 求平均"的标量 → 跨分片合并 = `Σ(分片值 × 分片 task 数) / Σ task 数`。见 [pass_at_k.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/utils/pass_at_k.py)。 |
| C9 | 平台展示读哪个文件？ | `HarborSummarizer._build_row` 读 `<work_dir>/results/<model_abbr>/<dataset_abbr>.json`，字段 `avg_score` / `reward_distribution`（`correct` = score>=1.0 之和，`wrong` = 0<=score<1.0 之和）/ `n_errors`。见 [harbor.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/summarizers/harbor.py)。→ **合并产物必须是该路径的单文件，且 abbr 用原始 `harbor_terminal-bench-2-1`。** |

### 4.2 功能实现设计

#### 4.2.1 流程图

```mermaid
flowchart TD
  A["平台创建多机测评任务<br/>dataset=terminal-bench-2-1 (89 case)<br/>agent=terminus-2, model=..., 机器池={4 台}"] --> B["扫描数据集<br/>读 dataset.toml + 各 task.toml<br/>得到 case 目录名集合与权重"]
  B --> C["分片: 目标片大小 4~6<br/>K = ceil(89 / 5) = 18 片"]
  C --> D["加权 LPT 贪心分配<br/>按 weight 降序放入当前负载最小的片"]
  D --> E["固化为 shards.json<br/>每片含 case 目录名清单"]
  E --> F["一致性锁(ConsistencyLock)<br/>固化 agent/deps/镜像/-k/超时倍率/-p/模型端点"]
  F --> G["分片入队: state=pending"]
  G --> H{"调度循环:<br/>存在空闲 Runner<br/>且队列非空?"}
  H -- 否 --> H2["等待, 回收过期租约"] --> H
  H -- 是 --> I["出队分片 + 绑定 Runner<br/>写租约(lease_owner, lease_expire_at)"]
  I --> J["下发执行命令<br/>含 --include-task-name 清单 + -w 分片目录"]
  J --> K["执行机运行 ais_bench (socket/dind)<br/>拉起 Harbor job"]
  K --> L["运行中: 心跳 + 拉取 monitor HTTP 进度<br/>落库(已完成 trial 数/异常数/耗时)"]
  L --> M{"分片结束?"}
  M -- "失败/超时/掉线" --> N["回收租约, 分片回队<br/>attempts+1; 优先原地 --reuse 续测"]
  N --> H
  M -- 成功 --> O["上报: 产物路径 + details/result.json"]
  O --> P{"全部分片终态?"}
  P -- 否 --> H
  P -- 是 --> Q["收集各分片 details/result.json 到平台合并工作区"]
  Q --> R["一致性校验:<br/>并集==全集 / 无重复 / run profile 一致"]
  R -- 校验失败 --> R2["拒绝合并, 报错定位到分片与字段"]
  R -- 通过 --> S["结果合并:<br/>分布累加 / avg 按 trial 重算<br/>pass@k 按 task 数加权 / 合成 details"]
  S --> T["落盘单文件<br/>results/&lt;model_abbr&gt;/&lt;dataset_abbr&gt;.json"]
  T --> U["平台展示:<br/>复用 HarborSummarizer 口径, 与单机跑一致"]
```

#### 4.2.2 流程说明

| 步骤 | 功能 | 输入 | 输出 | 异常处理 |
|---|---|---|---|---|
| A | 创建多机测评任务 | 数据集路径、agent、模型端点、机器池、分片目标大小 | `EvalJob` 记录（state=created） | 参数缺失/机器池为空 → 拒绝创建 |
| B | 扫描数据集 | `<dataset>/tasks/dataset.toml`、各 `tasks/<case>/task.toml` | `case 目录名 → CaseMeta{weight_sec, difficulty}` | `dataset.toml` 与 `tasks/` 目录不一致 → 告警并以 `tasks/` 实际目录为准（以 CLI 过滤能命中的集合为准） |
| C | 决定分片数 | `N=89`、`shard_size_target=5` | `K = ceil(N / target)` = 18 | `N <= target` 时 K=1（退化为单机） |
| D | 加权 LPT | `CaseMeta` 列表 | `list[Shard]`（每片 case 目录名清单 + 预计时长） | 权重全缺失 → 视为等权，退化为按顺序轮询分配 |
| E | 生成分片清单 | `list[Shard]` | `shards.json`（见 §4.3.1） | 分片清单写入共享存储失败 → 任务置 failed |
| F | 一致性锁 | run profile 参数 | `EvalJob.run_profile`（不可变） | 后续任何分片若参数漂移 → 合并阶段 S8 拦截 |
| G | 入队 | 分片集合 | 队列（state=pending） | — |
| H | 调度循环 | 空闲 Runner、队列 | — | Runner 心跳丢失 > 阈值 → 视为不可用并回收其租约 |
| I | 分片-机器绑定 | 分片 + Runner | `state=running`，写租约（`lease_owner`、`lease_expire_at = now + 预估时长×1.5 + 缓冲`） | — |
| J | 命令下发 | 分片 + Runner | 远程执行（SSH/Agent）返回 exec_id | 下发失败 → 立即释放租约回队 |
| K | 执行 | CLI 命令 | Harbor job 目录（`<work_dir>/<ts>/results/...`） | 容器启动失败 / deps 缺失 → 分片 failed，按 §4.2.2 重试策略处理 |
| L | 进度采集 | `--monitor-port` HTTP 端点 | `{n_done, n_error, elapsed}` 落库 | 端点不可达 → 降级为心跳存活 + 产物目录扫描；连续失败 3 次告警 |
| M | 结束判定 | 进程退出码 + 产物存在性 | 成功/失败 | 进程退出但产物缺失 → 判失败；进程被杀但 `details/result.json` 完整 → 判成功（可容忍"结果已落盘后进程异常退出"） |
| N | 租约回收/续测 | 失败分片 | 分片回队（attempts+1） | 同分片 attempts ≥ max_attempts(默认 2) → 标记 failed_manual，不阻塞其它分片；任务整体完成但仍标记"部分失败" |
| O | 分片完成上报 | 产物路径 | 分片 state=succeeded | — |
| P | 全量终态判定 | 分片状态集合 | — | 存在 failed_manual → 仍进入合并，但在结果中标记覆盖缺口 |
| Q | 结果收集 | 各执行机产物目录 | 平台合并工作区 | 跨机路径不可达 → 使用共享存储路径收集 |
| R | 一致性校验 | 各分片清单 + 产物 | 校验报告 | 见 §4.3.4 四条校验，任一失败即中止合并 |
| S | 合并 | `details/result.json` × K | `MergedResult` | 字段缺失/类型异常 → 记录并跳过该字段，同时在结果中标注 `partial: true` |
| T | 落盘 | `MergedResult` | `<work_dir>/results/<model_abbr>/<dataset_abbr>.json` + `details/` | 目录权限（socket 模式产物可能 root 属主）→ 用一次性 alpine 容器清理/改写（见 USAGE.md 第 9 节） |
| U | 展示 | 合并产物 | 平台页面 | — |

**重试策略细化**

- **分片级**：`max_attempts = 2`（可配）。第 1 次失败 → 换机/原机重跑；第 2 次失败 → 标记 `failed_manual`。
- **原地续测优先**：若失败分片的 `<work_dir>/<ts>/results/<model_abbr>/<dataset_abbr>/details/config.json` 存在，则以 `-r <ts>` 复用同一 job 目录续测（仅重跑未完成/异常 trial），配合 `--purge-exception-cases` 先删掉异常 case 目录再续。注意 C7：续测参数必须与首次一致。
- **不重试的异常**：Harbor 默认 `RetryConfig.exclude_exceptions`（`AgentTimeoutError`/`VerifierTimeoutError`/`RewardFileEmptyError`/`VerifierOutputParseError` 等）已排除，属"确定性失败"，平台不应无限重试，仅记录。
- **退避**：分片重新入队前做 `min(2^attempts, 60s)` 抖动退避，避免模型服务过载时雪崩。

#### 4.2.3 类图

```mermaid
classDiagram
  class EvalJob {
    +str job_id
    +str dataset_id
    +str dataset_path
    +str dataset_abbr
    +str model_abbr
    +RunProfile run_profile
    +str state
    +datetime created_at
    +list~Shard~ shards
  }
  class RunProfile {
    +str agent
    +str agent_deps
    +str image
    +str environment_type
    +int n_attempts
    +float timeout_multiplier
    +str api_base
    +str model
    +int shard_size_target
    +int max_attempts
    +fingerprint() str
  }
  class CaseMeta {
    +str dir_name
    +str task_id
    +float weight_sec
    +str difficulty
  }
  class ManifestBuilder {
    +scan_cases(dataset_path) list~CaseMeta~
    +build_shards(cases, k, target) list~Shard~
    +write(shards, path) None
    +validate_manifest(shards, dataset_path) None
  }
  class Shard {
    +str shard_id
    +list~str~ tasks
    +float estimated_sec
    +str state
    +str lease_owner
    +datetime lease_expire_at
    +int attempts
    +str work_dir
    +str result_dir
    +str resume_timestamp
  }
  class ShardScheduler {
    +enqueue(shards) None
    +acquire(worker) Shard
    +heartbeat(shard_id) None
    +release(shard_id, ok) None
    +reclaim_expired() list~Shard~
  }
  class WorkerExecutor {
    +str host
    +str container_name
    +str mode
    +build_command(shard, profile) list~str~
    +run(shard, profile) ExecHandle
    +query_progress(shard) Progress
    +collect(shard, dest) Path
  }
  class Progress {
    +int n_total
    +int n_done
    +int n_error
    +float elapsed_sec
  }
  class ResultMerger {
    +load(shards) list~ShardResult~
    +validate(shards, profile) ValidationReport
    +merge(results) MergedResult
    +write(merged, work_dir, model_abbr, dataset_abbr) None
  }
  class MergedResult {
    +int total_count
    +int n_errors
    +float avg_score
    +int n_total_trials
    +list reward_distribution
    +list exception_distribution
    +dict pass_at_k
    +bool partial
  }

  EvalJob "1" *-- "1" RunProfile
  EvalJob "1" *-- "*" Shard
  ManifestBuilder ..> CaseMeta : produces
  ManifestBuilder ..> Shard : produces
  ShardScheduler "1" o-- "*" Shard
  WorkerExecutor ..> Shard : executes
  WorkerExecutor ..> Progress : reports
  ResultMerger ..> Shard : reads
  ResultMerger ..> MergedResult : produces
```

#### 4.2.4 类图说明

| 类 | 属性/方法 | 说明 |
|---|---|---|
| `EvalJob` | `job_id, dataset_id, run_profile, state, shards` | 一次多机测评任务的聚合根；`state ∈ {created, running, merging, succeeded, partial_failed, failed}` |
| `RunProfile` | `agent, agent_deps, image, environment_type, n_attempts, timeout_multiplier, api_base, model, shard_size_target, max_attempts` | **不可变的一致性契约**。`fingerprint()` 生成稳定哈希，用于 S8 校验各分片参数是否漂移 |
| `CaseMeta` | `dir_name, task_id, weight_sec, difficulty` | `dir_name` = CLI 过滤实际匹配的**目录名**（C1）；`task_id` = `dataset.toml` 的 `[task] name`（用于报表与对账）；`weight_sec` = `estimated_duration_sec` ?? `expert_time_estimate_min*60` ?? 默认 600 |
| `ManifestBuilder` | `scan_cases / build_shards / write / validate_manifest` | 扫描 → 加权 LPT → 写 `shards.json` → 预校验（每个 `dir_name` 都必须存在于 `tasks/` 下，且并集无重复、无遗漏） |
| `Shard` | `shard_id, tasks, estimated_sec, state, lease_owner, lease_expire_at, attempts, work_dir, result_dir, resume_timestamp` | 最小调度单元；`state ∈ {pending, running, succeeded, failed, failed_manual}` |
| `ShardScheduler` | `enqueue / acquire / heartbeat / release / reclaim_expired` | 单实例中心调度；`acquire` 用行级锁保证同一分片不被两台机同时领取；`reclaim_expired` 由定时器驱动 |
| `WorkerExecutor` | `build_command / run / query_progress / collect` | 按 `mode(socket|dind)` 生成命令；`collect` 把分片产物回收到平台合并工作区 |
| `Progress` | `n_total, n_done, n_error, elapsed_sec` | 来自 monitor HTTP 的派生快照 |
| `ResultMerger` | `load / validate / merge / write` | 合并核心；只读 `details/result.json`，不依赖已被 round 的 `avg_score` |
| `MergedResult` | 见 §4.3.3 字段表 | 与 ais_bench `<dataset_abbr>.json` 的 schema **完全对齐** |

#### 4.2.5 时序图

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户/CI
  participant P as 平台控制面
  participant MB as ManifestBuilder
  participant Q as ShardScheduler
  participant W as 执行机 Runner
  participant H as harbor/ais_bench(容器内)
  participant M as ResultMerger

  U->>P: 创建多机测评任务(dataset, agent, model, 机器池, 分片目标 4~6)
  P->>MB: scan_cases(dataset_path)
  MB-->>P: CaseMeta[89] (dir_name + weight_sec)
  P->>MB: build_shards(cases, K=18)
  MB-->>P: Shard[18] + shards.json
  P->>Q: enqueue(Shard[18])

  loop 调度循环 (每 tick)
    P->>Q: reclaim_expired()
    Q-->>P: 归还的分片(若有)
    P->>Q: acquire(idle_worker)
    Q-->>P: Shard_i (state=running, 写租约)
    P->>W: 下发命令(--include-task-name 清单, -w /data/harbor-trials/S_i, --monitor-port P_i)
    W->>H: ais_bench harbor_agent_task.py ... (socket 模式)
    H-->>H: 逐 trial 拉起 case 容器并验证
    loop 运行中 (每 10s)
      P->>W: GET http://host:P_i/api/tasks/{model}/{dataset}
      W-->>P: {n_total, n_done, n_error, elapsed}
      P->>Q: heartbeat(Shard_i)  # 续租
    end
    alt 分片成功
      H-->>W: results/<model_abbr>/<dataset_abbr>/{<abbr>.json, details/{config.json,result.json,...}}
      W-->>P: 分片完成 + 产物路径
      P->>Q: release(Shard_i, ok=True)
    else 分片失败 / 机器掉线 / 超时
      P->>Q: release(Shard_i, ok=False)
      Q-->>P: Shard_i 回队(attempts+1, 退避)
    end
  end

  P->>M: 全部分片终态 → 收集产物
  M->>M: 读各分片 details/result.json (JobResult.trial_results)
  M->>M: validate(并集==全集, 无重复, profile fingerprint 一致)
  alt 校验失败
    M-->>P: 抛错(定位到分片/字段)，中止合并
  else 校验通过
    M->>M: merge(): 分布累加 / avg 按 trial 重算 / pass@k 按 task 数加权 / 合成 details
    M->>M: write(): results/<model_abbr>/<dataset_abbr>.json
    M-->>P: MergedResult + 产物路径
    P-->>U: 平台展示(与单机全量跑同口径)
  end
```

#### 4.2.6 时序图说明

| 步骤 | 参与方 | 说明 | 异常处理 |
|---|---|---|---|
| 1 | U → P | 任务参数：`dataset_path=/data/terminal-bench-2-1/tasks`、`agent=terminus-2`、`api_base`、`model`、机器池、`shard_size_target=5` | 参数校验失败 → 拒绝 |
| 2-4 | P → MB | 扫描 → 分片 → 写清单 | 扫描到 0 个 case → 中止 |
| 5-6 | P → Q | 入队；`reclaim_expired` 每 tick 先执行 | — |
| 7-8 | P → Q → P | 领取分片并写租约（`lease_expire_at` 依据 `estimated_sec × 1.5 + 缓冲`） | 无空闲机器 → 等待 |
| 9-10 | P → W → H | 下发命令；`--monitor-port` 指定空闲端口，端口冲突 → 改用 0（关闭）并降级为进程级心跳 | 下发失败 → 立刻回队 |
| 11-13 | P ↔ W | 每 10s 拉进度 + 续租 | HTTP 不可达连续 3 次 → 标记 `progress_degraded`，改用目录扫描 |
| 14-16 | H → W → P | 成功路径：产物落盘 + 上报 | 产物缺失 → 判失败 |
| 17-18 | P → Q | 失败路径：回队 + 退避 | 达到 `max_attempts` → `failed_manual` |
| 19-21 | P → M | 收集 + 校验 | 校验失败中止（见 §4.3.4） |
| 22-25 | M → P → U | 合并 + 落盘 + 展示 | 字段缺失 → `partial: true` 并标注 |

### 4.3 数据库及文件持久化设计

#### 4.3.1 分片清单 `shards.json`

```json
{
  "schema_version": 1,
  "job_id": "eval-20261021-001",
  "dataset": {
    "name": "terminal-bench/terminal-bench-2-1",
    "path": "/data/terminal-bench-2-1/tasks",
    "dataset_abbr": "harbor_terminal-bench-2-1",
    "n_cases": 89
  },
  "run_profile": {
    "agent": "terminus-2",
    "agent_deps": "/data/agent-deps",
    "image": "aisbench/agent-runtime:harbor-only",
    "environment_type": "docker",
    "mode": "socket",
    "n_attempts": 1,
    "timeout_multiplier": 1.0,
    "api_base": "http://10.0.0.10:8080/v1",
    "model": "openai/qwen3",
    "n_concurrent": 6,
    "shard_size_target": 5,
    "max_attempts": 2,
    "fingerprint": "sha256:9f1c..."
  },
  "shards": [
    {
      "shard_id": "S00",
      "tasks": ["build-cython-ext", "compile-compcert", "make-mips-interpreter", "qemu-alpine-ssh"],
      "estimated_sec": 3600.0,
      "work_dir": "/data/harbor-trials/S00"
    },
    {
      "shard_id": "S01",
      "tasks": ["path-tracing", "reshard-c4-data", "video-processing", "train-fasttext"],
      "estimated_sec": 3480.0,
      "work_dir": "/data/harbor-trials/S01"
    }
  ]
}
```

> 注：`tasks` 中元素为 **case 目录名**（C1）。`shards[].work_dir` 直接作为 `-w` 传入，使产物路径可预测。

**权重来源与回退链**：

```
weight_sec(case) =
      task.toml.[metadata].estimated_duration_sec            # 优先
   ?? task.toml.[metadata].expert_time_estimate_min * 60     # 退化
   ?? 600.0                                                  # 兜底
```

已核实：`terminal-bench-2-1` 的 89 个 case 中 88 个在 `task.toml` 里带 `estimated_duration_sec` / `expert_time_estimate_min`（样例见 [build-cython-ext/task.toml](file:///d:/group_dev/adapt_harbor/terminal-bench-2-1/tasks/build-cython-ext/task.toml)），因此加权分片在本数据集上完全可行。

**分片算法（加权 LPT）伪代码**：

```python
def build_shards(cases, shard_size_target=5, max_shards=None):
    # 1) 定分片数 K：让小片数足够多，队列才有再平衡空间
    K = math.ceil(len(cases) / shard_size_target)
    if max_shards:
        K = min(K, max_shards)
    # 2) 贪心：按 weight 降序，放进"当前负载最小"的桶（LPT）
    buckets = [[] for _ in range(K)]
    loads = [0.0] * K
    for c in sorted(cases, key=lambda x: x.weight_sec, reverse=True):
        i = loads.index(min(loads))          # 负载最小的桶
        buckets[i].append(c)
        loads[i] += c.weight_sec
    return [Shard(id=f"S{i:02d}", tasks=[c.dir_name for c in b],
                  estimated_sec=loads[i]) for i, b in enumerate(buckets)]
```

**预校验（写盘前必须做）**：

```python
def validate_manifest(shards, dataset_path):
    on_disk = {p.name for p in Path(dataset_path).iterdir() if Task.is_valid_dir(p)}
    listed  = [t for s in shards for t in s.tasks]
    assert len(listed) == len(set(listed)), "分片间存在重复 case"
    missing = set(listed) - on_disk
    assert not missing, f"分片清单含不存在的 case 目录: {missing}"
    # 并集必须等于全集（除非显式声明 partial run）
    assert set(listed) <= on_disk
```

#### 4.3.2 产物目录布局（执行机侧 / 平台合并工作区）

执行机 `--trials-dir`（socket 模式建议 `cd <trials-dir>` 后运行）下：

```
/data/harbor-trials/S00/                     # = 分片 work_dir (-w)
└── 20261021_143000/                         # ais_bench 自动追加的时间戳子目录
    ├── configs/
    ├── results/
    │   └── terminus-2/                      # model_abbr
    │       ├── harbor_terminal-bench-2-1.json          # ais_bench 汇总(分片) ← 仅用于对账
    │       └── harbor_terminal-bench-2-1/              # details 目录
    │           ├── config.json                          # 分片 JobConfig(含 task_names 过滤)
    │           ├── result.json                          # 分片 JobResult ← 合并的权威输入
    │           ├── build-cython-ext__Ab3xK9p/           # trial 目录(<task>__<rand7>)
    │           │   ├── config.json
    │           │   ├── result.json
    │           │   ├── trial.log
    │           │   ├── agent/trajectory.json
    │           │   └── verifier/{reward.json,test-stdout.txt,test-stderr.txt}
    │           └── compile-compcert__Qz7mN1v/
    └── summary/summary_20261021_143000.csv
```

平台侧合并工作区：

```
<platform_merge_workspace>/<job_id>/
├── shards.json
├── incoming/
│   ├── S00/{config.json, result.json, <trial dirs>/}
│   ├── S01/...
│   └── S17/...
└── merged/
    └── results/
        └── terminus-2/
            ├── harbor_terminal-bench-2-1.json          # ★ 平台展示读取的单文件
            └── harbor_terminal-bench-2-1/
                ├── config.json                          # 合成: 全量、task_names=null
                └── result.json                          # 合成: 全量 trial_results + 重算 stats
```

#### 4.3.3 合并字段映射表（★ 核心）

**权威输入**：每个分片的 `details/result.json`（Harbor `JobResult`，含 `trial_results: list[TrialResult]`）。
**参考对账**：每个分片的 `results/<model_abbr>/<dataset_abbr>.json`（ais_bench 汇总）。

| 目标字段（`<dataset_abbr>.json`） | 计算方式 | 说明 |
|---|---|---|
| `total_count` | `Σ_shard len(shard.tasks)` | 等于数据集 case 总数（89）；来自分片清单而非 trial 数 |
| `n_total_trials` | `Σ_shard shard_result.n_total_trials` | Harbor 侧 trial 总数 |
| `n_errors` | `Σ_trial 1 if trial.exception_info else 0` | **从 `trial_results` 重算**，不用分片 `n_errors` 直接相加（同值，但重算可同时校验） |
| `avg_score` | `Σ_trial score(trial) / n_trials`，其中 `score = rewards.get("reward") if rewards else 0.0` | **必须按 trial 重算**。禁止对分片 `avg_score` 求平均（分片题数不等 + 分片值已 `round(4)`） |
| `reward_distribution` | 按 `str(score)` 为键对各分片计数求和，再按 score 降序输出 `[{score: float, count: int}]` | 仅统计 `rewards` 非空的 trial；无 rewards 的 trial 记为 0.0 计入 `avg_score` 但**不进分布**（与 ais_bench 原逻辑一致） |
| `exception_distribution` | 按 `exception_info.exception_type` 为键求和，按 count 降序输出 | — |
| `pass_at_k` | `{k: Σ_shard(score_shard_k × n_tasks_shard) / Σ_shard n_tasks_shard}` | `pass_at_k` 是"按 task 求平均"的标量（C8）。各分片 `-k` 一致时其 k 集合一致，可直接加权平均；若不一致 → 置 `{}` 并在结果里标注 |
| `partial` | `true` 当且仅当存在 `failed_manual` 分片 | ⚠️ **非 ais_bench 原生字段**，属平台扩展位；不影响 `HarborSummarizer` 读取 |

**合并 `details/` 的合成规则**：

| 文件 | 合成方式 |
|---|---|
| `details/config.json` | 取任一分片 `config.json` 为模板，将 `datasets[0].task_names = None`、`datasets[0].n_tasks = None`（表示全量），`job_name` 置为合并 job 名 |
| `details/result.json` | `trial_results` = 各分片 `trial_results` 拼接（保持原 `trial_name`；重名时追加 `__s<shard_id>` 后缀并同步改 `trial_name` 与目录名）；`n_total_trials` / `stats` 按上表重算 |
| trial 目录 | 原样拷贝；Harbor viewer 通过 `<job_dir>/<trial_name>/{config.json\|result.json}` 发现 trial（见 [scanner.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/viewer/scanner.py#L78-L90)），故**不要求 `trial_*` 前缀**，无需重编号 |

**对账校验（可选但推荐）**：把「重算得到的 `avg_score`」与「各分片 `<dataset_abbr>.json` 的 `avg_score` 按 `n_total_trials` 加权平均」比对，差异 > `1e-3` 即告警（用于发现分片产物不完整）。

#### 4.3.4 状态机与租约

**分片状态机**：

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> running : acquire + 写租约
  running --> succeeded : 产物完整
  running --> pending : 失败/掉线/超时(attempts < max)
  running --> failed_manual : attempts >= max_attempts
  succeeded --> [*]
  failed_manual --> pending : 人工重试
```

**租约表（平台库 `eval_shard_lease`）**：

| 字段 | 类型 | 说明 |
|---|---|---|
| `shard_id` / `job_id` | varchar | 分片与任务标识 |
| `lease_owner` | varchar | 执行机标识（host 或 worker_id） |
| `lease_acquired_at` | datetime | 领取时刻 |
| `lease_expire_at` | datetime | 过期时刻 = `now + estimated_sec × 1.5 + 300s`，心跳时续期 |
| `attempts` | int | 已尝试次数 |
| `work_dir` / `result_dir` | varchar | 分片产物路径 |
| `resume_timestamp` | varchar | 若已产生 `details/config.json`，记录该时间戳，供 `-r` 续测 |
| `last_heartbeat_at` | datetime | 心跳时间；`now - last_heartbeat_at > 3×interval` → 判定掉线 |

**回收规则**：`reclaim_expired()` 每 30s 扫描 `state=running AND lease_expire_at < now` 的分片 → 置回 `pending`、`attempts += 1`。掉线机器的容器由平台兜底清理（`docker rm -f`），避免残留容器占用资源。

### 4.4 接口描述

#### 4.4.1 ais_bench CLI 参数（执行机侧，平台生成）

参数映射（CLI → Harbor `DatasetConfig`/`JobConfig`）已在源码确认：

| CLI 参数 | 映射目标 | 本方案取值 |
|---|---|---|
| `-p` | `DatasetConfig.path` | `/data/terminal-bench-2-1/tasks`（**指向含 case 子目录的目录**，C2） |
| `--include-task-name a b c` | `DatasetConfig.task_names` | 该分片的 case **目录名**列表（C1） |
| `--exclude-task-name` | `DatasetConfig.exclude_task_names` | 默认不传（切片用 include 就够了） |
| `--n-tasks` | `DatasetConfig.n_tasks` | 不传（避免与 include 叠加产生歧义） |
| `-w / --work-dir` | ais_bench `work_dir` | `/data/harbor-trials/<shard_id>`（实际产物在 `<work_dir>/<timestamp>/`） |
| `-r / --reuse [ts]` | 复用既有 job 目录 | 续测时传该分片的时间戳；首次不传 |
| `--purge-exception-cases` | 重跑异常 case | 续测时按需叠加（仅 `--reuse` 生效，C7） |
| `-a` | agent 名 | `terminus-2`（须与 deps bundle 前缀一致） |
| `--agent-deps` | deps bundle 目录 | socket: 宿主原路径 `/data/agent-deps`；dind: `/opt/agent-resources/deps` |
| `-e` | `environment_type` | `docker` |
| `-k` | `n_attempts` | 各分片必须一致（影响 `pass_at_k` 可比性） |
| `--timeout-multiplier` | `timeout_multiplier` | 各分片必须一致 |
| `--n-concurrent` | `n_concurrent_trials` | 按单机资源设定（如 6）；**各分片应一致**，否则分片耗时不具可比性 |
| `--api-base` / `--model` | 模型端点 | 各分片**必须完全一致**（同一个模型服务） |
| `--monitor-port` | Harbor monitor HTTP 端口 | 每分片分配一个空闲端口 |
| `-y` | 自动确认 | 必传（无人值守） |
| `-q` | quiet | 可选 |

**执行命令模板（socket 模式，推荐）**：

```bash
# 0) 一次性：宿主机拉起 agent-runtime 容器（挂载 docker.sock + 按宿主原路径透传数据集/deps/产物）
./start_agent_runtime.sh \
    --image aisbench/agent-runtime:harbor-only \
    --dataset /data/terminal-bench-2-1 \
    --agent-deps /data/agent-deps \
    --trials-dir /data/harbor-trials \
    --agent terminus-2

# 1) 每个分片：进入容器执行（socket 模式必须先 cd <trials-dir>）
docker exec -w /data/harbor-trials agent-runtime bash -lc '
cd /data/harbor-trials &&
ais_bench /benchmark/ais_bench/configs/agent_example/harbor_agent_task.py \
    --mode agent -a terminus-2 --agent-deps /data/agent-deps \
    -p /data/terminal-bench-2-1/tasks \
    --include-task-name build-cython-ext compile-compcert make-mips-interpreter qemu-alpine-ssh \
    --n-concurrent 6 -k 1 -e docker \
    --api-base http://10.0.0.10:8080/v1 --model openai/qwen3 \
    -w /data/harbor-trials/S00 --monitor-port 18100 \
    -y
'
```

> ⚠️ socket 模式注意（见 [USAGE.md](file:///d:/group_dev/adapt_harbor/benchmark/docker/agent_runtime/USAGE.md) 第 9 节）：`--dataset`/`-p` 必须传**真实绝对路径**，不能是符号链接缩写路径，否则挂载后路径对不上。

**执行命令模板（dind 模式，强隔离）**：

```bash
./start_agent_runtime.sh --image aisbench/agent-runtime:harbor-only \
    --dataset /data/terminal-bench-2-1 --agent-deps /data/agent-deps \
    --mode dind --case-images /data/case-images.tar.gz --agent terminus-2

docker exec -w /opt/harbor-trials agent-runtime bash -lc '
ais_bench /benchmark/ais_bench/configs/agent_example/harbor_agent_task.py \
    --mode agent -a terminus-2 --agent-deps /opt/agent-resources/deps \
    -p /opt/data/terminal-bench-2-1/tasks \
    --include-task-name <case 目录名列表> \
    --n-concurrent 6 -k 1 -e docker \
    --api-base http://10.0.0.10:8080/v1 --model openai/qwen3 \
    -w /opt/harbor-trials/S00 --monitor-port 18100 -y
'
```

#### 4.4.2 Harbor Monitor HTTP（进度观测）

`--monitor-port <port>` 由 `HarborRunner` 启动 `HarborMonitorServer`，日志打印 `Harbor monitor server started at http://127.0.0.1:<port>`。平台用其拉取进度（见 [harbor_monitor.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/runners/harbor_monitor.py)）：

| 端点 | 用途 |
|---|---|
| `GET /api/health` | 存活探测（心跳） |
| `GET /api/tasks` | 该 job 下任务列表 |
| `GET /api/tasks/{model}/{dataset}/cases` | **派生 case 汇总**（各 case 状态/得分）→ 用于 case 级看板 |
| `GET /api/tasks/{model}/{dataset}` | **派生快照**（`n_total` / `n_done` / `n_error` / 耗时）→ 用于分片进度条 |
| `GET /api/jobs` | job 级概览 |
| `GET /api/tasks/{model}/{dataset}/` | 原始 job `result.json` |
| `GET /api/tasks/{model}/{dataset}/{case}` | 原始 case `result.json` |

> 路径中的 `{model}` / `{dataset}` 为**模型/数据集标识**（对应产物目录 `results/<model_abbr>/<dataset_abbr>/`）。平台需按实际 abbr 拼接。
> 注意风险项 R1：monitor 内部用 `glob("trial_*")` 发现 trial，与真实命名 `<task>__<rand7>` 不一致，**case 级派生数据可能为空**。因此平台必须实现降级路径：直接扫描 `details/` 下 `*/result.json`。

#### 4.4.3 平台内部新增接口（控制面 REST）

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/api/agent-eval/jobs` | 创建多机测评任务（body: dataset_path、agent、model、api_base、机器池、shard_size_target、max_attempts），返回 `job_id` 与生成的分片清单预览 |
| `GET` | `/api/agent-eval/jobs/{job_id}` | 任务总览（state、分片统计、总进度） |
| `GET` | `/api/agent-eval/jobs/{job_id}/shards` | 分片看板数据（分片 id、任务列表、state、attempts、耗时、效率） |
| `GET` | `/api/agent-eval/jobs/{job_id}/shards/{shard_id}` | 分片详情（含 case 级进度、日志链接） |
| `POST` | `/api/agent-eval/jobs/{job_id}/shards/{shard_id}/retry` | 手动重试某分片（`failed_manual` → `pending`） |
| `GET` | `/api/agent-eval/jobs/{job_id}/result` | 合并后的完整结果（即 `<dataset_abbr>.json` 内容） |
| `POST` | `/api/agent-eval/jobs/{job_id}/merge` | 手动触发/重跑合并（幂等） |
| `GET` | `/api/agent-eval/jobs/{job_id}/manifest` | 下载 `shards.json`（审计/复现） |

#### 4.4.4 关键校验点

- `POST /jobs`：`dataset_path` 必须存在且 `iterdir()` 下存在合法 case 目录；`shard_size_target ∈ [2, 20]`；机器池非空。
- 分片清单写入前：`dir_name` 并集 == 数据集全集、无重复（§4.3.1 预校验）。
- 合并前：§4.3.4 四条校验 + `run_profile.fingerprint` 一致性。

### 4.5 GUI界面

平台前端三个视图（沿用平台既有风格，不新增独立框架）：

1. **任务总览页**
   - 任务级指标：状态、总进度条（`已完成 trial / 总 trial`）、分片统计（pending/running/succeeded/failed）、预计剩余时间（由各分片 `estimated_sec` 与当前吞吐推算）。
   - 结果卡片（**合并完成后**）：`avg_score`、`correct`、`wrong`、`exception`、`pass@k`（k=2/4/8…）、`partial` 标记。
2. **分片看板页**
   - 每行一个分片：`shard_id` | case 数 | 预计时长 | 实际时长 | 执行机 | attempts | 状态 | 进度条 | 操作（查看日志 / 重试）。
   - 支持按状态过滤、按时长排序，直观暴露 straggler。
3. **Case 明细页**
   - 逐题：`task_id`（`terminal-bench/<case>`）、所属分片、状态、得分、异常类型、trial 耗时、`trajectory.json` / `test-stdout.txt` 链接。
   - 支持"只看异常"筛选，便于按 `exception_distribution` 定位问题。

> 展示层口径与单机跑**完全一致**：直接复用 `HarborSummarizer.COLUMNS`（`agent/model_name/dataset/avg_score/correct/wrong/exception`）的读取逻辑，读合并后的单文件。

### 4.6 代码设计

原则：**新增平台侧调度/合并模块，不改 Harbor 内核、不改 ais_bench CLI 语义**。

```
platform/
├── agent_eval/                          # 新增：多机 agent 测评编排
│   ├── __init__.py
│   ├── models.py                        # EvalJob / Shard / RunProfile / CaseMeta / MergedResult
│   ├── manifest.py                      # ManifestBuilder: scan_cases / build_shards / write / validate
│   ├── weights.py                       # 权重回退链: estimated_duration_sec -> expert_time_min*60 -> 600
│   ├── scheduler.py                     # ShardScheduler: enqueue/acquire/heartbeat/release/reclaim_expired
│   ├── worker.py                        # WorkerExecutor: build_command / run / query_progress / collect
│   ├── progress.py                      # Harbor Monitor HTTP 客户端 + 目录扫描降级
│   ├── merge.py                         # ResultMerger: load / validate / merge / write
│   ├── api.py                           # 平台内部 REST (§4.4.3)
│   └── ui/                              # 总览 / 分片看板 / case 明细
└── (复用) benchmark/ais_bench/...        # 不改造：CLI、HarborRunner、HarborSummarizer
```

**新增/修改点清单**：

| 类型 | 位置 | 说明 |
|---|---|---|
| 新增 | `platform/agent_eval/*` | 全部为平台侧新增，不改动 Harbor / ais_bench 代码 |
| 复用（只读） | `ais_bench` CLI | `--include-task-name` / `-p` / `-w` / `-r` / `--monitor-port` 已具备全部所需能力 |
| 复用（只读） | `HarborSummarizer` | 合并产物落成同路径单文件即可无差别展示 |
| 可选修复 | [harbor_monitor.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/runners/harbor_monitor.py) / [harbor_task.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/tasks/custom_tasks/harbor_task.py) | `glob("trial_*")` → `glob("*/result.json")`（R1）。**非本方案必需**（平台可自行降级扫描），建议作为独立小修单独提。 |

---

## 5. DFX设计

### 5.1 性能设计

| 指标 | 目标 | 达成手段 |
|---|---|---|
| 端到端时长 | 相对单机接近 N 倍（N=机器数），受限模型服务吞吐 | 分片并行 + 队列动态分配 + 加权均衡 |
| 资源利用率 | 各执行机 CPU/内存/网段不成为瓶颈 | `--n-concurrent` 按单机资源设定；分片内并发 × 机器数 = 集群总并发，需与模型服务容量匹配 |
| 长尾 | 最慢分片 ≈ 平均分片 | 加权 LPT + K >> N + 队列重新领取 |
| 合并耗时 | 与 trial 数线性，秒级~分钟级 | 只读 `details/result.json`（单文件/分片），不做全量日志解析；可选并行读取 |

**关键容量约束**：集群总并发 = `Σ_机器 n_concurrent`。`avg_score` 与 `pass_at_k` 与并发无关（每 trial 独立），但**模型服务的 token/s 容量**成为真实上限，需在 `POST /jobs` 时按机器数给出并发上限告警。

### 5.2 兼容性设计

| 维度 | 说明 |
|---|---|
| 环境模式 | 同时支持 socket（默认，推荐）与 dind；两类模式下 `-p` / `--agent-deps` 的路径语义不同（见 §4.4.1），由 `RunProfile.mode` 决定命令模板 |
| agent 类型 | `-a` 任意 Harbor 支持的 agent（terminus-2 / claude-code / openhands 等），只要 deps bundle 前缀匹配 |
| 数据集 | 不绑定 `terminal-bench-2-1`；任何"目录下直接是 case 目录"的本地数据集均可（如 `terminal-bench-2`） |
| 分片数 | K=1 时退化为单机，流程完全一致（不引入分支） |
| 上游改动 | 依赖 `DatasetConfig.task_names` 与 `--include-task-name`（当前基线已具备）；若上游改名需同步 `WorkerExecutor.build_command` 的映射表 |

### 5.3 日志上报

| 类别 | 级别 | 内容 | 存储 |
|---|---|---|---|
| 调度日志 | INFO | 分片领取/释放/回队、租约续期、退避 | 平台日志系统 |
| 分片执行日志 | INFO | 下发命令（脱敏 `--agent-api-key`）、退出码、产物路径 | 平台 + 执行机 `docker logs` |
| 进度日志 | DEBUG | monitor HTTP 轮询结果 | 平台（滚动） |
| 合并日志 | INFO | 各分片 trial 数/得分、字段重算结果、对账差异 | 平台 + 合并工作区 `merge_report.json` |
| 异常日志 | ERROR/WARN | 租约过期、monitor 不可达、校验失败、分片 `failed_manual` | 平台告警 |

**安全**：命令日志中 `--agent-api-key` / `--ae OPENAI_API_KEY=***` 必须脱敏；产物目录权限按平台规范收敛。

### 5.4 可靠性设计与已知风险

| 编号 | 风险 | 影响 | 缓解措施 |
|---|---|---|---|
| R1 | monitor/monitor_progress 用 `glob("trial_*")`，与真实 trial 目录名 `<task>__<rand7>` **不一致** | case 级进度可能为空 | 平台实现降级：直接扫 `details/*/result.json`；建议单独立项修复 `glob("*/result.json")` |
| R2 | `--include-task-name` 匹配的是**目录名**而非 `[task] name`，与 USAGE.md 示例不符（C1） | 分片清单写错 → `ValueError` 快速失败（不会静默跑错） | 清单生成一律用目录名；`validate_manifest` 预校验；在平台 UI 展示"清单名 ↔ `[task] name`"对照 |
| R3 | `-p` 必须指向含 case 子目录的目录（C2） | 指错层级 → 0 case → 过滤为空报错 | 平台启动前校验 `dataset_path` 下存在合法 case 目录 |
| R4 | 断点续测要求配置（除 `job_name`/`debug`）完全一致（C7） | 参数漂移导致 resume 语义异常 | `RunProfile.fingerprint` 固化；续测用同一 profile 重新生成命令 |
| R5 | 各分片 run profile 不一致 | `avg_score`/`pass_at_k` 不可比 | 合并前 `fingerprint` 强校验（§4.3.4） |
| R6 | socket 模式产物属主为 root，平台读写权限不足 | 合并阶段读不到/写不进 | 按 USAGE.md 第 9 节用一次性 alpine 容器调整属主/清理 |
| R7 | 执行机掉线，容器残留 | 资源泄漏 | `reclaim_expired` 后兜底 `docker rm -f` 清理对应 job 的 trial 容器 |
| R8 | 模型服务过载（集群并发过高） | 大面积超时 → 大量 `AgentTimeoutError` | 入队时并发上限告警；重试指数退避 + 抖动；必要时缩减 `--n-concurrent` |
| R9 | `pass_at_k` 在各分片 k 集合不一致（如各片 `-k` 不同） | 无法加权合并 | 强制各分片 `-k` 一致；不一致时置 `{}` 并标注 |

---

## 6. 测试设计

### 6.1 单元测试（UT）

| 功能点 | 用例要点 |
|---|---|
| 分片清单生成 | `scan_cases` 正确解析 `dataset.toml` 与 `tasks/` 目录；`dir_name` 与 `task_id` 映射正确；权重回退链（有 `estimated_duration_sec` / 只有 `expert_time_estimate_min` / 都没有）取值正确 |
| 加权 LPT | 固定输入（含极端权重）→ 期望分片数 K 与各片负载；验证 `max(load) - min(load)` 在容差内；验证每片 case 数 ≤ 目标上限 |
| 分片数边界 | `N=89, target=5 → K=18`；`N=3, target=5 → K=1`；`N=0 → raise` |
| 预校验 | 清单含不存在目录 → raise 并给出缺失项；清单有重复 → raise；并集缺 case → raise |
| 状态机与租约 | `acquire→heartbeat→release` 状态迁移；`reclaim_expired` 只回收过期 running；`attempts >= max` → `failed_manual` |
| 命令构建 | socket/dind 两模式命令正确（路径语义、`--include-task-name` 多值、`-w`、`--monitor-port`）；`--agent-api-key` 脱敏 |
| 进度降级 | monitor HTTP 超时 → 回退目录扫描；`*/result.json` 计数正确 |
| 合并算法 | 构造 2~3 个分片 `JobResult`，逐字段验证 `avg_score`（按 trial 加权）/ `reward_distribution` / `exception_distribution` / `n_errors` / `pass_at_k`（按 task 数加权）；与"等效单机全量 `JobResult`"对比完全一致 |
| 合并 schemas | 输出 JSON 的字段名/类型与 ais_bench `<dataset_abbr>.json` 完全对齐；`HarborSummarizer._build_row` 能正确读出 `correct/wrong/exception` |
| trial 重名处理 | 分片间 trial_name 冲突 → 追加后缀且目录名同步 |

### 6.2 接口测试

| 接口 | 校验点 |
|---|---|
| `POST /api/agent-eval/jobs` | 必填字段缺失 → 400；`shard_size_target` 越界（<2 或 >20）→ 400；`dataset_path` 不存在/无合法 case → 400；正常 → 201 且返回 `job_id` + 分片清单 |
| `GET /jobs/{job_id}/shards` | 分片数量、字段完整性；不存在 job → 404 |
| `POST /jobs/{job_id}/shards/{shard_id}/retry` | 仅 `failed_manual` 可分片可重试；其它状态 → 409；不存在 → 404 |
| `GET /jobs/{job_id}/result` | 合并前 → 409/202；合并后 → schema 完整、字段类型正确 |
| `POST /jobs/{job_id}/merge` | 幂等（重复调用结果一致）；分片未全终态 → 409 并列出未完成分片 |
| Harbor Monitor HTTP | `GET /api/health` 200；`/api/tasks/{model}/{dataset}` 返回派生快照字段（`n_total/n_done/n_error`）；不可达时平台降级路径生效 |

### 6.3 业务场景测试

1. **4 机 18 片全量一致性（核心场景）**
   - 预置：4 台执行机、同一 agent/模型端点、`-k 1`、`shard_size_target=5`。
   - 操作：跑 `terminal-bench-2-1`（89 题）多机测评 → 等待全部分片终态 → 触发合并。
   - 期望：`total_count=89`；合并后的 `avg_score` / `reward_distribution` / `exception_distribution` / `pass_at_k` 与**单机全量跑**逐字段一致（容差 `1e-6`）；`HarborSummarizer` 读出的 `correct/wrong/exception` 与单机一致。
2. **加权均衡有效性**
   - 预置：使用真实的 `estimated_duration_sec` 权重。
   - 期望：各分片实际时长极差显著小于"等权平均分片"的极差；`max(分片时长) / mean(分片时长) < 1.3`。
3. **分片失败重试**
   - 预置：第 2 台机在跑某分片时被强制 kill。
   - 期望：租约过期 → 分片回队 → 重新分配到其它机 → 分片成功；最终结果仍完整；`attempts` 记录为 2。
4. **异常 case 续测**
   - 预置：某分片含 1 个注入的异常 case。
   - 操作：`--reuse <ts> --purge-exception-cases` 重跑该分片。
   - 期望：仅异常 case 重跑，其余 trial 复用；分片结果更新且不重复计数。
5. **dind 模式端到端**
   - 预置：dind 容器 + case 镜像包。
   - 期望：与 socket 模式合并结果一致。
6. **K=1 退化**
   - 预置：`shard_size_target=89`。
   - 期望：单分片，端到端与单机跑完全一致（回归保证）。

### 6.4 异常场景测试

| 场景 | 触发方式 | 期望 |
|---|---|---|
| 执行机掉线 | kill 执行机进程 / 断网 | 租约过期回收，分片重分配；无重复执行、无结果丢失；容器被兜底清理 |
| 分片超时 | 注入超长 case / 调小租约时长 | 租约回收 + 重试；达到 `max_attempts` → `failed_manual`，**不阻塞其它分片** |
| monitor 不可达 | 关闭 `--monitor-port`（传 0） | 平台降级为心跳 + 目录扫描，进度仍可见（粒度变粗） |
| 分片清单写错 | 故意写入不存在的 case 名 | CLI 侧 `ValueError: No tasks matched the filter(s) ...`（C3）→ 分片快速失败并上报明确原因 |
| `-p` 指错层级 | 指向数据集根而非 `tasks/` | 0 case → 过滤为空报错；平台预校验拦截 |
| 合并校验失败 | 人为漏传 1 个分片产物 | 校验拦截（并集 != 全集）→ 拒绝合并并定位到缺失分片 |
| 各分片参数漂移 | 人为改某分片的 `-k` | `fingerprint` 不一致 → 拒绝合并；`pass_at_k` 若强行合并则置 `{}` 并标注 |
| 部分分片失败 | 让 1 个分片始终失败到 `failed_manual` | 仍可合并其余分片；结果标 `partial: true`；平台展示明确覆盖缺口（缺失 case 列表） |
| 产物权限异常 | socket 模式 root 属主 | 平台用一次性容器调整属主后成功合并（R6） |
| 模型服务 5xx/限流 | Mock 模型服务返回 429 | 平台不产生"无限重试"；按 Harbor `RetryConfig.exclude_exceptions` 语义记录为确定性失败，分片级失败才触发退避重试 |
| 重复领取 | 并发调用 `acquire` | 行级锁保证同一分片只被一台机领取；测试并发 20 次 acquire 无重复 |
| 合并幂等 | 连续调用 `merge` 两次 | 输出文件字节一致（除时间戳字段） |

---

## 附录 A：源码依据索引

| 事实 | 文件 |
|---|---|
| `task_names` / `exclude_task_names` / `n_tasks` 过滤语义与空结果报错 | [job/config.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/job/config.py#L118-L152) |
| 本地数据集按 `path.iterdir()` 收集 case、`source=path.name` | [job/config.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/job/config.py#L166-L185) |
| `LocalTaskId.get_name()` = 目录名 | [task/id.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/task/id.py#L23-L32) |
| CLI → args 映射（`include_task_name → task_names`） | [workers.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/cli/workers.py#L891-L900) |
| CLI 参数定义（`--include-task-name` / `--monitor-port` / `--purge-exception-cases`） | [argument_parser.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/cli/argument_parser.py#L313-L399) |
| `work_dir` 追加时间戳、`-r <ts>` 确定性目录 | [config_manager.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/cli/config_manager.py) |
| ais_bench 结果 JSON 生成逻辑（`avg_score` 等字段口径） | [harbor_task.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/tasks/custom_tasks/harbor_task.py) |
| 分片 JOB 目录与 resume 判定（`details/config.json`） | 同上 |
| 汇总表读取口径（`results/<model_abbr>/<dataset_abbr>.json`） | [summarizers/harbor.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/summarizers/harbor.py) |
| monitor HTTP 端点 | [harbor_monitor.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/runners/harbor_monitor.py) |
| monitor server 启动与端口日志 | [harbor_runner.py](file:///d:/group_dev/adapt_harbor/benchmark/ais_bench/benchmark/runners/harbor_runner.py) |
| trial 目录命名规则 | [trial/config.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/trial/config.py) |
| trial 产物文件清单 | [trial/paths.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/trial/paths.py) |
| trial 结果结构 `TrialResult` | [trial/result.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/trial/result.py) |
| `JobResult` / `JobStats` 结构与 evals key | [job/result.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/job/result.py) |
| `pass@k` 计算语义 | [utils/pass_at_k.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/utils/pass_at_k.py) |
| viewer 发现 job/trial 的规则 | [viewer/scanner.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/viewer/scanner.py#L54-L111) |
| socket/dind 用法与故障排查 | [agent_runtime/USAGE.md](file:///d:/group_dev/adapt_harbor/benchmark/docker/agent_runtime/USAGE.md) |
| 数据集 89 个 case 清单 | [dataset.toml](file:///d:/group_dev/adapt_harbor/terminal-bench-2-1/tasks/dataset.toml) |
| 单 case 权重来源样例 | [build-cython-ext/task.toml](file:///d:/group_dev/adapt_harbor/terminal-bench-2-1/tasks/build-cython-ext/task.toml) |
