# AISBench 接入 Harbor Agent 测评实现设计说明书

> 目标读者：开发、测试、评审。本文说明「在 AISBench 中新增/改造了哪些东西」以实现基于 Harbor 的 Agent 通用测评，所有图统一约定：**蓝色节点 / 「✅新增」标记 = 本 Story 新增**，**白色节点 / 「🧩现有」标记 = 既有组件（仅被复用或为隔离做惰性化改造）**。

图例：
- `✅新增`：本次新写的模块 / 新加的功能点
- `🧩现有(改造)`：既有组件，为支持依赖隔离或承接函数做了惰性导入 / 小改动
- `🧩现有(复用)`：既有组件，直接复用不改
- `⚙️外部组件`：Harbor / 模型服务（vLLM）等外部依赖

---

## 1. Story概述（必要）

AISBench 原生只支持「开放式推理（infer）→ 评估（eval）→ 汇总（viz）」的标准化评测链路，其必装依赖 `requirements/runtime.txt` 非常庞大（torch / transformers / datasets / opencv 等）。而 Harbor 是一个独立的 Agent 评测框架，其 Job（每 case 在独立沙箱容器中运行 Agent → 验证）与 AISBench 的 inference/eval 模型完全不同，二者集成存在两类矛盾：

1. **依赖冲突**：把 Harbor 接入 AISBench 原生运行时，会引入 Harbor 依赖（pydantic/fastapi/litellm/typer 等）与 AISBench 原生庞大依赖相互拉扯，且 AISBench 无 torch 环境无法 import；
2. **语义鸿沟**：Harbor 中不同 Agent（terminus-2、claude-code、mini-swe-agent…）对同一含义参数（模型服务 base url / api key / model_info / 模型调用方式）的传入方式不同（有的走 kwargs、有的走环境变量），用户难以用一套统一参数接入；
3. **执行形态差异**：AISBench 的 Runner 以「GPU 池 + 子进程」拉任务，而 Harbor Job 自带沙箱/验证器/代理并发调度，AISBench 需要专属 Runner 承接，并能实时感知每个 Harbor case 的执行状态。

本 Story 在 AISBench 中新增一套**完全独立的 Agent 测评链路**（`--mode agent`）：新建专属 Worker、专属 Runner、专属 Monitor（含 HTTP 实时服务）、兼容全部 Harbor Agent 的 Task、统一参数适配器、独立精简依赖集，使「安装 agent.txt → 一行命令拉起 Harbor 评测 → 实时查看每 case 状态 → 输出单表 + csv」成为可能，且不破坏 AISBench 任何既有功能。

**对外承诺的四个最终能力**：
1. 一条 workflow：`ais_bench <config> --mode agent` 直接执行 Harbor job；
2. 实时监控：`HarborMonitorServer` 暴露任务总览（= result.json 原文）与每 case 原始结果；
3. 统一参数：`AgentParamAdapter` 把统一语义参数自动转换为各 Agent 私有参数；
4. 依赖隔离：仅安装 `requirements/agent.txt` 即可运行，原生 `runtime.txt` 与既有功能零影响。

---

## 2. Story上下文（必要）

下图展示 AISBench（本 Story 新增组件 vs 既有组件）与 Harbor、模型服务（vLLM）及落盘文件系统之间的整体交互关系。

```mermaid
flowchart TB
    subgraph AISBench["AISBench 进程（mode=agent）"]
        CLI["🧩现有(复用) TaskManager/ConfigManager/ArgumentParser"]
        WF["✅新增 AgentEval(BaseWorker) + WORK_FLOW agent/agent_viz"]
        PARTI["🧩现有(复用) NaivePartitioner"]
        RUN["✅新增 HarborRunner(BaseRunner)"]
        TASK_B["✅新增 HarborAgentTask(HarborTask)"]
        MON["✅新增 HarborMonitor + HarborMonitorServer"]
        ADAPT["✅新增 AgentParamAdapter"]
        SUMM["✅新增 HarborSummarizer(重设计)"]
        BOARD["🧩现有(改造) TasksMonitor 看板 + 实时指标"]
        ISO["🧩现有(改造) 全链路惰性导入(隔离)"]

        CLI --> WF
        WF --> PARTI
        PARTI --> RUN
        RUN -- 模式B:子进程 --> TASK_B
        RUN -- 模式A:进程内 --> TASK_B
        RUN --> MON
        RUN --> BOARD
        TASK_B --> ADAPT
    end

    subgraph HARBOR["⚙️外部: Harbor 0.21.0"]
        JOB["Job / JobConfig"]
        AGENT["AgentConfig - 全部Agent"]
        SANDBOX["沙箱容器(每case)"]
        JOB --> |"适配器产物显卡kwargs/env/deps"| AGENT
        JOB --> SANDBOX
    end

    subgraph VLLM["⚙️外部: 模型服务(vLLM)"]
        API["OpenAI兼容 /chat/completions"]
    end

    subgraph FS["📁 落盘文件"]
        RESULT_JSON["results/{model}/{dataset}/details/result.json\n(JobResult: stats.evals.exception_stats)"]
        CASE_DIRS["results/{model}/{dataset}/details/{trial_name}/"]
        SUMMARY["results/{model}/{dataset}.json + summary/summary_*.csv"]
    end

    TASK_B --> JOB
    TASK_B --> SUMM
    TASK_B --> ADAPT
    AGENT --> API
    JOB --> RESULT_JSON
    JOB --> CASE_DIRS
    TASK_B --> RESULT_JSON
    MON -- "定时读 result.json + cases" --> FS
    RUN -- "--purge-exception-cases 删异常case目录" --> CASE_DIRS
    SUMM -- "读 results/*.json → 打印表格 + 写csv" --> SUMMARY
```

---

## 3. 功能点分解（必要）

