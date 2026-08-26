# 命令行支持覆盖 API 模型通用参数 —— 实现设计说明书

## 1. Story概述（必要）

当前 AI 基准测试工具（ais_bench）的 API 模型配置通过 `configs/models/{mindie_api,tgi_api,triton_api,vllm_api}` 下的默认配置文件（如 `vllm_api_general_stream.py`）以 `models=[dict(...)]` 形式定义，包括 `path/model/request_rate/retry/api_key/host_ip/host_port/url/max_out_len/batch_size/trust_remote_code/generation_kwargs` 等字段。

现状是：这些字段只能写死在配置文件里，若要在不修改配置文件的前提下临时调整模型服务地址、端口、模型名等，没有任何命令行入口。本 Story 新增一个**专用命令行参数组 `api_model_args`**，允许通过 CLI 显式传入这些通用参数，并在配置加载阶段**覆盖执行的所有模型配置中对应字段**。命令行显式提供的值优先，配置文件中未出现该字段的保持不变（不新增键），以保障对不支持某些键的模型类的向后兼容。

其中存在一个关键差异：**同一语义的"模型名"字段在不同模型类型中的写法不同**。`vllm_custom_api` 系列使用 `model`，`triton_custom_api` 使用 `model_name`，而 `mindie_stream_api`/`tgi_custom_api` 两者都不接收（模型名通过请求体/`generation_kwargs` 传递）。因此覆盖模型名时需结合模型 dict 的 `type`（模型类）的构造签名来判断写入哪个 key。

## 2. Story上下文（必要）

涉及内部模块：CLI 参数解析、配置加载/合并、模型构建校验、模型请求对象。

```mermaid
graph LR
    User["用户在命令行传入 API 模型通用参数"]
    User --> AP

    subgraph cli_layer["CLI层"]
        AP["argument_parser.py<br/>ArgumentParser"] -->|"新增 api_model_args 命令组"| ARGS["args 命名空间"]
    end

    subgraph config_layer["配置加载层"]
        CM["config_manager.py<br/>ConfigManager"]
        ARGS --> CM
        CM -->|"加载 models config"| LOAD["configs/models/*.py<br/>mindie/tgi/triton/vllm"]
        LOAD --> MD["model dict 列表"]
        CM -->|"新增 覆盖逻辑"| OVERRIDE["apply_cli_api_model_overrides"]
        MD --> OVERRIDE
        ARGS --> OVERRIDE
        OVERRIDE --> CFG["cfg 覆盖后的 models"]
    end

    subgraph build_layer["构建/运行层"]
        CFG --> BUILD["utils/config/build.py<br/>build_model_from_cfg"]
        BUILD --> VALIDATE["validate_model_cfg 校验"]
        BUILD --> API["models/api_models<br/>VLLMCustomAPI/TritonCustomAPI"]
    end
```

## 3. 功能点分解（必要）

|序号|功能点名称|功能点描述|
|--|--|--|
|1|新增专用命令组|在 `ArgumentParser.__init__` 中新增 `api_model_args` 参数组，与 base/perf/accuracy/custom_dataset 并列，仅用于承载 API 模型通用覆盖参数|
|2|CLI 参数定义|定义 12 个参数：`--path`、`--model-name`、`--request-rate`、`--retry`、`--api-key`、`--host-ip`、`--host-port`、`--url`、`--max-out-len`、`--batch-size`、`--trust-remote-code`、`--generation-kwargs`；全部默认 `None`，未显式指定则不覆盖|
|3|模型名按 type 解析|依据模型 dict `type.__init__` 签名判断写入 `model` 还是 `model_name`；两者均不接收（如 MindieStreamApi/TGICustomAPI）时打印 warning 且不配置|
|4|覆盖语义-仅覆盖已存在字段|对除模型名外的通用字段，仅当该 key 已存在于模型 dict 且 CLI 显式提供时才覆盖；缺失字段静默跳过，不新增键，避免向构造器不支持的模型类注入多余参数|
|5|`--models/--datasets` 入口生效|覆盖逻辑在 `_load_models_config` 返回前执行，对所有加载到的模型 dict 生效|
|6|`--config` 入口生效|覆盖逻辑在 `_get_config_from_arg` 的 `--config` 分支对 `config['models']` 执行，保证两种配置入口行为一致|
|7|覆盖值自动校验|覆盖后的值沿用既有 `build_model_from_cfg` 内 `_validate_model_cfg` 校验，`generation_kwargs` 通过 `type=json.loads` 在参数解析期完成 JSON 解析|

## 4. 实现设计（必要）

### 4.1 功能实现思路

