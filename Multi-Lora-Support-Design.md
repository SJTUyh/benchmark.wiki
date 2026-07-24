# Multi-LoRA 支持 - 实现设计说明书

> 适用版本：ais_bench benchmark（`d:\for_developing\syh_benchmark\benchmark\ais_bench`）
> 参考实现：benchmark-mindie-old 插件（`d:\for_developing\syh_benchmark\benchmark-mindie-old\mindie_ais_bench_backend`）

---

## 1. Story概述

### 1.1 背景
当前 benchmark 服务化推理（vLLM / TGI / MindIE 原生）每个模型实例只能绑定一个 base 模型权重，难以在一轮压测中覆盖多 LoRA 适配器的场景。benchmark-mindie-old 插件已经实现了 Multi-LoRA 能力：通过 `lora_data_map_file` 参数传入一个 `data_id → LoRA adapter name` 的 JSON 映射，每个 case 请求时根据 data_id 自动选择对应的 LoRA。新版本 benchmark 尚未具备此能力。

### 1.2 目标
在不新增 LoRA 子类的前提下，把 Multi-LoRA 兼容性嵌入到 4 个已有的服务化 model 类（`VLLMCustomAPIChat`、`VLLMCustomAPI`、`TGICustomAPI`、`MindieStreamApi`），仅通过 `lora_data_map_file` 一个参数即可启用。命中映射 → 使用对应 LoRA；未命中 → 回退到 base 模型（行为不变）。

### 1.3 非目标
- 不引入 `adapter_id` 直接配置的旧式路由方案（按用户要求）。
- 不改动 aiohttp 客户端（vLLM 直接覆写 `model` 字段，避免客户端转发）。
- 不支持 PPLInferencer / 多轮对话 / 自定义 inferencer 路径下的 data_id 透传（这些不在主流程上）。
- 不改 `BaseAPIModel` 抽象层（避免影响多进程 / 序列化路径）。

---

## 2. Story上下文

### 2.1 模块关系

```mermaid
flowchart LR
    subgraph CLI["CLI 入口"]
        CLIConfig[Config: model type + generation_kwargs.lora_data_map_file]
    end

    subgraph Pipeline["CLI Pipeline"]
        PipelineDriver[PipelineDriver]
    end

    subgraph Infer["推理服务"]
        InferService[InferService]
        ICLInferencer[icl_base_api_inferencer]
        GenInferencer[GenInferencer]
    end

    subgraph Model["服务化 Model（已被修改）"]
        VLLMChat[VLLMCustomAPIChat]
        VLLMComp[VLLMCustomAPI]
        TGI[TGICustomAPI]
        MindIE[MindieStreamApi]
    end

    subgraph LoadMap["LoRA 映射"]
        LoadHelper[_load_lora_data_map]
        ResolveHelper[_resolve_lora_model_name]
        JSONFile[lora_data_map.json<br/>data_id -> lora adapter name]
    end

    subgraph APIServer["推理服务后端"]
        vLLMSrv[vLLM Server]
        TGISrv[TGI Server]
        MindIESrv[MindIE Server]
    end

    CLIConfig --> PipelineDriver
    PipelineDriver --> InferService
    InferService --> ICLInferencer
    ICLInferencer --> GenInferencer
    GenInferencer -- "output.data_id = index" --> Model
    CLIConfig --> LoadHelper
    JSONFile --> LoadHelper
    LoadHelper --> VLLMChat
    LoadHelper --> VLLMComp
    LoadHelper --> TGI
    LoadHelper --> MindIE
    Model --> ResolveHelper
    ResolveHelper -- "model field" --> VLLMChat
    ResolveHelper -- "model field" --> VLLMComp
    ResolveHelper -- "parameters.adapter_id" --> TGI
    ResolveHelper -- "parameters.adapter_id" --> MindIE
    VLLMChat --> vLLMSrv
    VLLMComp --> vLLMSrv
    TGI --> TGISrv
    MindIE --> MindIESrv
```

### 2.2 内部模块交互一览