| 序号 | 功能点名称 | 功能点描述 |
|--|--|--|
| 1 | 新增 Agent workflow | `WORK_FLOW` 增加 `agent=[AgentEval, AccViz]` 与 `agent_viz=[AccViz]`；`--mode` 可选值增加 `agent` / `agent_viz`；新增专属 worker `AgentEval`（update_cfg 合并 CLI 参数、指派 HarborRunner/HarborAgentTask/NaivePartitioner；do_work 复用 partitioner→clear_repeat_tasks→runner 骨架）。 |
| 2 | Agent CLI 参数组 | `_agent_parser()` 新增 `agent_args` 组：`-a/--agent`、`--agent-import-path`、`--model`、`--api-base`、`--agent-api-key`、`--ak/--agent-kwarg`、`--ae/--agent-env`、`--agent-deps`、`-p/--agent-dataset-path`、`-d/--dataset`、`-n/--n-concurrent`、`-k/--n-attempts`、`-e/--environment`、`--timeout-multiplier`、`--max-retries`、`--include/exclude-task-name`、`--n-tasks`、`--disable-verification`、`--force-build/--no-force-build`、`--host-network`、`--delete/--no-delete`、`--purge-exception-cases`、`-q/--quiet`、`-y/--yes`、`--env-file`、`--monitor-port`。 |
| 3 | Harbor 专属 Runner | `HarborRunner(BaseRunner)`：按任务数分流——单任务进程内直跑（日志直出）、多任务子进程拉起 + 主进程看板；维护监控服务与看板生命周期；`--purge-exception-cases` 执行前清理异常 case 目录。 |
| 4 | 实时监控（Monitor + HTTP 服务） | `HarborMonitor`（两级快照：任务级 + 每 case 级，mtime 增量缓存）+ `HarborMonitorServer`（标准库 http.server）：`/api/tasks/{模型}/{数据集}/` 返回 **result.json 原文**、`/api/tasks/{模型}/{数据集}/{case}` 返回 **case 原始 result.json**，另保留派生快照端点。 |
| 5 | 兼容全部 Agent 的 Task | `HarborAgentTask(HarborTask)`：名称/import_path 传原始字符串，完整透传 0.21.0 的 `AgentConfig/JobConfig/DatasetConfig/EnvironmentType` 字段；支持本地路径/registry/package 数据集来源；复用旧 HarborTask 结果落盘与断点续跑。 |
| 6 | 参数适配器 | `AgentParamAdapter`：统一参数（api_base/api_key/llm_kwargs/model_info）→ 各 Agent 私有 kwargs/env（显式映射 + 描述符动态发现 + 兜底约定 + 按 Agent 注入默认 kwargs + 向后兼容直通）。 |
| 7 | 单表 + 单 csv 汇总 | 重设计 `HarborSummarizer`（不再继承 DefaultSummarizer）：仅打印一张表格、仅落一个 csv，列为 `agent/model_name/dataset/avg_score/correct/wrong/exception`，`COLUMNS` 数据驱动可自由拓展。 |
| 8 | 独立依赖集 | 新增 `requirements/agent.txt`（harbor + 核心 CLI 依赖，无 torch/transformers/datasets/opencv）；`setup.py` 增加 `extras_require["agent"]`；既有 `runtime.txt` 与默认安装不动。 |
| 9 | CLI 导入链惰性化（隔离改造） | `tasks/__init__.py`、`summarizers/__init__.py`、`datasets/__init__.py`、`utils/file/__init__.py` 改为 PEP 562 惰性再导出；`local.py`、`load_tokenizer.py`、`icl_base_local_inferencer.py`、`utils/config/run.py` 中 torch/transformers 函数内导入；`config_manager.py` custom dataset 惰性导入。 |
| 10 | 看板实时指标 | `HarborAgentTask._refresh_progress_metrics()` 每 2s 读 `result.json` 汇总正确/错误/异常/平均分写入任务状态 `other_kwargs`，`TasksMonitor` 看板 "Extend Parameters" 列实时展示。 |
| 11 | Ctrl+C 优雅回收 | 看板立即停止、心跳等待 Harbor 子进程回收容器、超时 SIGTERM/SIGKILL 兜底、`SystemExit(130)`；子进程 `except BaseException` 保证状态线程退出。 |
| 12 | 异常用例自动重试 | `--purge-exception-cases`（仅 `--reuse` 时生效）：执行前从各任务 `result.json` 的 `exception_stats` 获取异常 case 名，删除同目录下对应 case 目录，使 Harbor 重建 job 时自动重跑。 |

---

## 4. 实现设计（必要）

### 4.1 功能实现思路

**核心思路：在既有 registry 体系（PARTITIONERS / RUNNERS / TASKS / SUMMARIZERS）上"旁挂"一条独立的 Harbor 链路，而不是改造原生 infer/eval 链路。**

- **Workflow 层**：沿用 `WORK_FLOW` 机制，新增 `agent`（AgentEval 拉任务 + AccViz 汇总）与 `agent_viz`（仅汇总）。`AgentEval` 与既有 `Eval` 结构同构（update_cfg + do_work），保证与其他 mode 行为一致。
- **Runner 层**：`HarborRunner` 不依赖 GPU 池，按任务数分流。单任务（Mode A）在进程内直跑 `HarborAgentTask`，日志直接打印；多任务（Mode B）每个 task 子进程拉起（复用 `task.get_command` + 临时 param file + out 日志重定向），主进程启动 `TasksMonitor` 看板。
- **Task 层**：`HarborAgentTask` 继承旧 `HarborTask`，**重写** `JobConfig` 构建（严格对齐 harbor 0.21.0，不受旧 0.6.1 实现误导），**复用** `_dump_eval_results / _resume_job / _run_with_tqdm`，从而满足「结果落盘格式与旧版一致、断点续跑行为一致」的兼容性要求。
- **参数适配**：`AgentParamAdapter.translate()` 输入统一语义 dict，输出 `{kwargs, env}`，在 `_build_agents` 里按优先级合并（translated < 配置原始 < CLI 直读），并自动继承宿主代理环境变量。
- **监控**：`HarborMonitor` 以 harbor 落盘文件为唯一信息源，监控线程定时扫描；`HarborMonitorServer` 用标准库 `http.server` 暴露只读 JSON 端点，直接透出原始 result.json。
- **依赖隔离**：将 CLI 导入链上所有重型第三方依赖（torch/transformers/huggingface datasets/plotly）惰性化（PEP 562 `__getattr__` 或函数内 import），使 `from ais_bench.benchmark.cli.workers import WORK_FLOW` 在无 torch 环境可用；新增独立 `requirements/agent.txt`。

**对既有功能的影响**：
- 不改原生 infer/eval/perf 数据流；`runtime.txt`、默认安装、`all/infer/eval/perf` 等既有 workflow 完全不动；
- 惰性化改造仅改变导入时机，不改行为（完整环境下所有类仍照常可导、命名空间一致）；
- `datasets`/`tasks`/`summarizers`/`utils.file` 的惰性再导出对既有注册表加载（按点号路径直接加载子模块）无副作用；
- `runners/base.py`、`tasks/custom_tasks/harbor_task.py` 仅做非破坏性增强（新增钩子 / 抛出 BaseException）。

### 4.2 功能实现设计

#### 4.2.1 流程图

```mermaid
flowchart TD
    A["🧩现有 ai_bench <config> --mode agent" ] --> B["✅ AgentEval.update_cfg\n合并CLI agent参数→models/datasets\n指派 eval.runner=HarborRunner, task=HarborAgentTask\npurge_exception_cases = (--purge-exception-cases 且 --reuse)"]
    B --> C["✅ AgentEval.do_work\nNaivePartitioner → clear_repeat_tasks → RUNNERS.build(HarborRunner)(tasks)"]

    C --> D{任务数量}
    D -- "==1 (模式A)" --> E["✅ HarborRunner 进程内直跑\nHarborAgentTask.run(无子进程, 日志直出, 不启看板)"]
    D -- ">1 (模式B)" --> F["✅ HarborRunner 子进程拉起×N\n主进程 TasksMonitor 看板 + 实时指标"]

    E --> E1["✅ AgentParamAdapter.translate\ntranslated < 配置原始 < CLI直读\n自动继承代理env"]
    F --> F1["✅(子进程) 同上 AgentParamAdapter"]

    E1 --> G["✅ HarborAgentTask._build_job_config\nAgentConfig/JobConfig/DatasetConfig(0.21.0全字段透传)"]
    F1 --> G

    G --> G1{"存在 details/config.json?"}
    G1 -- "是" --> G2["🧩现有(复用) _resume_job 断点续跑"]
    G1 -- "否" --> G3["🧩现有(复用) _run_with_tqdm 运行"]
    G2 --> MON["✅ HarborMonitor+Server\n每2s读 result.json→看板其他_kwargs / HTTP"]
    G3 --> MON
    G3 --> SUMM["✅ HarborSummarizer 读 results/*.json\n打印单表 + 写 summary/*.csv"]
    G2 --> SUMM
```

#### 4.2.2 流程说明