不改动模型类与构建逻辑，仅在"CLI 参数解析"和"配置加载"两个环节做增强：

1. **参数解析**：新增命令组，参数 `dest` 与模型配置 key 一致（`--request-rate`→`request_rate` 等），`--model-name` 的 dest 为 `model_name`。所有参数默认 `None`。
2. **配置覆盖**：在配置加载完成后、模型被构建前，遍历所有模型 dict，把命令行显式给定的值写入对应 key。模型名字段单独处理——按 `inspect.signature(type.__init__)` 判断该模型类接收 `model` 还是 `model_name`。
3. **不新增键**：为兼容不支持某字段的模型类（如 MindieStreamApi 不接收 `model/model_name`、部分类型无 `api_key`），仅覆盖已存在的 key。
4. **校验复用**：覆盖发生在 `build_model_from_cfg` 之前，覆盖后的值仍会经过 `_validate_model_cfg` 统一校验，故无需重复实现字段校验（`generation_kwargs` 除外，其在 argparse 解析阶段通过 `json.loads` 完成）。

无需代码重构，只新增一个命令组方法、两个覆盖相关的辅助方法与两处调用；对现有功能无破坏性影响。

### 4.2 功能实现设计

#### 4.2.1 流程图

```mermaid
flowchart TD
    A["命令行参数"] --> B["ArgumentParser.parse_args 解析 api_model_args 组"]
    B --> C["args 进入 ConfigManager"]
    C --> D{"入口类型"}
    D -->|"--config"| E["Config.fromfile 加载, merge cli_args"]
    D -->|"--models/--datasets"| F["_load_models_config 加载 model dict 列表"]

    E --> G["对 config models 应用覆盖"]
    F --> H["对已加载 models 应用覆盖"]

    subgraph override_flow["覆盖过程 apply_cli_api_model_overrides"]
        G --> I["遍历每个 model dict"]
        H --> I
        I --> J{"--model-name 显式?"}
        J -->|"是"| K["_resolve_model_field_name 按 type 签名"]
        K --> L{"接收 model/model_name?"}
        L -->|"model"| L1["model_cfg model 字段赋值"]
        L -->|"model_name"| L2["model_cfg model_name 字段赋值"]
        L -->|"都不接收"| L3["logger.warning 并跳过"]
        J -->|"否"| M["遍历其余通用字段"]
        L1 --> M
        L2 --> M
        L3 --> M
        M --> N{"CLI 显式 且 key 已存在?"}
        N -->|"是"| O["model_cfg field 字段赋值"]
        N -->|"否"| P["跳过"]
    end

    O --> Q["cfg 覆盖完成"]
    P --> Q
    Q --> R["build_model_from_cfg 构建并校验"]
```

#### 4.2.2 流程说明

- **步骤 A→B**：用户在命令行传入 `api_model_args` 组参数（如 `--model-name Qwen --host-port 8000`）。`argparse` 解析，未指定的参数值为 `None`。`--trust-remote-code` 用 `BooleanOptionalAction`（`--trust-remote-code`/`--no-trust-remote-code`），`--generation-kwargs` 用 `type=json.loads` 解析 JSON（解析失败由 argparse 直接报错）。
- **步骤 C→D**：`ConfigManager` 依据入口（`--config` 或 `--models/--datasets`）走不同加载路径。
- **步骤 E/F→G/H**：两条路径在得到模型列表后均调用 `_apply_cli_api_model_overrides`。
- **步骤 J→K**：仅当 `--model-name` 显式提供时，调用 `_resolve_model_field_name` 读取 `type.__init__` 的签名参数名，返回 `model`/`model_name`/`None`。
- **步骤 M→O**：其余字段仅当「CLI 显式提供 且 该 key 已存在于 model dict」时覆盖。
- **步骤 Q→R**：覆盖后的模型 dict 作为 `cfg['models']` 继续原流程，由 `build_model_from_cfg` 构建时统一校验。

#### 4.2.3 类图

```mermaid
classDiagram
    class ArgumentParser {
        +parser
        +parse_args()
        -_base_parser()
        -_perf_parser()
        -_accuracy_parser()
        -_custom_dataset_parser()
        -_api_model_parser()
    }
    class ConfigManager {
        +args
        +logger
        +load_config()
        -_get_config_from_arg()
        -_load_models_config()
        -_resolve_model_field_name()
        -_apply_cli_api_model_overrides()
    }
    ArgumentParser ..> ConfigManager : 传递 args
    ConfigManager ..> ModelConfig : 覆盖
    ConfigManager ..> ModelBuilder : 构建
```

#### 4.2.4 类图说明