| 内部模块 | 角色 | 是否修改 |
| --- | --- | --- |
| `ais_bench.benchmark.openicl.icl_inferencer.icl_gen_inferencer.GenInferencer` | 推理时序调度：每个 case 调用 `model.generate` | 是（+1 行 `output.data_id = index`）|
| `ais_bench.benchmark.models.api_models.vllm_custom_api_chat.VLLMCustomAPIChat` | vLLM Chat API（`/v1/chat/completions`）| 是（增加 LoRA 加载与注入）|
| `ais_bench.benchmark.models.api_models.vllm_custom_api.VLLMCustomAPI` | vLLM Completions API（`/v1/completions`）| 是 |
| `ais_bench.benchmark.models.api_models.tgi_api.TGICustomAPI` | TGI（`/generate`、`/generate_stream`）| 是 |
| `ais_bench.benchmark.models.api_models.mindie_stream_api.MindieStreamApi` | MindIE 原生（`/infer`）| 是 |

### 2.3 外部/三方接口一览

| 外部服务 | 接口 | LoRA 字段 | 是否受影响 |
| --- | --- | --- | --- |
| vLLM Server | `POST {base_url}/v1/chat/completions` | 请求体 `model` 字段（直接传 LoRA 适配器名） | 请求体字段语义扩展 |
| vLLM Server | `POST {base_url}/v1/completions` | 请求体 `model` 字段 | 同上 |
| TGI Server | `POST {base_url}/generate` 或 `/generate_stream` | 请求体 `parameters.adapter_id` | 已有 TGI 原生协议 |
| MindIE Server | `POST {base_url}/infer` | 请求体 `parameters.adapter_id` | 已有 MindIE 原生协议 |

---

## 3. 功能点分解

| 序号 | 功能点名称 | 功能点描述 |
| --- | --- | --- |
| F1 | LoRA 映射 JSON 加载 | 4 个 model 类在 `__init__` 阶段从 `generation_kwargs["lora_data_map_file"]` 读取 JSON 字典，作为 `self.lora_data_map` 属性；缺省/异常 → `None` |
| F2 | data_id 透传到 model | `GenInferencer.do_request` 在 pop `index` 之后把值写到 `output.data_id`；model 通过 `_resolve_lora_model_name(output)` 读取 |
| F3 | vLLM Chat/Completions：覆写 `model` 字段 | `_resolve_lora_model_name` 命中时，在 `get_request_body` 把 `generation_kwargs["model"]` 替换为 LoRA 适配器名；未命中 → 保留 `self.model`（base） |
| F4 | TGI：写入 `parameters.adapter_id` | 命中时 `generation_kwargs["adapter_id"] = lora_model_name`；未命中 → 不写入 |
| F5 | MindIE Stream：写入 `parameters.adapter_id` | 同 F4（MindIE `/infer` 用 `parameters.adapter_id` 路由 LoRA）|
| F6 | 无新增子类/导出 | 完全在已有 4 个 base model 中就地扩展；`models/__init__.py` 维持原有 export 表；不引入 `@MODELS.register_module()` 新条目 |
| F7 | 静默回退（不抛异常） | JSON 路径错误 / 解析失败 / data_id 不在映射中 → 静默回到 base 模型，请求体字段维持不变 |

---

## 4. 实现设计

### 4.1 功能实现思路

**核心思路**：把 Multi-LoRA 视为 `VLLMCustomAPI*` / `TGICustomAPI` / `MindieStreamApi` 4 个 base model 类的"可选增强"而非新增类。`__init__` 一次性加载映射表并挂在实例属性；`get_request_body` 在构造请求体阶段按 `output.data_id` 查表并按协议注入。下游用户 **复用原有 `type=`，仅在 `generation_kwargs` 里追加 `lora_data_map_file`**。

**关键设计点**：
- **不引入新类**：`type=` 不变；不污染 `@MODELS` registry。
- **data_id 用 `getattr(output, "data_id", None)` 防御性读取**：确保未挂载此属性的旧版 `RequestOutput` 也能运行。
- **协议差异处理**：
  - vLLM（OpenAI 兼容）：`_get_service_model_path()` 拿到的 base 模型名填在 `model` 字段；命中 LoRA 时直接覆写 `model` 字段值 — vLLM 服务端会自动按匹配到的 LoRA 适配器处理。
  - TGI / MindIE：保留 `model`（虽然 TGI 不强依赖），通过 `parameters.adapter_id` 区分 LoRA。
- **`_load_lora_data_map` 设计为 `@staticmethod`**：纯文件 IO，无状态依赖，便于后续做批量测试 / mock。