| 步骤 | 功能 | 输入/输出 | 异常处理 |
|---|---|---|---|
| AgentEval.update_cfg | 把 CLI agent 参数合并进 cfg、指派 runner/task；计算 purge 开关 | 输入 cfg；输出含 eval.runner 的 cfg | 无 |
| AgentEval.do_work | 建 partitioner 划分 model×dataset、去重任务、build runner 执行 | 输入 cfg；输出 `[(task_name, exit_code)]` | runner 异常向上抛 |
| HarborRunner.launch | purge 后按任务数分流 | 输入 tasks list | 无 |
| 模式A（单任务） | 进程内直跑 HarborAgentTask，日志直出；启 Monitor+Server，不启看板 | 输出 `(name, exit_code)` | except → return (name,1) |
| 模式B（多任务） | 每 task 子进程拉起（Popen.wait 不 SIGKILL）；主进程看板+指标 | 输出 status list | Ctrl+C → 停看板/心跳/超时兜底 → SystemExit(130) |
| _build_job_config | 构建 0.21.0 JobConfig | 输入 dataset args + model cfg | 数据集路径/枚举非法报清晰错误 |
| 断点续跑 | 检测 `details/config.json` 存在则 `_resume_job` | 输出 (job, job_result) | config 缺失抛 ValueError |
| Monitor/Server | 定时扫描落盘 + HTTP 只读响应 | 输出 JSON（result.json 原文 / case 原文 / 派生快照） | 文件缺失返回 404 / None |
| Summarizer | 汇总单表 + 单 csv | 输入 results/*.json；输出打印 + summary csv | 无结果则 warning 返回 |

#### 4.2.3 类图

```mermaid
classDiagram
    class BaseWorker {
        <<abstract>>
        +args
        +skip
        +update_cfg(cfg)
        +do_work(cfg)
    }
    class AgentEval {
        +args
        +skip
        +RUNNER_TYPE = HarborRunner
        +TASK_TYPE = HarborAgentTask
        +update_cfg(cfg)
        +do_work(cfg)
        -_apply_cli_args(cfg)
    }
    class BaseRunner {
        <<abstract>>
        +task_cfg
        +debug
        +launch(tasks)
        +__call__(tasks)
    }
    class HarborRunner {
        +max_num_workers
        +monitor_port
        +refresh_interval
        +cleanup_timeout
        +purge_exception_cases
        -_active_popens
        +launch(tasks)
        -_launch_inline(task)
        -_launch_multi(tasks)
        -_start_task_board()
        -_stop_board(board)
        -_wait_for_cleanup(timeout)
        -_terminate_popens(popens)
        -_purge_exception_cases(job_dir)
        -_run_tasks(tasks)
        -_launch(task)
        -_task_job_dir(task)
    }
    class BaseTask {
        <<abstract>>
        +work_dir
        +model_cfg
        +dataset_cfgs
        +task_state_manager
        +run(task_state_manager)
        +get_command(cfg_path, template)
        +get_log_path(file_extension)
    }
    class HarborTask {
        +job / job_dir / job_result
        -_progress_job_dir
        +run(task_state_manager)
        -_set_api_key()
        -_prepare_out_dir()
        -_run_harbor_job()
        -_run_with_tqdm(config, total_tasks)
        -_resume_job(job_path)
        -_dump_eval_results(job, job_result)
        #_refresh_progress_metrics()
    }
    class HarborAgentTask {
        -_last_metrics_ts
        +_build_job_config(args)
        -_build_agents(model_cfg)
        -_apply_environment(args)
        +_refresh_progress_metrics()
        -_job_metrics(job_dir)
    }
    class AgentParamAdapter {
        +EXPLICIT_MAP
        +AGENT_DEFAULT_KWARGS
        +translate(agent_name, unified) dict
    }
    class HarborMonitor {
        -_lock / _tasks / _snapshots
        -_job_result_cache / _case_cache
        +register_task(task_name, status_file, job_dir)
        +start() / stop()
        +snapshot(task_name)
        +cases(task_name)
        +jobs()
        +task_info(task_name)
        +raw_job_result(task_name)
        +raw_case_result(task_name, case)
    }
    class HarborMonitorServer {
        +host / port
        -_httpd / _thread
        +start()
        +stop()
    }
    class TasksMonitor {
        +tasks_state_map
        +launch_state_board()
        +stop_state_board()
        -_display_task_state(stdscr)
        -_update_tasks_progress()
    }
    class HarborSummarizer {
        +COLUMNS
        +work_dir
        +summarize(time_str)
        -_build_row(model_cfg, dataset_abbr)
    }

    BaseWorker <|-- AgentEval : ✅新增
    BaseRunner <|-- HarborRunner : ✅新增
    BaseTask <|-- HarborTask : 🧩现有
    HarborTask <|-- HarborAgentTask : ✅新增
    AgentEval --> HarborRunner
    AgentEval --> HarborSummarizer
    HarborRunner --> HarborAgentTask
    HarborRunner --> TasksMonitor : 🧩现有(改造)
    HarborAgentTask --> AgentParamAdapter
    HarborRunner --> HarborMonitor
    HarborMonitor --> HarborMonitorServer
```

#### 4.2.4 类图说明

**✅新增**
- `AgentEval(BaseWorker)`：`update_cfg` 合并 CLI 参数并指派 `eval.runner.type=HarborRunner`、`eval.runner.task.type=HarborAgentTask`、`partitioner=NaivePartitioner`、注入 `work_dir/results/` 及 monitor/cleanup/purge 等 runner 参数；`do_work` 复用 partitioner→runner 骨架。
- `HarborRunner(BaseRunner)`：核心编排。属性含 `monitor_port / jobs_dir / keep_tmp_file / debug / cleanup_timeout / purge_exception_cases / _active_popens`。模式 A 进程内直跑；模式 B 子进程并发 + 看板；含 `_purge_exception_cases`、`_wait_for_cleanup`、`_terminate_popens`、`_stop_board`。
- `HarborAgentTask(HarborTask)`：重写 `_build_job_config`/`_build_agents`（0.21.0 严格对齐），新增 `_refresh_progress_metrics`/`_job_metrics`（看板实时指标）与代理环境继承；复用父类落盘/续跑/tqdm。
- `AgentParamAdapter`：`translate(agent_name, unified) -> {"kwargs":..., "env":...}`；`parse_env_strings/parse_kwarg_strings` 解析 CLI 列表。
- `HarborMonitor` / `HarborMonitorServer`：监控快照 + 标准库 HTTP 服务，透出 result.json 原文与 case 原文。
- `HarborSummarizer`：独立汇总器（单表 + 单 csv）。

**🧩现有**
- `HarborTask`（改造）：新增 `_refresh_progress_metrics` 无操作钩子；`__main__` 的 `except Exception→BaseException`。作为 `HarborAgentTask` 的父类复用。
- `TasksMonitor`（改造）：新增 `stop_state_board()` 停止标志。
- `BaseWorker/BaseRunner/BaseTask`（复用）：继承与被 build_from_cfg 实例化的基类。
- `Partitioner/RUNNERS/TASKS/SUMMARIZERS` registry（复用）：`PARTITIONERS.build / RUNNERS.build / TASKS.build / build_from_cfg`。

#### 4.2.5 时序图

```mermaid
sequenceDiagram
    autonumber
    participant User as 用户
    actor CLI as TaskManager
    actor W as AgentEval
    actor R as HarborRunner
    actor T as HarborAgentTask
    participant A as AgentParamAdapter
    participant H as Harbor(0.21.0) Job
    participant M as HarborMonitor+Server
    participant S as HarborSummarizer

    User->>CLI: ais_bench <cfg> --mode agent -a terminus-2 ...
    CLI->>W: update_cfg(合并CLI参数, 指派runner/task)
    CLI->>W: do_work(cfg)
    W->>R: RUNNERS.build(HarborRunner)(tasks)
    R->>T: launch（模式A/B）
    T->>A: translate(agent_name, unified)
    A-->>T: {kwargs, env}
    T->>H: Job.create(config) + run()
    H-->>T: job_result
    T-->>R: (task_name, exit_code)
    R->>M: start/stop monitor
    M-->>M: 每2s扫描落盘
    User->>M: curl /api/tasks/{m}/{d}/ 与 /{case}
    M-->>User: result.json 原文
    R->>S: summarize(results)
    S-->>User: 打印单表 + 写csv
```

#### 4.2.6 时序图说明

1. 用户以命令行覆盖常用参数启动 `agent` mode；`TaskManager` 构建 `AgentEval` 并 load_config（config 读入方式与 AISBench 原有一致：`ais_bench <cfg> --mode agent`）。
2. `AgentEval.update_cfg` 将 CLI 参数写入 `models[0]`/`datasets[*].args`，并配置 runner/task/partitioner。
3. `do_work` 用 partitioner 划分 tasks 后交由 `HarborRunner` 执行。
4. `HarborRunner.launch` 按任务数分流；单任务进程内直跑，多任务子进程 + 看板。
5. `HarborAgentTask` 构建 JobConfig 前调用 `AgentParamAdapter` 把统一参数转为各 Agent 私有 kwargs/env。
6. 构建 0.21.0 `JobConfig` 后 `Job.create(config).run()` 执行；每 case 在沙箱容器中跑 Agent → 验证，并持续写落盘文件。
7. job 完成后返回 `job_result`；`_dump_eval_results` 落盘 summary json。
8. Runner 生命周期内启动/停止 Monitor；Monitor 每 2s 扫描落盘，Server 对外提供只读 HTTP。
9. 用户可随时 `curl` 获取任务总览（result.json 原文）或某 case 原始结果。
10. 全部任务结束 → `HarborSummarizer` 读取各 `results/{model}/{dataset}.json`，打印单表并落 csv。

#### 4.2.7 HarborRunner 详细设计

**职责**：承接 `AgentEval.do_work` 产出的 tasks，决定以「进程内直跑」还是「子进程 + 看板 + 监控」方式执行 Harbor job，并管理监控服务、看板、异常 case 清理与中断回收的完整生命周期。顶层不对 Harbor 做任何 import，保证非 agent 环境仍可加载本模块。

**成员与含义**

| 成员 | 类型 / 默认 | 说明 |
|---|---|---|
| `task_cfg` | ConfigDict | HarborAgentTask 的 type 配置（来自 eval.runner.task） |
| `max_num_workers` | int = 1 | 模式 B 并行拉起子进程的最大 Worker 数 |
| `monitor_port` | int = 0 | HTTP 监控服务端口；0 = 关闭服务 |
| `refresh_interval` | float = 0.5 | Monitor 扫描与看板刷新周期（秒） |
| `jobs_dir` / `keep_tmp_file` | str / bool | 兼容保留；临时 param 文件是否保留 |
| `debug` | bool | debug 模式跳过看板 |
| `cleanup_timeout` | float = 120 | Ctrl+C 后等待 Harbor 子进程回收容器的最大秒数 |
| `purge_exception_cases` | bool = False | 执行前清理异常 case 目录（由 CLI `--purge-exception-cases` 且 `--reuse` 注入） |
| `_active_popens` / `_popen_lock` | list / Lock | 记录仍在运行的子进程，供中断回收追踪 |

**关键流程**

1. `launch(tasks)`：若 `purge_exception_cases` 开启，先对每个 task 执行 `_purge_exception_cases(job_dir)`；随后按 `len(tasks)` 分流：`==1` 走 `_launch_inline`，否则走 `_launch_multi`。
2. **模式 A（单任务，进程内）** `_launch_inline`：构建 `HarborMonitor`，以 `status_file=None` + `job_dir=_task_job_dir(task)` 注册任务并启动；启动 `HarborMonitorServer`；`TASKS.build` 出 `HarborAgentTask` 后**在主进程内**调 `run(task_state_manager=None)`（无子进程、日志直出、不启看板）；`finally` 停 Server + Monitor，返回 `(name, 0)`。
3. **模式 B（多任务，子进程）** `_launch_multi`：为每个 task 注册 `status_file`（`work_dir/status_tmp/tmp_<task>.json`）与 `job_dir`；启动 Monitor + Server；`_start_task_board` 启动 `TasksMonitor` 看板线程；`_run_tasks` 并发/串行拉起子进程。
4. `_run_tasks`：`max_num_workers<=1` 时顺序 `_launch`；否则 `ThreadPoolExecutor` 提交，`KeyboardInterrupt` 时 cancel 未完成 future 后 `raise`，`finally` 里 `shutdown(wait=False)`（不在中断时阻塞 join 工作线程）。
5. `_launch`（子进程拉起）：`TASKS.build` → `built.cfg.dump(param_file)` → `built.get_command(cfg_path, template)` → `open(out_path)` 重定向 → **`Popen` + `wait()`**（不用 `subprocess.run`，避免中断时 SIGKILL 打断 Harbor 容器回收）；`popen` 登记进 `_active_popens`，仅**正常完成**才移除。

**作业目录推导** `_task_job_dir(task)`：`task['work_dir']/results/{model['abbr']}/{dataset['abbr']}/details`，与 `HarborAgentTask.out_detail_dir/details` 一致。

**异常 case 清理** `_purge_exception_cases(job_dir)`：读 `job_dir/result.json`，从 `stats.evals[*].exception_stats[*]` 及 `trial_results[*].exception_info` 提取异常 case 名集合，逐个 `shutil.rmtree(job_dir/<case名>)`（只删真正存在的目录），删除即打印日志；不匹配任何异常名则直接返回。

**中断回收**：捕获 `KeyboardInterrupt` →
1. `_stop_board(board)` 立即停看板（终端恢复）；
2. 打印「Harbor subprocesses received SIGINT and are recycling their containers; waiting for cleanup...」；
3. `_wait_for_cleanup(timeout=cleanup_timeout)`：轮询 `_active_popens`，**首条心跳立即打印**、之后每 5s 一条 `Waiting for harbor cleanup (N subprocess(es), Xs)...`；当存活子进程数归零即返回；
4. 超过 `cleanup_timeout` → `_terminate_popens`（SIGTERM → 10s 宽限 → SIGKILL）兜底；
5. `raise SystemExit(130)` 干净退出（不打印调用栈）。
`finally` 中 `board.join(timeout=2)`、`server.stop()`、`monitor.stop()`、`TasksMonitor.rm_tmp_files(work_dir)`。

**异常处理汇总**：模式 A 异常 → `logger.exception` + 返回 `(name, 1)`；子进程非零退出 → 走 `RUNNER_CODES.TASK_FAILED` 记录并返回码；环境/参数非法 → 抛给上层。

**关键 UML 图（状态图）**：描述 `launch` 后 Runner 的完整生命周期与中断回收状态迁移。

```mermaid
stateDiagram-v2
    [*] --> LAUNCH
    LAUNCH --> PURGE : purge_exception_cases 开启
    LAUNCH --> DISPATCH
    PURGE --> DISPATCH : 删除异常case目录
    DISPATCH --> MODE_A : len(tasks)==1
    DISPATCH --> MODE_B : len(tasks)>1
    MODE_A --> RUNNING : 进程内直跑 HarborAgentTask / 日志直出 / 不启看板
    MODE_B --> RUNNING : 子进程并发拉起 / 主进程TasksMonitor看板 / Monitor+Server
    RUNNING --> COMPLETED : 全部任务结束
    RUNNING --> INTERRUPTED : Ctrl+C(KeyboardInterrupt)
    INTERRUPTED --> STOP_BOARD : _stop_board 立即停看板
    STOP_BOARD --> WAIT_CLEANUP : 打印"waiting for cleanup"
    WAIT_CLEANUP --> CLEANED : _active_popens 全部退出
    WAIT_CLEANUP --> FORCE_KILL : 超过 cleanup_timeout
    FORCE_KILL --> CLEANED : SIGTERM→10s→SIGKILL
    CLEANED --> EXIT130 : SystemExit(130)
    COMPLETED --> CLEANUP_FINAL
    EXIT130 --> CLEANUP_FINAL
    CLEANUP_FINAL --> [*] : board.join + server.stop + monitor.stop + rm_tmp_files
```

**状态说明**：`COMPLETED` 为正常路径；`INTERRUPTED` 起为 Ctrl+C 路径，先停看板恢复终端，再等待 Harbor 子进程回收容器（心跳可见），超时则强制终止，最终统一走 `SystemExit(130)` 经 `CLEANUP_FINAL` 释放 Monitor/Server/临时文件。

#### 4.2.8 HarborMonitor 详细设计

**职责**：以 Harbor 落盘文件为唯一信息源，周期性构建每个 task 的「任务级 + 每 case 级」两级快照，并对外提供只读查询（含透出原始 result.json）。全部用标准库，零新增依赖。

**数据模型（两级快照）**

任务级快照 `snapshot(task_name)`：
```json
{
  "task_name": "abbrM/abbrD",
  "status": "not start", "process_id": null,
  "finish_count": null, "total_count": null, "progress_description": null,
  "start_time": null, "log_path": null, "job_dir": ".../details",
  "harbor": { "n_total_trials":..., "n_running_trials":..., "n_completed_trials":...,
              "n_errored_trials":..., "n_pending_trials":..., "n_cancelled_trials":...,
              "n_retries":..., "evals": {} },
  "cases": [ { "trial_name":..., "task_name":..., "status": "running|completed|errored|cancelled",
               "reward":..., "rewards":..., "exception": {...}, "verifier": {...},
               "timings": {...}, "agent": {...}, "extra": {} } ]
}
```

每 case（trial）快照 `_scan_trial(trial_dir)`：
- 有 `result.json`：按 mtime 缓存命中则直接返回；否则 `_case_from_result`（依据 `exception_info` 推导 `completed/errored/cancelled`，读 `verifier_result.rewards`）；
- 无 `result.json`（仍 running）：`_case_from_files`（读 `exception.txt`、判断 `agent/trajectory.json`、`timings.started_at` 用目录 mtime）。

**信息源与增量缓存**
- 任务级：`status_file`（`status_tmp` JSON 列表，逐条 merge 使最新写覆盖）+ `job_dir/result.json`（其 `stats` 全量透传为 `harbor` 字段）；
- case 级：`trial_*/result.json`、`trial_*/exception.txt`、`trial_*/verifier/{reward.json,test-stdout.txt,test-stderr.txt,ctrf.json}`、`trial_*/agent/trajectory.json`、`trial_*/trial.log`；
- 缓存：`_job_result_cache` / `_case_cache` 以「文件绝对路径 + mtime」为 key，mtime 未变则复用，避免高频全量扫描；stdout/stderr 仅取尾部（默认 50 行 / 4096 字符）。

**线程安全 & 生命周期**
- 读写均持 `_lock`；`start()` 启动 daemon `_loop` 线程，每 `refresh_interval` 执行 `refresh()`；`stop()` 置 `_stop` 事件，循环自然退出；单次扫描异常被吞掉不影响主循环。

**查询接口**
- `snapshot(task_name=None)`：单任务或全部任务级快照；
- `cases(task_name)`：某任务的所有 case 快照列表；
- `jobs()`：每任务汇编 `{task_name, job_dir, harbor, case_status_counts}`；
- `raw_job_result(task_name)`：直接返回 `job_dir/result.json` 原文 dict；
- `raw_case_result(task_name, case)`：`case` 支持三种匹配（`trial_00000` 目录名 / 数字序号 `0` / Harbor 任务名如 `astropy__astropy-12907`，后者按 trial 的 `config.json` 任务名匹配），返回该 case 的 `result.json` 原文。

**HarborMonitorServer（HTTP 服务）**
- 基于 `http.server.ThreadingHTTPServer`，daemon 线程 `serve_forever`；`start()` 返回实际绑定端口（`port=0` 则返回 None 不启服务）；`stop()` 调 `shutdown()+server_close()`。
- 路由：`/api/health`、`/api/tasks`、`/api/tasks/{模型}/{数据集}/`（尾斜杠→`raw_job_result` 原文）、`/api/tasks/{模型}/{数据集}/{case}`（→`raw_case_result` 原文）、`/api/tasks/{模型}/{数据集}/cases`（派生明细）、`/api/tasks/{模型}/{数据集}`（派生快照，兼容）、`/api/jobs`；未知路径 404，未完成的 case/任务缺结果返回 404 与明确错误信息，内部异常返回 500。

**异常处理汇总**：文件丢失/JSON 损坏/编码异常统一返回 None 或推导为 running，绝不抛到请求线程；单次 `refresh` 失败吞掉，保持监控循环健壮。

**关键 UML 图（时序图）**：描述监控循环周期刷新与 HTTP 服务对外透出任务的原始/派生信息的交互。左侧为 daemon `_loop` 刷新链路，右侧为用户请求实时查询链路。

```mermaid
sequenceDiagram
    autonumber
    participant MonLoop as Monitor._loop(daemon)
    participant M as HarborMonitor
    participant FS as 落盘文件
    participant Cache as 快照缓存
    participant Server as HarborMonitorServer
    participant User as 用户curl

    Note over MonLoop,FS: 周期性刷新(每 refresh_interval)
    MonLoop->>M: refresh()
    M->>FS: 读 status_file / job_dir/result.json / trial_*
    M->>Cache: 查 mtime 命中?
    Cache-->>M: 命中则直接复用快照
    M->>M: 未命中则解析并写入缓存

    Note over Server,User: 对外只读服务(daemon)
    User->>Server: GET 任务总览(尾斜杠)
    Server->>M: raw_job_result(name)
    M->>FS: 读 job_dir/result.json
    FS-->>M: dict
    M-->>Server: result.json 原文
    Server-->>User: 200 JSON

    User->>Server: GET case 详情
    Server->>M: raw_case_result(name, case)
    M->>FS: 匹配 trial_* 目录名/序号/任务名
    FS-->>M: case result.json
    M-->>Server: case 原文 或 None
    Server-->>User: 200 JSON 或 404