- `ArgumentParser`：新增 `_api_model_parser()`，注册 `api_model_args` 命令组及 12 个覆盖参数。
- `ConfigManager`：新增 `_resolve_model_field_name(model_cfg)`（按 type 签名解析模型名 key）与 `_apply_cli_api_model_overrides(models)`（批量覆盖）；在 `_load_models_config` 与 `_get_config_from_arg`（`--config` 分支）两处调用。

#### 4.2.5 时序图

```mermaid
sequenceDiagram
    participant User as 用户
    participant AP as ArgumentParser
    participant CM as ConfigManager
    participant LOAD as 配置加载
    participant BUILD as build_model_from_cfg

    User->>AP: 传入 --model-name/--host-port 等
    AP->>AP: 解析 api_model_args 组 (default=None)
    AP-->>CM: args

    CM->>LOAD: 加载 models 配置 (--models 或 --config)
    LOAD-->>CM: model dict 列表
    CM->>CM: _apply_cli_api_model_overrides(models)
    CM->>CM: _resolve_model_field_name(type) 返回 model/model_name
    Note over CM: 覆盖 model/model_name、其余已存在字段
    CM->>BUILD: cfg 中的 models
    BUILD->>BUILD: _validate_model_cfg 校验覆盖后的值
```

#### 4.2.6 时序图说明

- 覆盖仅发生在加载后、构建前；构建阶段的 `_validate_model_cfg` 对覆盖后的值进行最终校验。
- 异常处理：`--generation-kwargs` JSON 解析失败由 `argparse` 报参数错误；模型类型无法解析签名时 `_resolve_model_field_name` 返回 `None`，仅告警不对模型做改动。

### 4.3 数据库及文件持久化设计（可选）

不涉及数据库；不引入新的文件持久化。覆盖仅作用于内存中的 `cfg['models']` 配置对象，不改写磁盘上的默认配置文件。

### 4.4 接口描述（必要）

新增 CLI 接口（`api_model_args` 命令组），不涉及服务器 SDD/第三方 SDK 变更。

| 参数 | type | 默认 | 覆盖目标 key | 说明 |
|--|--|--|--|--|
| `--path` | str | None | `path` | 仅当模型 dict 含 `path` 时覆盖 |
| `--model-name` | str | None | `model` 或 `model_name` | 按模型 `type.__init__` 签名决定写入哪个 key；都不接收则 warning 跳过 |
| `--request-rate` | float | None | `request_rate` | |
| `--retry` | int | None | `retry` | |
| `--api-key` | str | None | `api_key` | |
| `--host-ip` | str | None | `host_ip` | |
| `--host-port` | int | None | `host_port` | |
| `--url` | str | None | `url` | |
| `--max-out-len` | int | None | `max_out_len` | |
| `--batch-size` | int | None | `batch_size` | |
| `--trust-remote-code` | bool | None | `trust_remote_code` | `BooleanOptionalAction` |
| `--generation-kwargs` | JSON dict | None | `generation_kwargs` | `type=json.loads`，未提供则整体保留配置值 |

内部新增方法：
- `ConfigManager._resolve_model_field_name(model_cfg) -> str|None`
- `ConfigManager._apply_cli_api_model_overrides(models) -> None`

### 4.5 GUI界面（可选）

不涉及 UI。

### 4.6 代码设计（必要）

```text
benchmark/ais_bench/benchmark/cli/
├── argument_parser.py         # +_api_model_parser()：新增 api_model_args 命令组
└── config_manager.py          # +_resolve_model_field_name()、_apply_cli_api_model_overrides()
                               #  +调用点：_load_models_config、_get_config_from_arg(--config)
benchmark/ais_bench/benchmark/utils/config/build.py  # 不改动，复用校验
benchmark/ais_bench/benchmark/models/api_models/     # 不改动，字段名保持一致
configs/models/{mindie_api,tgi_api,triton_api,vllm_api}/*.py  # 不改动
```

## 5 DFX设计（可选）

### 5.1 性能设计（可选）

覆盖逻辑为纯内存 O(N×F) 遍历（N 为模型数，F 为字段数，均为常量级小值），对配置加载无性能影响。

### 5.2 兼容性设计 （可选）

- 已存在的旧命令行参数不受影响，新增参数名与既有 `--models`、`--max-num-workers` 等无冲突（`--model-name` 特意避开 `--models`）。
- 未新增模型配置 key，不破坏既有模型类构造；对不支持某字段的类型静默跳过，保证向后兼容。
- 两条配置入口（`--config` 与 `--models/--datasets`）行为一致。

### 5.3 日志上报（可选）