**整体业务流程（高层）**：

```
模型构建 (CLI 解析 config 阶段)
   └── model.__init__(generation_kwargs)
        └── model._load_lora_data_map(generation_kwargs)
             └── 把 JSON 写到 model.lora_data_map（若提供并合法）

每个 case 推理 (GenInferencer.do_request)
   └── index = data.pop("index")        # dataset 行号 = data_id
   └── output.data_id = index           # ★ 新增 1 行，透传 data_id
   └── model.generate(...)
        └── model.get_request_body(...)
             └── lora_model_name = self._resolve_lora_model_name(output)
                  └── 返回 self.lora_data_map[f"{output.data_id}"] 或 None
             └── 命中时按协议覆写请求体字段
```

**对现有功能的影响**：
- 完全没有 `lora_data_map_file` 的 config：`lora_data_map` 为 `None` → `_resolve_lora_model_name` 立即 `None` → 走原逻辑，**零行为变化**。
- 仅有部分 case 命中：未命中 case 行为与 base 一致。
- 4.4 / 4.6 节会列出具体改动面。

---

### 4.2 功能实现设计

#### 4.2.1 流程图

```mermaid
flowchart TD
    Start["用户 CLI: 配置 type 与 generation_kwargs.lora_data_map_file"]
    Load["Model.__init__: 读取并保存 LoRA 映射表"]
    ReadJson{"lora_data_map_file 是否存在?"}
    ReadJson -- 是 --> Parse["解析 JSON 为 dict"]
    ReadJson -- 否 --> SetNone1["self.lora_data_map = None"]
    Parse --> Save["写入 self.lora_data_map"]
    Save --> EnterLoop["GenInferencer 遍历 dataset"]
    SetNone1 --> EnterLoop

    EnterLoop --> PerCase["do_request 处理每个 case"]
    PerCase --> PopIdx["pop index 到局部变量"]
    PopIdx --> SetDataId["output.data_id = index"]
    SetDataId --> CallGenerate["await model.generate, 传 input + output + kwargs"]

    CallGenerate --> CallRequestBody["await get_request_body, 传 input + max_out_len + output + kwargs"]
    CallRequestBody --> Resolve["_resolve_lora_model_name, 读取 output"]

    Resolve --> CheckMap{"self.lora_data_map 非空?"}
    CheckMap -- 否 --> BaseModel["使用 self.model 走 base 模型"]
    CheckMap -- 是 --> GetDataId{"output.data_id 是否存在?"}
    GetDataId -- 否 --> BaseModel
    GetDataId -- 是 --> Lookup["lora_data_map.get key 为字符串化的 data_id"]
    Lookup --> Hit{"命中?"}

    Hit -- 否 --> BaseModel
    Hit -- 是 --> WhichProtocol{"协议类型"}

    WhichProtocol -- vLLM Chat / Completions --> OverrideModel["request_body.model = lora_model_name"]
    WhichProtocol -- TGI / MindIE --> WriteAdp["parameters.adapter_id = lora_model_name"]

    OverrideModel --> Send["HTTP 发往后端 Server"]
    WriteAdp --> Send
    BaseModel --> Send

    Send --> Done(["case 完成"])
```

#### 4.2.2 流程说明