```

**时序说明**：刷新循环与外部请求互不阻塞（M 内部持锁保证快照一致性）；HTTP 响应优先透出**原文**，派生快照（`snapshot/cases/jobs`）作为兼容能力保留。

#### 4.2.9 HarborSummarizer 详细设计

**职责**：读取各 `results/{model}/{dataset}.json` 汇总结果，**仅打印一张大表格 + 仅落一个 csv**，「足够精简、无冗余格式」。为独立类（显式声明，不继承 `DefaultSummarizer`），完全摒除 AISBench 默认的 txt/md/多 metric 透视逻辑。

**列定义（数据驱动，自由拓展）**
```python
COLUMNS = ['agent', 'model_name', 'dataset', 'avg_score', 'correct', 'wrong', 'exception']
```
- 表头 = 列 key（简短英文），列序 = `COLUMNS` 顺序；
- **加列机制**：向 `COLUMNS` 追加一个 key，并在 `_build_row` 的返回 dict 里填充同名 key 即可，`summarize` 与 csv 写入自动适配，无需改其它逻辑。

**构造与汇总**
- `__init__(config)`：存 `model_cfgs = config['models']`、`dataset_cfgs = config['datasets']`、`work_dir = config['work_dir']`；
- `summarize(time_str=None)`：
  1. 遍历 `model_cfgs × dataset_cfgs`，调用 `_build_row(model_cfg, dataset_abbr)`；
  2. `_build_row` 返回 None（结果文件缺失）则跳过；无任何行时 `logger.warning` 并返回；
  3. 打印 `tabulate(table, headers='firstrow', tablefmt='grid')` 单表；
  4. 写 `work_dir/summary/summary_{time_str}.csv`（`csv.writer`，表头 + 每行字符串化，缺列填 `-`）。

**行字段取值**
| 字段 | 来源 |
|---|---|
| `agent` | `model_cfg['agent_name']`（缺省回退 `model_cfg['abbr']`） |
| `model_name` | `model_cfg['model_names']` 逗号连接，空则 `-` |
| `dataset` | `datasets[].abbr` |
| `avg_score` | `results/{model}/{dataset}.json` 的 `avg_score` |
| `correct` | `reward_distribution` 中 `score>=1.0` 的 `count` 之和 |
| `wrong` | `reward_distribution` 中 `0<=score<1.0` 的 `count` 之和 |
| `exception` | `result['n_errors']` |

**异常处理汇总**：结果文件不存在 → 该行跳过（返回 None）；无任何结果 → warning 返回；字段缺省 → 填 `-`。整体「读已落盘结果做纯展示」，不触发 Harbor job、不新增文件格式。

**关键 UML 图（活动图）**：描述 `summarize` 的处理流程与分支。

```mermaid
flowchart TD
    A["开始 summarize(time_str)"] --> B["遍历 model_cfgs × dataset_cfgs"]
    B --> C{"_build_row(model_cfg, dataset_abbr)\n有结果?"}
    C -- "否（结果文件缺失）" --> D["跳过该行"]
    C -- "是" --> E["收集 row\nagent / model_name / dataset /\navg_score / correct / wrong / exception"]
    D --> F{"还有 model×dataset?"}
    E --> F
    F -- "是" --> B
    F -- "否" --> G{"rows 为空?"}
    G -- "是" --> H["logger.warning 返回"]
    G -- "否" --> I["打印 tabulate 单表\n(tablefmt=grid)"]
    I --> J["写 work_dir/summary/summary_<time>.csv"]
    J --> K["结束"]
    H --> K