使用 `ConfigManager` 既有 `AISLogger`，对"模型名被忽略"以 `warning` 级别记录；其余覆盖场景不额外记录日志。

## 6 测试设计（必要）

### 6.1 单元测试（UT）

- `_resolve_model_field_name`：VLLMCustomAPI→`model`；TritonCustomAPI→`model_name`；MindieStreamApi/TGICustomAPI→`None`。
- `_apply_cli_api_model_overrides`：
  - vllm 配置 + `--model-name` → 写入 `model`；
  - triton 配置 + `--model-name` → 写入 `model_name`；
  - mindie 配置 + `--model-name` → 不新增 `model/model_name`，产生 warning；
  - 未显式提供某参数（`args.* == None`）→ 不覆盖；
  - 字段不存在于配置（如 mindie 无 `api_key`）→ 不新增键；
  - 字段存在且显式提供 → 覆盖生效（`host_port`、`max_out_len`、`generation_kwargs` 等）。

### 6.2 接口测试

- `--generation-kwargs`：合法 JSON 对象成功解析；非法 JSON（如 `{bad`）由 argparse 报错。
- 类型范围约束由 `_validate_model_cfg` 兜底：`request_rate∈[0,64000]`、`retry∈[0,1000]`、`host_port∈(0,65536)`、`batch_size∈(0,100000]` 越界应在构建时报错。
- 未指定任一参数时，`args` 对应字段为 `None`，且配置文件行为与原逻辑完全一致（回归）。

### 6.3 业务场景测试

**关键验收方式**：运行结束后，检查落盘的 config 文件（`ConfigManager._dump_and_reload_config` 输出的配置文件）中的模型字段是否与命令行参数一致——命令行显式给定的字段须等于 CLI 值；未指定的字段保持配置文件原值、不新增 key。下面的各场景均按此原则验收。

覆盖 `base_tutorials/all_params/models.md` 服务化后端表格中提及的全部 12 个模型配置名称，按后端分组：

**vLLM（`--model-name` 写入 `model` 字段）—— `.../configs/models/vllm_api/*.py`**
- 场景A1：`--models vllm_api_general --model-name Qwen --host-port 8000` → `model=Qwen`、`host_port=8000`。
- 场景A2：`--models vllm_api_general_stream --model-name Qwen` → `model=Qwen`。
- 场景A3：`--models vllm_api_general_chat --model-name Qwen` → `model=Qwen`。
- 场景A4：`--models vllm_api_stream_chat --model-name Qwen` → `model=Qwen`。
- 场景A5：`--models vllm_api_stream_chat_multiturn --model-name Qwen` → `model=Qwen`。
- 场景A6：`--models vllm_api_function_call_chat --model-name Qwen` → `model=Qwen`。
- 场景A7：`--models vllm_api_old --model-name Qwen` → `model=Qwen`。

**Triton（`--model-name` 写入 `model_name` 字段）—— `.../configs/models/triton_api/*.py`**
- 场景B1：`--models triton_api_general --model-name Qwen` → `model_name=Qwen`。
- 场景B2：`--models triton_stream_api_general --model-name Qwen` → `model_name=Qwen`。

**MindIE（不接收 model/model_name，`--model-name` 应 warning 且不配置）—— `.../configs/models/mindie_api/*.py`**
- 场景C1：`--models mindie_stream_api_general --model-name Qwen` → 打印 warning，不新增 `model`/`model_name`，模型配置不改变。

**TGI（不接收 model/model_name，`--model-name` 应 warning 且不配置）—— `.../configs/models/tgi_api/*.py`**
- 场景D1：`--models tgi_api_general --model-name Qwen` → 打印 warning，不新增 `model`/`model_name`。
- 场景D2：`--models tgi_stream_api_general --model-name Qwen` → 打印 warning，不新增 `model`/`model_name`。

**其它覆盖与入口**
- 场景E1：上述任意配置 + 其它通用参数（`--request-rate`、`--retry`、`--api-key`、`--host-ip`、`--url`、`--max-out-len`、`--batch-size`、`--trust-remote-code`、`--generation-kwargs`）→ 对应已存在字段被覆盖。
- 场景E2：`--config <含 models 的配置> --url http://x.x.x.x:8000` → `--config` 入口下 `url` 被覆盖。
- 场景E3：不指定任何 `api_model_args` 参数，行为与改造前一致（回归）。

### 6.4 异常场景测试

- `--model-name` 作用于不接收模型名的类型（MindieStreamApi/TGICustomAPI）→ warning 且不透传多余 key，构建不报 `unexpected keyword`。
- 命令行传入字段在配置中不存在 → 静默不新增，构建不受影响。