| 步骤 | 功能 | 输入 | 输出 | 异常处理 |
| --- | --- | --- | --- | --- |
| `Model.__init__` | 构造 model 实例 | `generation_kwargs`（包含 `lora_data_map_file` 可选） | `self.lora_data_map`（dict 或 None）| 文件不存在 / JSON 解析失败 → 静默置 None，记 warning 日志 |
| `GenInferencer.do_request` | 每个 case 调起 model | dataset 单行（dict，含 `index`） | 把 `output.data_id` 赋值；调用 `model.generate` | 无新增异常路径 |
| `model.generate` | 抽象调度入口 | input/output/session/**args | `await get_request_body(...)` 的 request_body | 沿用原有重试/超时 |
| `_resolve_lora_model_name` | 查 LoRA 适配器名 | `output` | adapter name (str) 或 None | 缺 attribute / 不在 map → 返回 None |
| vLLM 注入 | `model` 字段覆写 | lora_model_name | `request_body["model"]` = adapter name | 未命中 → 不覆写 |
| TGI / MindIE 注入 | `parameters.adapter_id` | lora_model_name | `generation_kwargs["adapter_id"]` = adapter name | 未命中 → 不写入 |

#### 4.2.3 类图

```mermaid
classDiagram
    class BaseAPIModel {
        <<abstract>>
        +generation_kwargs: Dict
        +model: str
        +lora_data_map: Optional[Dict]
        +get_request_body(...)* abstract
    }

    class VLLMCustomAPIChat {
        +__init__(generation_kwargs, ...)
        +_load_lora_data_map(generation_kwargs)$ static
        +_resolve_lora_model_name(output)
        +get_request_body(...)
    }

    class VLLMCustomAPI {
        +__init__(generation_kwargs, ...)
        +_load_lora_data_map(generation_kwargs)$ static
        +_resolve_lora_model_name(output)
        +get_request_body(...)
    }

    class TGICustomAPI {
        +__init__(generation_kwargs, ...)
        +_load_lora_data_map(generation_kwargs)$ static
        +_resolve_lora_model_name(output)
        +get_request_body(...)
    }

    class MindieStreamApi {
        +__init__(generation_kwargs, ...)
        +_load_lora_data_map(generation_kwargs)$ static
        +_resolve_lora_model_name(output)
        +get_request_body(...)
    }

    BaseAPIModel <|-- VLLMCustomAPIChat
    BaseAPIModel <|-- VLLMCustomAPI
    BaseAPIModel <|-- TGICustomAPI
    BaseAPIModel <|-- MindieStreamApi

    class GenInferencer {
        +do_request(data, token_bucket, session)
        -output.data_id = index  // ★ 新增
    }

    class RequestOutput {
        +data_id: Any
        +uuid: str
        +content: str
        +...
    }

    GenInferencer ..> RequestOutput : writes
    VLLMCustomAPIChat ..> RequestOutput : reads data_id
    VLLMCustomAPI ..> RequestOutput : reads data_id
    TGICustomAPI ..> RequestOutput : reads data_id
    MindieStreamApi ..> RequestOutput : reads data_id
```

#### 4.2.4 类图说明

| 类 / 方法 | 属性 / 签名 | 说明 |
| --- | --- | --- |
| `BaseAPIModel.lora_data_map` | `Optional[Dict[str, str]]` | 由 `__init__` 中 `_load_lora_data_map` 调用注入。`None` 表示不启用 LoRA。 |
| `BaseAPIModel._load_lora_data_map(generation_kwargs)` | `@staticmethod` | 读 `generation_kwargs["lora_data_map_file"]`（字符串路径），`os.path.abspath` 后 `os.path.exists` 校验 → `json.load` → 返回 dict；任一环节失败 → 返回 None。 |
| `BaseAPIModel._resolve_lora_model_name(output)` | `-> Optional[str]` | 三段防御：`self.lora_data_map` 非空 → 读 `getattr(output, "data_id", None)` → `dict.get(f"{data_id}")`；任何一环为 None → 返回 None。 |
| `VLLMCustomAPIChat.get_request_body` | override | `super().get_request_body` 之后若命中 LoRA → `request_body["model"] = lora_model_name`。未命中 → `generation_kwargs["model"] = self.model`（即 base）。 |
| `VLLMCustomAPI.get_request_body` | override | 同上策略，`request_body["model"]` 字段语义不变。 |
| `TGICustomAPI.get_request_body` | override | 命中 LoRA → `generation_kwargs["adapter_id"] = lora_model_name`；未命中 → 不写。`request_body["parameters"]` 已包含此 dict。 |
| `MindieStreamApi.get_request_body` | override | 同 TGICustomAPI，写到 `parameters.adapter_id`。 |
| `GenInferencer.do_request` | 已修改 | `index = data.pop("index")` 之后新增 `output.data_id = index`，作为唯一对外下传 data_id 的契约。 |
| `RequestOutput.data_id` | 新增属性 | 在 `__init__` 阶段由 `GenInferencer` 写入；`getattr` 防御性读取保持对旧 `RequestOutput` 兼容。 |

#### 4.2.5 时序图

```mermaid
sequenceDiagram
    participant CLI as CLI 启动
    participant Cfg as Config 解析
    participant M as VLLMCustomAPI/TGI/Mindie 实例
    participant FI as GenInferencer
    participant RO as RequestOutput
    participant SRV as vLLM/TGI/MindIE Server

    CLI->>Cfg: 读 generation_kwargs.lora_data_map_file
    Cfg->>M: model.__init__(generation_kwargs)
    M->>M: self.lora_data_map = _load_lora_data_map(generation_kwargs)
    Note over M: JSON 解析失败 → None（warning 日志）

    CLI->>FI: 启动推理
    loop 每个 case (data)
        FI->>FI: data.pop("index")
        FI->>RO: RequestOutput(perf_mode); output.uuid = uid; output.data_id = index
        FI->>M: await model.generate(input, max_out_len, output, session=session, **data)
        M->>M: get_request_body(...)
        M->>RO: lora_model_name = _resolve_lora_model_name(output)
        alt vLLM
            M->>M: 命中 → request_body["model"] = lora_model_name
            M->>SRV: POST /v1/chat/completions 或 /v1/completions
        else TGI / MindIE
            M->>M: 命中 → generation_kwargs["adapter_id"] = lora_model_name
            M->>SRV: POST /generate[stream] 或 /infer
        end
        SRV-->>M: 推理响应
        M->>FI: await parse_stream_response / 解析返回
    end
```

#### 4.2.6 时序图说明

| 序号 | 步骤 | 说明 |
| --- | --- | --- |
| 1 | `model.__init__` 加载映射 | 一次性，`generation_kwargs["lora_data_map_file"]` → `self.lora_data_map` |
| 2 | `do_request` pop `index` | dataset 行号即 `data_id`，无副作用 |
| 3 | `output.data_id = index` | data_id 下传给 model 的唯一契约点；写入 `RequestOutput.__dict__`（该类用 `self.__dict__` 序列化，无 `__slots__`）|
| 4 | `model.generate` | 沿用 BaseAPIModel 抽象层 |
| 5 | `get_request_body` 调 `_resolve_lora_model_name` | 三段防御读取（map 为空 / output 无 data_id / data_id 不存在映射） |
| 6a | vLLM：`request_body["model"]` 覆写 | LoRA 命中时把 base 模型名换成 LoRA 适配器名 |
| 6b | TGI / MindIE：`generation_kwargs["adapter_id"]` 写入 | LoRA 命中时给 `parameters` dict 加 `adapter_id` |
| 7 | HTTP 请求体发出 | LoRA 字段均在请求体中携带；服务端按协议路由到对应 LoRA |

---

### 4.3 数据库及文件持久化设计

**不适用**（无数据库改动）。

外部文件：

| 文件 | 路径 | 格式 | 由谁创建 | 由谁读取 |
| --- | --- | --- | --- | --- |
| `lora_data_map_file` | 由用户在 config 中指定（绝对或相对路径） | JSON：`{"<data_id>": "<LoRA adapter name>", ...}` | 用户手工维护 | `Model._load_lora_data_map` 在 `__init__` 阶段一次性 `json.load` |

回退逻辑：文件不存在 / JSON 损坏 → `self.lora_data_map = None`，记 `logging.warning`，不中断流程，回退到 base 模型。

---

### 4.4 接口描述

#### 4.4.1 内部新增 / 修改接口（benchmark 自身代码）

##### A. `GenInferencer.do_request` 修改

```python
# 原
index = data.pop("index")
input = data.pop("prompt")
...
output = RequestOutput(self.perf_mode)
output.uuid = uid
# 新增 1 行
output.data_id = index
```

| 字段 | 说明 |
| --- | --- |
| 输入 | `data`（dict，包含 `index/prompt/data_abbr/max_out_len/gold` 等）|
| 输出 | 不变；额外给 `output` 增加 `data_id` 属性 |
| 异常 | 无新增异常分支 |

##### B. `BaseAPIModel`（4 个子类共享）— 新增 2 个方法 + `__init__` 内 1 行

```python
# __init__ 中：
self.lora_data_map = self._load_lora_data_map(generation_kwargs)

@staticmethod
def _load_lora_data_map(generation_kwargs):
    """从 generation_kwargs['lora_data_map_file'] 加载 data_id -> LoRA name 映射。
    缺省 / 文件不存在 / 解析失败 → 返回 None。"""
    if not generation_kwargs:
        return None
    p = generation_kwargs.get("lora_data_map_file")
    if not (isinstance(p, str) and p):
        return None
    fp = os.path.abspath(p)
    if not os.path.exists(fp):
        return None
    try:
        with open(fp, "r") as f:
            return json.load(f)
    except Exception:
        return None

def _resolve_lora_model_name(self, output):
    """按 output.data_id 在 self.lora_data_map 中查找 LoRA 适配器名。"""
    if not self.lora_data_map:
        return None
    data_id = getattr(output, "data_id", None)
    if data_id is None:
        return None
    return self.lora_data_map.get(f"{data_id}")
```

| 方法 | 输入 | 输出 | 异常 |
| --- | --- | --- | --- |
| `_load_lora_data_map(generation_kwargs)` | dict | `Optional[Dict[str, str]]` | 静默吞掉所有 IO / 解析异常，返回 None |
| `_resolve_lora_model_name(output)` | `RequestOutput` | `Optional[str]` | 任何缺失都返回 None |

##### C. `get_request_body` 修改（4 个 model 各一份）

| 类 | 修改点 |
| --- | --- |
| `VLLMCustomAPIChat.get_request_body` | 命中时 `request_body` 通过 `generation_kwargs.update({"model": lora_model_name})` 覆写 `model` 字段（被 `request_body = ... \| generation_kwargs` 合并进去）|
| `VLLMCustomAPI.get_request_body` | 同上 |
| `TGICustomAPI.get_request_body` | 命中时 `generation_kwargs["adapter_id"] = lora_model_name`，最终落到 `request_body["parameters"]["adapter_id"]` |
| `MindieStreamApi.get_request_body` | 同上 |

参数未变；返回的 `request_body` 在 LoRA 命中时多 / 改一个字段（vLLM: `model`，TGI/MindIE: `parameters.adapter_id`）。

---

#### 4.4.2 服务端 / 三方协议关键变更点

| 后端 | 协议 | LoRA 字段 | 来源文档参考 |
| --- | --- | --- | --- |
| vLLM | OpenAI 兼容（`/v1/chat/completions`、`/v1/completions`）| 请求体 `model` 字段直接传 LoRA 适配器名（vLLM `--enable-lora` 启动后即可路由）| vLLM 官方文档："Multi-LoRA" / `--enable-lora` 模式 |
| TGI | `/generate`、`/generate_stream` | 请求体 `parameters.adapter_id` 字段 | HuggingFace TGI 文档：LoRA 适配器路由 |
| MindIE | `/infer`（原生非 OpenAI）| 请求体 `parameters.adapter_id` 字段 | MindIE 推理协议；与 TGI 字段语义一致 |

> 不需要修改任何 client，因为：
> 1. vLLM 走的还是 OpenAI 兼容接口，字段名是 `model`，无新增字段；
> 2. TGI / MindIE 本来就在请求体中透传 `parameters`（即 `generation_kwargs`）全字段，新增 `adapter_id` 是 `parameters` 子字段，对老请求无影响。

---

### 4.5 GUI界面

不涉及（无 UI，纯 CLI）。

---

### 4.6 代码设计

包 / 目录结构（只列出**修改**过的文件）：

```
benchmark/ais_bench/
├── ais_bench/
│   └── benchmark/
│       ├── openicl/
│       │   └── icl_inferencer/
│       │       └── icl_gen_inferencer.py        # 修改（+1 行 output.data_id = index）
│       └── models/
│           ├── __init__.py                       # 未改（无新增 export）
│           └── api_models/
│               ├── vllm_custom_api_chat.py        # 修改（__init__ + 2 helpers + get_request_body）
│               ├── vllm_custom_api.py             # 修改（同上结构）
│               ├── tgi_api.py                     # 修改（同上结构，参数位置不同）
│               └── mindie_stream_api.py           # 修改（同上结构）
```

每个文件内的改动形态高度一致：

```text
class XxxModel(BaseAPIModel):
    def __init__(self, generation_kwargs=None, ...):       # 末尾追加
        super().__init__(...)
        ...
        self.lora_data_map = self._load_lora_data_map(generation_kwargs)   # ★ 新增

    @staticmethod
    def _load_lora_data_map(generation_kwargs): ...        # ★ 新增

    def _resolve_lora_model_name(self, output): ...        # ★ 新增

    async def get_request_body(self, input_data, max_out_len, output, **args):   # 修改
        request_body = await super().get_request_body(...)        # 或自己构造
        lora_model_name = self._resolve_lora_model_name(output)
        if lora_model_name:
            # 协议相关的注入点
            ...
        return request_body
```

---

## 5. DFX设计

### 5.1 性能设计
- `_load_lora_data_map` 仅在 `__init__` 阶段执行一次（每个 worker 进程一次），不增加 per-request 路径开销。
- `_resolve_lora_model_name` 是 O(1) dict 查找，无性能影响。
- `output.data_id = index` 是 `object.__setattr__`，无序列化开销（`RequestOutput` 用 `__dict__` 直接写入，后续若未被 dump 模块读取则不参与 pickle / json）。
- 全局：无新增 I/O、无新增锁、无新增网络请求。

### 5.2 兼容性设计
- **向后兼容**：未配 `lora_data_map_file` 的现有 config → `self.lora_data_map is None` → `_resolve_lora_model_name` 返回 `None` → `get_request_body` 不修改原字段 → 完全保持旧行为。
- **协议兼容**：
  - vLLM OpenAI 兼容接口字段集：`stream / messages / max_tokens / temperature / model / tools / stream_options` —— LoRA 命中仅替换 `model` 字段值，未引入新字段。
  - TGI / MindIE：`parameters` 已经用于 `temperature / max_new_tokens / ...` 等，新增 `adapter_id` 是子字段，老字段无变化。
- **Python 版本**：仅引入 `os`/`json` 标准库，无新增依赖。
- **多进程 / 跨 worker**：`lora_data_map` 在每个 worker 进程的 `__init__` 中独立加载（dict 在内存中），独立进程不会出现跨进程共享污染。

### 5.3 日志上报
- 加载失败（文件不存在 / 解析失败）走 `self.logger.warning(...)`，便于运维定位错误配置。
- 无新增 info / debug 日志开关。
- 未命中（`data_id` 不在映射）属于正常业务路径，**不打日志**（避免压测日志被淹没）。

---

## 6. 测试设计

### 6.1 单元测试（UT）

| 用例 ID | 用例名称 | 输入 / 步骤 | 预期结果 |
| --- | --- | --- | --- |
| UT-1 | `_load_lora_data_map` 正常路径 | `generation_kwargs={"lora_data_map_file": "valid.json"}`，文件内容 `{"0": "LoraA"}` | 返回 `{"0": "LoraA"}` |
| UT-2 | `_load_lora_data_map` 缺省路径 | `generation_kwargs={}` 或 `lora_data_map_file=None` | 返回 `None` |
| UT-3 | `_load_lora_data_map` 文件不存在 | `lora_data_map_file="/non/existent.json"` | 返回 `None`，记 `warning` |
| UT-4 | `_load_lora_data_map` 解析失败 | 内容非 JSON | 返回 `None`，记 `warning` |
| UT-5 | `_resolve_lora_model_name` 命中 | `self.lora_data_map={"0":"LoraA"}`，`output.data_id=0` | 返回 `"LoraA"` |
| UT-6 | `_resolve_lora_model_name` 未命中 | `data_id=99` | 返回 `None` |
| UT-7 | `_resolve_lora_model_name` `data_id` 缺失 | `output` 没有 `data_id` 属性 | 返回 `None` |
| UT-8 | `VLLMCustomAPIChat.get_request_body` LoRA 命中 | data_id=0 + map 命中 | `request_body["model"] == "LoraA"` |
| UT-9 | `VLLMCustomAPIChat.get_request_body` 未配 map | 不传 `lora_data_map_file` | `request_body["model"] == self.model`（base） |
| UT-10 | `VLLMCustomAPI.get_request_body` LoRA 命中 | data_id=1 | `request_body["model"] == "LoraB"` |
| UT-11 | `TGICustomAPI.get_request_body` 命中 | data_id=2 | `request_body["parameters"]["adapter_id"] == "LoraC"` |
| UT-12 | `TGICustomAPI.get_request_body` 未命中 | data_id=99 | `parameters` 不含 `adapter_id` 键 |
| UT-13 | `MindieStreamApi.get_request_body` 命中 | data_id=3 | `parameters["adapter_id"] == "LoraD"` |
| UT-14 | `GenInferencer.do_request` 写 data_id | 正常 case | 生成的 `output.data_id == data["index"]`（调用前已 pop）|

### 6.2 接口测试

无新增 HTTP 接口定义（沿用 base 类的 `get_request_body` 返回结构）。**重构式协议字段**：仅 LoRA 命中时多出 / 替换 1 个字段。
- **必选字段**：`stream / messages / max_tokens / model`（vLLM）；`inputs / parameters`（TGI）；`inputs / stream / parameters`（MindIE Stream）—— 全部沿用原状。
- **可选字段 / 新增字段**：LoRA 命中时 `model` 被替换为 LoRA 适配器名（vLLM）或 `parameters.adapter_id` 被写入（TGI / MindIE）。Mock 出的 `request_body` 必须通过 dict 类型检查 / `ast.literal_eval` 等校验。
- **字段长度**：`adapter_id` / `model` 字符串长度无约束（透传 adapter 名）。

### 6.3 业务场景测试

| 场景 | 描述 |
| --- | --- |
| BS-1 单 LoRA 场景 | 整个数据集都映射到同一 LoRA adapter。预期：所有请求都路由到该 LoRA。 |
| BS-2 多 LoRA 混部 | JSON 中 `{"0":"A","1":"B"}`，不同 data_id 命中不同 LoRA。预期：相邻请求的 LoRA 由 adapter 名验证。 |
| BS-3 base + LoRA 混合 | JSON 只覆盖部分 data_id（如 `{0:"A"}`，其余无 key）。预期：未覆盖的 case 仍打到 base 模型（用 self.model）。 |
| BS-4 纯 base 场景 | 完全不配 `lora_data_map_file`。预期：行为与改动前一致，回归测试覆盖。 |
| BS-5 perf 模式 | 同时跑 `--mode perf` 与 LoRA。预期：`output.data_id` 不影响 perf 收集（performance_handler 通过 `output.data_id` 取不到也容忍）。 |

### 6.4 异常场景测试

| 场景 | 触发 | 预期 |
| --- | --- | --- |
| EA-1 JSON 文件不存在 | `lora_data_map_file="/tmp/nope.json"` | `self.lora_data_map = None`；所有 case 走 base 模型；记 `logger.warning`。 |
| EA-2 JSON 内容非法 | 文件内容 `not json` | 同 EA-1。 |
| EA-3 空 dict | `{}` | 所有 case 走 base 模型；不命中任何 LoRA。 |
| EA-4 None / 空串 路径 | `lora_data_map_file=None` 或 `""` | 等价于未配置；走 base 模型。 |
| EA-5 `do_request` 未挂 `data_id`（防御性）| 注入自定义 model 类继承 BaseAPIModel 但不依赖 GenInferencer | `getattr(output, "data_id", None)` 返回 None → 走 base 模型。 |
| EA-6 部分 case 失败（服务端超时）| vLLM / TGI 偶发 5xx | 沿用原有重试 / skip 逻辑，不影响 LoRA 选择（每次重试都重新跑 `_resolve_lora_model_name`，结果稳定）。 |
| EA-7 全部 case 失败 | 服务端彻底宕机 | 不会因为 LoRA 字段未命中而报新错，所有 case 走 base 模型且按原错误处理。 |

---

## 附录 A：JSON 文件格式与示例

`lora_data_map.json`（与老版本格式完全一致）：

```json
{
  "0": "LoraAdapter1",
  "1": "LoraAdapter2",
  "6": "LoraAdapter1"
}
```

- **key**：字符串化的 dataset 行号（int → str），与 `output.data_id` 通过 `f"{data_id}"` 对齐。
- **value**：LoRA 适配器名（vLLM 服务端已注册的 LoRA 名 / TGI & MindIE 服务端已加载的 adapter 名）。

---

## 附录 B：Config 用户使用示例

```python
models = [
    dict(
        type=VLLMCustomAPIChat,   # 仍是 VLLMCustomAPIChat，无需换成新类
        abbr='vllm-api-chat-lora',
        host_ip='127.0.0.1',
        host_port=8080,
        max_out_len=2048,
        retry=3,
        generation_kwargs=dict(
            temperature=0,
            ignore_eos=True,
            lora_data_map_file='./lora_data_map.json',  # ★ 唯一新增参数
        ),
    ),
]
```

同样地，`type=` 也可以是 `VLLMCustomAPI` / `TGICustomAPI` / `MindieStreamApi`，行为保持一致。