```

**活动说明**：核心是「数据驱动列」——`COLUMNS` 决定表头与列序，`_build_row` 产出每行 dict；遇到结果缺失自动跳过，全空则告警返回；输出始终为一张表 + 一个 csv。

**与既有流程的衔接**：接口保持 `HarborSummarizer(config=cfg)` + `summarize(time_str=...)`，`AccViz` 的 `build_from_cfg` 构建与调用不变（`workers.py` 中 AccViz 仅对非 accuracy 的 summarize 做 type 兜底，Harbor 场景直接使用本类）。

### 4.3 数据库及文件持久化设计（可选）

本方案无数据库操作；涉及文件落盘如下：

**新增落盘**
- `work_dir/results/{model}/{dataset}/details/<harbor job 目录>`：由 Harbor 0.21.0 写入，含 `result.json`（`JobResult`，其中 `stats.evals[*].exception_stats` 是异常 case 名来源）、`config.json`（供断点续跑检测）、以及每个 case 目录（`details/{trial_name}/`，含该 case 的 `result.json/exception.txt/verifier/agent` 等）。
- `work_dir/results/{model}/{dataset}.json`：`_dump_eval_results` 落盘的汇总字段（`total_count/n_errors/avg_score/reward_distribution/exception_distribution/n_total_trials/pass_at_k`），与旧 HarborTask 完全一致。
- `work_dir/summary/summary_{time_str}.csv`：`HarborSummarizer` 落盘的单 csv。
- `requirements/agent.txt`、`configs/agent_example/harbor_agent_task.py`：本体资源。

**隔离改造（不破坏既有文件逻辑）**
- `data/__init__.py`、`tasks/__init__.py`、`utils/file/__init__.py` 等改为惰性再导出；完整环境下类照常可导，命名空间一致；注册表按点号路径加载子模块不受影响。

### 4.4 接口描述（必要）

**内部新增接口**
- `BaseWorker.AgentEval.update_cfg(cfg)->ConfigDict`、`.do_work(cfg)`、`._apply_cli_args(cfg)`。
- `HarborRunner.launch(tasks)->list[(name, exit_code)]`；`_purge_exception_cases(job_dir)`；`_wait_for_cleanup(timeout)`。
- `HarborAgentTask._build_job_config(args)->JobConfig`、`._build_agents(model_cfg)->list[AgentConfig]`、`._job_metrics(job_dir)->dict`、`._refresh_progress_metrics()`。
- `AgentParamAdapter.translate(agent_name, unified)->{"kwargs":..., "env":...}`；`parse_env_strings(list)`、`parse_kwarg_strings(list)`。
- `HarborMonitor.register_task(task_name, status_file, job_dir)`、`.snapshot()`、`.cases()`、`.raw_job_result()`、`.raw_case_result()`；`HarborMonitorServer.start()/stop()`。
- `HarborSummarizer.summarize(time_str=None)`（接口与既有 Summarizer 一致，`config=cfg` 构造）。

**对外 HTTP 接口（标准库只读服务，零新增依赖）**
| 端点 | 方法 | 说明 |
|---|---|---|
| `/api/health` | GET | 存活探测 |
| `/api/tasks` | GET | 全部任务级快照列表 |
| `/api/tasks/{模型}/{数据集}/` | GET | **任务总览 = job_dir/result.json 原文**（尾斜杠触发） |
| `/api/tasks/{模型}/{数据集}/{case}` | GET | **case 原始 result.json**（case 可为 `trial_00000` / 序号 `0` / harbor 任务名 `astropy__...`） |
| `/api/tasks/{模型}/{数据集}/cases` | GET | 该 task 每 case 派生状态/成败原因明细 |
| `/api/tasks/{模型}/{数据集}` | GET | 该 task 任务级派生快照（向后兼容） |
| `/api/jobs` | GET | 各 job 进度（聚合计数 + case 状态统计） |

端口由 `--monitor-port` 指定（默认 0 = 关闭）。case 结果未落盘时返回 404。

**第三方 / 服务接口**
- Harbor 0.21.0：`JobConfig` / `AgentConfig` / `DatasetConfig` / `EnvironmentType` / `AgentName` / `harbor.job.Job` / `harbor.cli.utils.run_async`。严格对齐当前 `harbor` 源码参数定义，不沿用 `harbor==0.6.1` 旧定义。
- 模型服务：OpenAI 兼容 `{api_base}/chat/completions`（经各 Agent 私有方式调用，由适配器转换）。

### 4.5 GUI界面（可选）

无 GUI。终端呈现两处：
- `TasksMonitor` 看板（模式 B，curses 交互屏，后台退化为 tqdm 进度条），"Extend Parameters" 列实时显示 `other_kwargs`（含 correct/wrong/exception/avg_score）。
- `HarborSummarizer` 运行结束时打印的单张 `tabulate` 表格。

### 4.6 代码设计（必要）

新增文件（**✅ 全部为本次新增**）与改造文件（**🧩 为惰性化/增强改造**）：

```
benchmark/
├─ requirements/
│  ├─ runtime.txt                     # 🧩 不动（既有原生依赖）
│  └─ agent.txt                       # ✅ 新增：独立Agent依赖集（harbor + 核心CLI）
├─ setup.py                           # 🧩 新增 extras_require["agent"]；parse_line 兼容 -e 无 #egg=
├─ ais_bench/benchmark/
│  ├─ cli/
│  │  ├─ argument_parser.py           # ✅ 新增 _agent_parser() + mode choices + --purge-exception-cases
│  │  ├─ workers.py                   # ✅ 新增 AgentEval + WORK_FLOW agent/agent_viz
│  │  └─ config_manager.py            # 🧩 custom dataset 惰性导入
│  ├─ runners/
│  │  ├─ harbor_runner.py             # ✅ 新增 HarborRunner
│  │  ├─ harbor_monitor.py            # ✅ 新增 HarborMonitor + HarborMonitorServer
│  │  ├─ base.py                      # 🧩 TasksMonitor.stop_state_board + 停止标志
│  │  ├─ local.py                     # 🧩 torch/npu 函数内导入
│  │  └─ __init__.py                  # 🧩 导出 HarborRunner
│  ├─ tasks/
│  │  ├─ __init__.py                  # 🧩 PEP 562 惰性再导出
│  │  └─ custom_tasks/
│  │     ├─ harbor_task.py            # 🧩 新增进度钩子 + except BaseException（父类复用）
│  │     └─ harbor_agent_task.py      # ✅ 新增 HarborAgentTask
│  ├─ utils/
│  │  ├─ agent_params.py              # ✅ 新增 AgentParamAdapter
│  │  ├─ config/run.py                # 🧩 惰性导入 partitioner/runner/task/openicl；跳过agent数据集dummy填充
│  │  └─ file/__init__.py + load_tokenizer.py  # 🧩 PEP562 惰性再导出 + transformers函数内导入
│  ├─ datasets/__init__.py            # 🧩 逐模块 try/except 守卫惰性导出
│  ├─ summarizers/
│  │  ├─ __init__.py                  # 🧩 PEP 562 惰性再导出
│  │  └─ harbor.py                    # ✅ 重设计 HarborSummarizer（单表+单csv）
│  └─ openicl/icl_inferencer/icl_base_local_inferencer.py  # 🧩 DataLoader 惰性导入
└─ ais_bench/configs/agent_example/
   └─ harbor_agent_task.py            # ✅ 新增示例配置（models/datasets 划分）
```

---

## 5 DFX设计（可选）

### 5.1 性能设计（可选）

- Monitor 增量缓存：按「已解析 trial 目录 + 文件 mtime」缓存，仅 mtime 变化才重读 `result.json`/`ctrf.json`；stdout/stderr 只取尾部固定行数；新 case 首次全量解析一次，避免大 job 高频全量扫描。
- 看板实时指标 `_refresh_progress_metrics` 限频 2s/次，读 `result.json` 聚合，不做全量遍历。
- HTTP 服务为标准库 `ThreadingHTTPServer`，单请求开销低；只读响应。
- `--purge-exception-cases` 仅在 `--reuse` 下、执行前一次性删除，不影响运行期性能。

### 5.2 兼容性设计（可选）

- **结果格式兼容**：`HarborAgentTask` 复用 `_dump_eval_results`，落盘字段与旧 `harbor_task.py` 一致。
- **配置格式兼容**：沿用 `models`（agent+模型服务）与 `datasets`（测评任务）划分；原 `agent_kwargs.api_base` 写法继续可用（适配器直通），新增统一字段为可选增强。
- **依赖互不影响**：`runtime.txt` 与默认安装不动；惰性化改造仅改导入时机，不改行为；`all/infer/eval/perf` 等既有 workflow 完全不动。
- **断点续跑**：沿用 harbor job 目录 `config.json` 检测 → `_resume_job`，行为与旧实现一致。
- **插件/注册表兼容**：`RUNNERS/TASKS/SUMMARIZERS` 按 registry 注册，新增组件不影响既有构建。

### 5.3 日志上报（可选）

- 统一走 `AISLogger`；关键节点（启动 job、env keys、monitor server 端口、summary csv 路径、purge 的 case 目录、Ctrl+C 清理心跳/超时终止）记录 INFO/WARNING。
- Monitor/Server 与落日读异常用 debug/exception 记录，不影响主流程。
- 子进程日志重定向到 `get_log_path('out')`；task 状态写入 `status_tmp`。

---

## 6 测试设计（必要）

> 测试目标：覆盖 3 节「功能点分解」的全部 12 个功能点，且要求测试用例能对验收形成闭环。为增强可执行性，6.3/6.4 采用「用例编号 + 前置条件 + 操作步骤 + 预期结果」格式；6.1/6.2 给出 UT 与接口级断言清单。执行环境：Python 3.12+、Docker、`uv`（hello-world 的 verifier 用 uvx）、已装 `requirements/agent.txt`。

### 6.1 单元测试（UT）

| 用例 | 被测对象 | 断言项 |
|---|---|---|
| UT-01 | `AgentParamAdapter.translate` | terminus-2→`kwargs["api_base"]`；claude-code/mini-swe-agent→`env[ANTHROPIC_BASE_URL / OPENAI_BASE_URL]` + api_key；兜底约定 `OPENAI_*`；`AGENT_DEFAULT_KWARGS`（mini-swe-agent 注入 `config.model.model_class=litellm`）生效；显式 `--ak`/`agent_kwargs` 覆盖翻译值与默认值 |
| UT-02 | `parse_env_strings / parse_kwarg_strings` | `["KEY=VALUE","K2=V2"]`→dict；非法项（无 `=`、空 key）按约定处理 |
| UT-03 | `HarborAgentTask._build_job_config` | Agent/Job/Dataset/Environment 各字段映射正确；单 task 目录→`config.tasks`、数据集目录→`config.datasets`；非法 agent 名（`AgentName.values()` 外且非 `:` 自定义路径）报清晰错误 |
| UT-04 | `HarborAgentTask._job_metrics` | 给定 `result.json` 的 `trial_results`，correct/wrong/exception/avg_score 计数与均值正确；无 reward 的异常 case 不计入 correct/wrong |
| UT-05 | `HarborMonitor.raw_case_result` | case 以 `trial_00000` / 序号 `0` / harbor 任务名（`config.json` 任务名）三种方式均能命中；不存在返回 None；`raw_job_result` 返回 `job_dir/result.json` 原文 |
| UT-06 | `HarborMonitor` 快照缓存 | 相同 mtime 不重读（命中缓存）；mtime 变化后重读 |
| UT-07 | `HarborSummarizer._build_row` | reward_distribution 中 `score>=1`/`0<=score<1` 计数、`n_errors`、`avg_score` 读取正确；结果文件缺失返回 None |
| UT-08 | `HarborRunner._purge_exception_cases` | 从 `stats.evals[*].exception_stats`(+`trial_results.exception_info`) 提取 case 名并删除 `job_dir/<case>`；无 `result.json`/无异常名则返回；目录不存在不报错 |

### 6.2 接口测试

| 用例 | 请求 / 动作 | 预期结果 |
|---|---|---|
| IF-01 | `GET /api/health` | `{"status":"ok"}` |
| IF-02 | `GET /api/tasks/{模型}/{数据集}/`（尾斜杠） | 返回 `job_dir/result.json` 原文（含 `stats.evals[*].exception_stats`） |
| IF-03 | `GET /api/tasks/{模型}/{数据集}/trial_00000` | 返回该 case 的 `result.json` 原文 |
| IF-04 | `GET /api/tasks/{模型}/{数据集}/0` 与 `/{harbor任务名}` | 同样命中该 case；两种别名等价 |
| IF-05 | `GET /api/tasks/{模型}/{数据集}/cases`、`/{模型}/{数据集}`(无尾斜杠)、`/api/jobs`、`/api/tasks` | 返回派生快照 / case 状态明细 / job 聚合（含 `case_status_counts`） |
| IF-06 | `GET /api/tasks/不存在模型/不存在数据集/` | 404 + 明确错误信息 |
| IF-07 | `GET /api/tasks/{模型}/{数据集}/不存在case` | 404 + `case '...' result not available` |
| IF-08 | `GET /<未知路径>` | 404 `not found` |
| IF-09 | CLI `ais_bench --help` | 出现 `agent_args` 组；`--mode` 可选值含 `agent`/`agent_viz`；出现 `--purge-exception-cases`、`--monitor-port`、`--host-network` 等 |
| IF-10 | CLI 参数解析 `--ae`/`--ak` | 落到 `args.agent_env`/`args.agent_kwarg`（dest 正确，非 `ae`/`ak`） |
| IF-11 | CLI 参数解析 `--model`(多次)/`--api-base`/`--agent-api-key`/`--agent-deps`/`-n`/`-k`/`-p`(即 `--agent-dataset-path`)/`-d` | 映射到对应 runner/task 配置（详见 4.2.2），且与 api_model 组的 `--path`/`--api-key` 不冲突 |

> 附：IF 类可结合环境变量注入或 mock 冷启动监控服务，对 `raw_job_result`/`raw_case_result` 用伪造的 harbor job 目录（含 1 个 completed + 1 个 errored + 1 个 running trial）做断言。

### 6.3 业务场景测试

| 用例 | 前置条件 | 操作步骤 | 预期结果 |
|---|---|---|---|
| BZ-01 单任务模式A | 本地 hello-world 单 task 目录 `/tmp/ds/task_a`；oracle agent | `ais_bench <cfg> --mode agent -a oracle --model none -p /tmp/ds/task_a --monitor-port 8788` | 进程内直跑、日志直出（无子进程 out 重定向痕迹）；`Running Harbor Job` tqdm 可见；启动日志出现 `Harbor monitor server started at ...:8788`；结束打印 summarizer 单表；`find outputs -name "*.json"` 结果显示 avg_score≈1.0，字段与旧版一致（`total_count/n_errors/avg_score/reward_distribution/...`） |
| BZ-02 失败 case 上报 | 同 BZ-01，nop agent | 运行期间 `curl -s .../cases` | case `status=completed`、`reward=0.0`、`verifier.ctrf.failed=1`；`results/{模型}/{数据集}.json` 的 `reward_distribution` 含 score=0 计数 |
| BZ-03 多任务模式B + 看板 | 双数据集配置（task_a/task_b 两个 dataset） | `ais_bench <cfg2d> --mode agent --monitor-port 8789` | 主进程启动看板打印 2 个任务进度条；Extend Parameters 每 2s 刷新 `{'correct':..,'wrong':..,'exception':..,'avg_score':..}`；两任务均成功；`/api/tasks` 返回 2 个任务，`/api/jobs` 的 `case_status_counts` 均 `{"completed":1}` |
| BZ-04 实时监控查询 | 运行 BZ-03 中 | 终端2 依次 `curl /api/health /api/tasks /api/tasks/{m}/{d}/ /api/tasks/{m}/{d}/{case} /api/jobs` | task `status` 经历 `start→running→finish`；任务总览返回 result.json 原文；case 由 `running`→`completed` |
| BZ-05 单任务断点续跑 | bug 环境 | 相同配置连续跑两次 | 第二次日志出现 `Resuming job from ...`，不重复已完成 trial、不重建环境，直接复用已有 result.json |
| BZ-06 异常用例自动重试 | 首次运行有 2 个 CancelledError 异常 case | `--reuse` + `--purge-exception-cases` 重跑 | 执行前删除 `details/<异常case名>/` 目录并打印 `Purged exception case dir: ...`；重跑后这 2 个 case 被重新调度并执行；`--reuse` 不带该开关时不删 |
| BZ-07 仅汇总 agent_viz | 已有上次结果 | `--mode agent_viz -a oracle -p /tmp/ds/task_a` | 只输出 summarizer 单表与 `summary/summary_<ts>.csv`，不启动任何 Harbor job |
| BZ-08 多模型/多agent | 配置多 `model_names` | `--model m1 --model m2` | runner 为每个 model×dataset 划分 task；各自独立 job 目录；summarizer 每个 `model_name` 一行 |
| BZ-09 CLI 覆盖统一入口 | 配置文件含默认参数 | CLI 传 `-a nop --api-base http://127.0.0.1:9999/v1 -n 2 -k 1 --timeout-multiplier 2.0` | 落盘 config 中 `agent_name="nop"`、`api_base=...`、`args.n_concurrent_trials=2`、`n_attempts=1`、`timeout_multiplier=2.0`；CLI 优先级高于配置文件 |
| BZ-10 参数跨 Agent 一致性 | 分别用 terminus-2 与 claude-code | 同一套 `--api-base/--agent-api-key` 不加 `--ae` | 两个 agent 都能真正调用 vLLM（terminus-2 走 kwargs、claude-code 走 env），说明统一参数转换生效 |

### 6.4 异常场景测试

| 用例 | 前置条件 | 操作步骤 | 预期结果 |
|---|---|---|---|
| EX-01 模型服务不可达 | vLLM 未启动/端口错误 | `--api-base http://127.0.0.1:9999/v1` 跑单任务 | job 可启动但 case 走 Agent 失败/超时；`result.json` 统计 `n_errored`/异常分布正确；summarizer 仍正常输出、avg_score 合理（无 reward 显示 `-`）；进程不崩溃 |
| EX-02 Agent 超时 | 配 `--timeout-multiplier`/各 timeout 覆盖项 | 故意制造慢 Agent | 单 case 超时不再无限等待；记入 exception；其余 case 正常完成；正确/错误/异常计数互斥正确 |
| EX-03 部分 case 失败 | 数据集含必然失败 case | 跑完全任务 | `correct+wrong+exception==total_count`；exception 的 case 不计入 correct/wrong；看板指标与落盘 `result.json` 一致 |
| EX-04 全部失败 | 所有 case 必失败 | 跑完 | summarizer 仍输出表格，`avg_score` 显示 `-` 或 0，不抛异常；csv 正常落盘 |
| EX-05 Ctrl+C 优雅回收 | BZ-03 运行中 | 按一次 Ctrl+C | 看板立即消失 → 打印 `Interrupted...waiting for cleanup` → 首条心跳 `0s` 立即出现 → 每 5s 心跳 → 子进程回收容器后打印 `Harbor cleanup finished, exiting.` → 进程以 130 退出，**无需二次 Ctrl+C**，且无 KeyboardInterrupt 调用栈 |
| EX-06 Ctrl+C 超时兜底 | 子进程不退出（模拟卡死） | 按 Ctrl+C 后等待 `cleanup_timeout` | 打印 `terminating them and exiting` → SIGTERM→10s→SIGKILL，进程必然退出 |
| EX-07 中断后子进程卡死线程 | 旧 bug：容器已回收但 `manager_t` 线程卡死 | Ctrl+C | 子进程经 `except BaseException` 置状态 `error`，`TaskStateManager` 线程退出，子进程正常退出（无 "卡 3 分钟" 现象） |
| EX-08 依赖缺失导入 | 仅装 `agent.txt` 的最小环境 | `python -c "from ais_bench.benchmark.cli.workers import WORK_FLOW; print(sorted(WORK_FLOW.keys()))"` | 打印 `['agent','agent_viz','all',...]`，无 `ModuleNotFoundError`（torch/transformers/datasets 未装）；再 `python -c "import torch"` 若报错则进一步证明隔离 |
| EX-09 结果文件损坏 | 伪造被截断的 result.json | 触发 Monitor/summarizer | 读取返回 None/跳过，不抛异常；HTTP 返回 404 或空快照；监控循环继续运行 |
| EX-10 并发写入 | 多任务并发写各自 job 目录 | 模式 B 同时跑 | 各 job 目录互不干扰；`_active_popens` 与 monitor 快照按 task 隔离正确 |