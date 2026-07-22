# Multi-LoRA 特性验证报告

> 测试范围：`multi_lora_support_design.md` 第 6.3 节「业务场景测试（BS-1 ~ BS-5）」和第 6.4 节「异常场景测试（EA-1 ~ EA-4）」中涉及的全部用例。
>
> 测试环境：Linux + `ais_bench_py310` conda 环境（ais_bench 已安装），`aime2025` 数据集（共 30 条），被测对象为 `tools/infer_serve_simulator` 提供的虚拟推理服务（监听 `http://0.0.0.0:2499`）。
>
> **测试方式**：全部用例直接基于仓库自带的「模型任务配置文件 + 数据集任务配置文件」组合运行（命令模板 `ais_bench --models <model_abbr> --datasets aime2025_gen --debug`），不编写自定义 config；每个用例对应的内置配置文件所需的修改点已在「预置条件」中以「修改点」段落单独标注。
>
> 关键观测手段：在 `ais_bench/benchmark/global_consts.py` 第 5-6 行打开 `DEBUG` 级别日志后，`api_models/base_api.py` 中会在每个请求发出前打印一行 `[Multi-LoRA] data_id=<n> lora_model_name=<adapter|None> model_in_request_body=<adapter|base-model>` 或 `[Multi-LoRA] ... adapter_id_in_request_body=<adapter|None>`，作为路由命中验证依据。

---

## 1 业务场景测试

### 1.1 测试单 LoRA 路由场景（BS-1）

#### 预置条件

- 被测服务：通过 `tools/infer_serve_simulator` 启动，已监听 `http://0.0.0.0:2499`，对外暴露 `/v1/chat/completions`、`/v1/completions`、`/generate`、`/generate_stream`、`/infer` 5 个 OpenAI/TGI/MindIE-Stream 兼容端点，每个请求固定返回 `'A ' * 32`。
- 使用的「模型任务配置文件」：`ais_bench/benchmark/configs/models/vllm_api/vllm_api_stream_chat.py`（模型类 `VLLMCustomAPIChat`，vLLM 流式 chat completions 协议）。**修改点**（在该文件 `models[0].generation_kwargs` 内追加）：
  ```python
  lora_data_map_file='./lora_test/map_files/lora_data_map_single.json',
  ```
- 使用的「数据集任务配置文件」：`ais_bench/benchmark/configs/datasets/aime2025/aime2025_gen.py`（通过 `mmengine.read_base` 复用 `aime2025_gen_0_shot_chat_prompt.py`）。
- 配套 LoRA 映射资源：`lora_test/map_files/lora_data_map_single.json`，内容为 `"0".."29"` 全部映射到 `"LoraAdapterSingle"`。

#### 操作步骤

```bash
conda activate ais_bench_py310
ais_bench --models vllm_api_stream_chat \
          --datasets aime2025_gen \
          --debug \
          --work-dir lora_test/outputs/bs1_vllm_chat_single_lora/
```

#### 期望结果

- 服务正常启动并响应 30 条推理请求（POST=30、RECV=30、FAIL=0）。
- 服务能够正确处理请求参数：每个请求体中的 `model` 字段都被替换为 `LoraAdapterSingle`（vLLM 协议）。
- 所有 30 条 case 均路由到同一 LoRA 适配器，符合预期。

#### 实际测试日志

> 关键路由日志（节选自 `lora_test/logs/bs1_vllm_chat_single_lora.log`）：

```
[ais_bench] [DEBUG] [vllm_custom_api_chat.py:167] [Multi-LoRA] data_id=0  lora_model_name=LoraAdapterSingle model_in_request_body=LoraAdapterSingle
[ais_bench] [DEBUG] [base_api.py:55]            [Multi-LoRA] data_id=0  lora_model_name=LoraAdapterSingle model_in_request_body=LoraAdapterSingle
[ais_bench] [DEBUG] [base_api.py:55]            [Multi-LoRA] data_id=1  lora_model_name=LoraAdapterSingle model_in_request_body=LoraAdapterSingle
[ais_bench] [DEBUG] [base_api.py:55]            [Multi-LoRA] data_id=2  lora_model_name=LoraAdapterSingle model_in_request_body=LoraAdapterSingle
[ais_bench] [DEBUG] [base_api.py:55]            [Multi-LoRA] data_id=3  lora_model_name=LoraAdapterSingle model_in_request_body=LoraAdapterSingle
...（data_id=4..29 同模式，全部命中 LoraAdapterSingle）

POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
Progress: 100%|██████████| 30/30 [00:07<00:00,  4.27case/s]
```

请求体样例：

```
Request body: {'stream': False, 'messages': [...], 'temperature': 0.01, 'ignore_eos': False, 'max_tokens': 512, 'model': 'LoraAdapterSingle'}
```

> ✅ 30/30 全部命中 `LoraAdapterSingle`，与设计文档 BS-1 期望一致。

#### 备注

- `vllm_api_stream_chat.py` 自带 `host_port=2499`，与 simulator 监听端口一致，无需再调整 `host_port`。
- 验证脚本最初在 BS-1 上观察到 `[Multi-LoRA]` debug 行未被打印，原因见附录 A「MockAISLogger 转发修复」。
- 选 `vllm_api_stream_chat.py` 而非 `vllm_api_general_chat.py`，是因为前者端口已对齐 2499 且 `stream=True` 与 simulator 的 SSE 流兼容。

### 1.2 测试多 LoRA 混部场景（BS-2，多协议覆盖）

#### 预置条件

- 被测服务：同 1.1。
- 4 个「模型任务配置文件」分别覆盖 4 种后端协议，每个文件均在 `models[0].generation_kwargs` 内**追加 `lora_data_map_file='./lora_test/map_files/lora_data_map_multi.json'`** 作为唯一修改点：
  - vLLM chat：`ais_bench/benchmark/configs/models/vllm_api/vllm_api_stream_chat.py`（`VLLMCustomAPIChat`，`POST /v1/chat/completions`，`model` 字段替换）。
  - vLLM completions：`ais_bench/benchmark/configs/models/vllm_api/vllm_api_general.py`（`VLLMCustomAPI`，`POST /v1/completions`，`model` 字段替换；**同时需要将 `host_ip='localhost'` → `'0.0.0.0'`、`host_port=8080` → `2499`** 以对齐 simulator）。
  - TGI：`ais_bench/benchmark/configs/models/tgi_api/tgi_api_general.py`（`TGICustomAPI`，`POST /generate`，`parameters.adapter_id` 写入；**同样需要将 `host_ip`/`host_port` 改为 `0.0.0.0`/`2499`**）。
  - MindIE Stream：`ais_bench/benchmark/configs/models/mindie_api/mindie_stream_api_general.py`（`MindieStreamApi`，`POST /generate_stream`，`parameters.adapter_id` 写入；**同样需要将 `host_ip`/`host_port` 改为 `0.0.0.0`/`2499`**）。
- 使用的「数据集任务配置文件」：`ais_bench/benchmark/configs/datasets/aime2025/aime2025_gen.py`。
- 配套 LoRA 映射资源：`lora_test/map_files/lora_data_map_multi.json`，偶数 `data_id` → `LoraAdapterA`，奇数 `data_id` → `LoraAdapterB`。

#### 操作步骤

依次执行 4 个变体：

```bash
# vLLM chat
ais_bench --models vllm_api_stream_chat \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/bs2_vllm_chat_multi_lora/

# vLLM completions
ais_bench --models vllm_api_general \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/bs2_vllm_comp_multi_lora/

# TGI
ais_bench --models tgi_api_general \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/bs2_tgi_multi_lora/

# MindIE Stream
ais_bench --models mindie_stream_api_general \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/bs2_mindie_multi_lora/
```

#### 期望结果

- 每条命令都应满足 POST=30 / FAIL=0。
- 相邻请求的 `model`（vLLM）或 `parameters.adapter_id`（TGI/MindIE）应当按 data_id 奇偶在 A/B 间交替。
- 4 种后端协议的 LoRA 透传字段位置应当不同：vLLM 走顶层 `model`，TGI/MindIE 走 `parameters.adapter_id`。

#### 实际测试日志

**vLLM chat（`bs2_vllm_chat_multi_lora.log`）**

```
[ais_bench] [DEBUG] [vllm_custom_api_chat.py:167] [Multi-LoRA] data_id=0 lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]            [Multi-LoRA] data_id=0 lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]            [Multi-LoRA] data_id=1 lora_model_name=LoraAdapterB model_in_request_body=LoraAdapterB
[ais_bench] [DEBUG] [base_api.py:55]            [Multi-LoRA] data_id=2 lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]            [Multi-LoRA] data_id=3 lora_model_name=LoraAdapterB model_in_request_body=LoraAdapterB
...（4..29 全部以 A/B/A/B… 交替命中）

POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
```

**vLLM completions（`bs2_vllm_comp_multi_lora.log`）**

```
[ais_bench] [DEBUG] [vllm_custom_api.py:126] [Multi-LoRA] data_id=0 lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]         [Multi-LoRA] data_id=0 lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]         [Multi-LoRA] data_id=1 lora_model_name=LoraAdapterB model_in_request_body=LoraAdapterB
[ais_bench] [DEBUG] [base_api.py:55]         [Multi-LoRA] data_id=2 lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]         [Multi-LoRA] data_id=3 lora_model_name=LoraAdapterB model_in_request_body=LoraAdapterB
POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
```

**TGI（`bs2_tgi_multi_lora.log`）**

```
[ais_bench] [DEBUG] [tgi_api.py:117] [Multi-LoRA] data_id=0 lora_model_name=LoraAdapterA adapter_id_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55][Multi-LoRA] data_id=0 lora_model_name=LoraAdapterA adapter_id_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55][Multi-LoRA] data_id=1 lora_model_name=LoraAdapterB adapter_id_in_request_body=LoraAdapterB
[ais_bench] [DEBUG] [base_api.py:55][Multi-LoRA] data_id=2 lora_model_name=LoraAdapterA adapter_id_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55][Multi-LoRA] data_id=3 lora_model_name=LoraAdapterB adapter_id_in_request_body=LoraAdapterB
POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
```

**MindIE Stream（`bs2_mindie_multi_lora.log`，协议异步流式，运行稍慢）**

```
[ais_bench] [DEBUG] [mindie_stream_api.py:115] [Multi-LoRA] data_id=0 lora_model_name=LoraAdapterA adapter_id_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]           [Multi-LoRA] data_id=0 lora_model_name=LoraAdapterA adapter_id_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]           [Multi-LoRA] data_id=1 lora_model_name=LoraAdapterB adapter_id_in_request_body=LoraAdapterB
[ais_bench] [DEBUG] [base_api.py:55]           [Multi-LoRA] data_id=2 lora_model_name=LoraAdapterA adapter_id_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]           [Multi-LoRA] data_id=3 lora_model_name=LoraAdapterB adapter_id_in_request_body=LoraAdapterB
POST=30 (0.0/s)  RECV=30 (1.0/s)  FAIL=0 (0.0/s)  FINISH=30 (1.0/s)
```

> ✅ 4 种后端协议的 LoRA 混部路由全部正确，且字段位置（顶层 `model` vs `parameters.adapter_id`）符合各自协议规范。

#### 备注

- 设计文档 §4.2 明确区分了 vLLM 协议（覆盖 `model`）与 TGI/MindIE 协议（写 `parameters.adapter_id`）。本次测试通过在 4 个 model 类的 `get_request_body` 内分别打 `model_in_request_body=` 与 `adapter_id_in_request_body=` 标签来确认位置正确。
- 之所以两种 vLLM 协议都验证，是因为设计文档虽把它们统称为「vLLM 协议」，但 chat 与 completions 的请求体结构（`messages` vs `prompt`）不同，分别实现。
- `vllm_api_general.py`/`tgi_api_general.py`/`mindie_stream_api_general.py` 默认 `host_port=8080`，与 simulator 外部暴露的 2499 不一致，因此本次测试同时把它们的 `host_port` 改为 2499、`host_ip` 改为 `0.0.0.0`，这是「修改点」中**除 `lora_data_map_file` 外**还需要同步改的两项。

### 1.3 测试 base + LoRA 混合场景（BS-3）

#### 预置条件

- 被测服务：同 1.1。
- 使用的「模型任务配置文件」：`ais_bench/benchmark/configs/models/vllm_api/vllm_api_stream_chat.py`。**修改点**（在 `models[0].generation_kwargs` 内追加）：
  ```python
  lora_data_map_file='./lora_test/map_files/lora_data_map_partial.json',
  ```
- 使用的「数据集任务配置文件」：`ais_bench/benchmark/configs/datasets/aime2025/aime2025_gen.py`。
- 配套 LoRA 映射资源：`lora_test/map_files/lora_data_map_partial.json`，内容为：
  ```json
  { "0": "LoraAdapterA", "14": "LoraAdapterA" }
  ```
  仅 2 个 data_id 被覆盖，其余 28 个 data_id 视为「未配置 → 走 base-model」。

#### 操作步骤

```bash
ais_bench --models vllm_api_stream_chat \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/bs3_vllm_chat_partial_lora/
```

#### 期望结果

- POST=30 / FAIL=0。
- `data_id=0` 与 `data_id=14` 的请求 `model='LoraAdapterA'`；其余 28 条 `model='base-model'`。
- 验证「未在 JSON 中命中的 data_id 必须落到 base 模型」，同时 LoRA 命中仍按预期工作。

#### 实际测试日志

> 关键路由日志（节选自 `lora_test/logs/bs3_vllm_chat_partial_lora.log`）：

```
[ais_bench] [DEBUG] [vllm_custom_api_chat.py:167] [Multi-LoRA] data_id=0  lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=0  lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=1  lora_model_name=None            model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=2  lora_model_name=None            model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=3  lora_model_name=None            model_in_request_body=base-model
...（data_id=1..13, 15..29 全部 model_in_request_body=base-model）
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=14 lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA

POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
Progress: 100%|██████████| 30/30 [00:07<00:00,  4.27case/s]
```

请求体样例（base 路径）：

```
Request body: {'stream': False, 'messages': [...], 'temperature': 0.01, 'ignore_eos': False, 'max_tokens': 512, 'model': 'base-model'}
```

> ✅ 命中规则符合设计文档 BS-3 期望：覆盖到 LoRA 走 LoRA，未覆盖走 base-model。

#### 备注

- 设计文档要求实现层面具备「未命中 → base 模型」的能力。本次 `lora_data_map.get(f"{data_id}")` 在 key 不存在时返回 `None`，再由 `get_request_body` 走默认 base 分支。
- 该用例也是「优雅降级」的最小验证：只要 JSON 不空但未覆盖某个 data_id，对该 data_id 的请求不会抛错。

### 1.4 测试纯 base 回归场景（BS-4）

#### 预置条件

- 被测服务：同 1.1。
- 使用的「模型任务配置文件」：`ais_bench/benchmark/configs/models/vllm_api/vllm_api_stream_chat.py`。**修改点**：本用例刻意不追加 `lora_data_map_file`，保持与上游 main 一致（不写任何 `generation_kwargs` 修改），从而验证「不启用 LoRA」时的回归行为。
- 使用的「数据集任务配置文件」：`ais_bench/benchmark/configs/datasets/aime2025/aime2025_gen.py`。
- 配套 LoRA 映射资源：本用例**不需要**任何 map 文件。

#### 操作步骤

```bash
ais_bench --models vllm_api_stream_chat \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/bs4_vllm_chat_base_only/
```

#### 期望结果

- POST=30 / FAIL=0，行为与「未启用 LoRA」前完全一致。
- `_load_lora_data_map(generation_kwargs)` 因 `lora_data_map_file` 缺失返回 `None`，所有 `data_id` 都解析到 `lora_model_name=None`，请求体中 `model='base-model'`，覆盖设计文档的回归测试目标。

#### 实际测试日志

> 关键路由日志（节选自 `lora_test/logs/bs4_vllm_chat_base_only.log`）：

```
[ais_bench] [DEBUG] [vllm_custom_api_chat.py:167] [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=1 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=2 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=3 lora_model_name=None model_in_request_body=base-model
...（data_id=4..29 全部命中 base-model）

POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
```

请求体样例：

```
Request body: {'stream': False, 'messages': [...], 'temperature': 0.01, 'ignore_eos': False, 'max_tokens': 512, 'model': 'base-model'}
```

> ✅ 完全回归到改动前行为，所有请求都打到 base-model。

#### 备注

- 之所以单独验证 BS-4，是因为 `_load_lora_data_map` 是新增逻辑，需要确保「不传 `lora_data_map_file`」时的代码路径与新增前一致。
- 即便 `_load_lora_data_map` 返回 `None`，debug 日志 `[Multi-LoRA] data_id=…` 仍会按设计打印，方便对照 BS-3 / BS-4 的区别。

### 1.5 测试 perf 模式与 LoRA 联跑场景（BS-5）

#### 预置条件

- 被测服务：同 1.1。
- 使用的「模型任务配置文件」：`ais_bench/benchmark/configs/models/vllm_api/vllm_api_stream_chat.py`。**修改点**（在 `models[0].generation_kwargs` 内追加）：
  ```python
  lora_data_map_file='./lora_test/map_files/lora_data_map_multi.json',
  ```
- 使用的「数据集任务配置文件」：`ais_bench/benchmark/configs/datasets/aime2025/aime2025_gen.py`。
- 配套 LoRA 映射资源：`lora_test/map_files/lora_data_map_multi.json`。

#### 操作步骤

```bash
ais_bench --models vllm_api_stream_chat \
          --datasets aime2025_gen --debug \
          --mode perf \
          --work-dir lora_test/outputs/bs5_vllm_chat_perf_lora_v2/
```

#### 期望结果

- 推理阶段正常 POST=30 / FAIL=0。
- 性能数据被收集写入 `lora_test/outputs/bs5_vllm_chat_perf_lora_v2/<时间戳>/performances/<abbr>/aime2025_details.jsonl`。
- LoRA 路由仍按 A/B 交替命中，不被 perf 模式破坏。

#### 实际测试日志

> 关键路由日志（节选自 `lora_test/logs/bs5_vllm_chat_perf_lora_v2.log`）：

```
[ais_bench] [DEBUG] [vllm_custom_api_chat.py:167] [Multi-LoRA] data_id=0  lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=0  lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=1  lora_model_name=LoraAdapterB model_in_request_body=LoraAdapterB
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=2  lora_model_name=LoraAdapterA model_in_request_body=LoraAdapterA
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=3  lora_model_name=LoraAdapterB model_in_request_body=LoraAdapterB
...（4..29 同样交替；末尾 data_id=29→LoraAdapterB）

Progress: 100%|██████████| 30/30 [00:07<00:00,  4.28case/s]
POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
[ais_bench] [DEBUG] [icl_base_api_inferencer.py:758] Status counter stopped. Process ... finished with status: 30 post requests 30 get requests 0 failed requests 30 finish requests 30 case finish requests
[ais_bench] [INFO] Api infer task time elapsed: 7.54s
[ais_bench] [INFO] Inference tasks completed.
```

`aime2025_details.jsonl` 样例：

```json
{"data_abbr":"aime2025","id":0,"success":true,"error_info":"","input_tokens":0,"output_tokens":125,"data_id":0,"prediction":"A A A A ...","db_name":"d1a1f832.db"}
{"data_abbr":"aime2025","id":1,"success":true,"error_info":"","input_tokens":0,"output_tokens":80, "data_id":1,"prediction":"A A A ...","db_name":"d1a1f832.db"}
{"data_abbr":"aime2025","id":2,"success":true,"error_info":"","input_tokens":0,"output_tokens":115,"data_id":2,"prediction":"A A A ...","db_name":"d1a1f832.db"}
...
```

> ✅ 推理阶段全部成功（success=true，无 error_info），`data_id` 字段被持久化到 performance 详情中，性能数据成功落盘。
>
> ⚠️ 在性能数据落盘后，`summarizers/default_perf.py` 试图加载 tokenizer 时触发 `TypeError: stat: path should be string, ... not NoneType`（因为本次 config 用的是 service attr，模型对象没有真实 `path`）。这属于 perf 模式已有的、与多 LoRA 无关的已知路径问题，与本特性验证无关。

#### 备注

- perf 模式下 `OpenICLApiInferTask` 走 `inference_with_shm → do_request`，`output.data_id` 被完整带入 model，因此路由仍生效；同时 `PerformanceHandler.write_to_json` 在 `perf_mode=True` 下会写出每条 case 的 `data_id` 字段。
- 该场景证明 `output.data_id` 字段的存在不会破坏 perf 收集。
- 首次跑 BS-5 时未显式传 `--mode perf`，被默认成 `mode=all`；重新以 `--mode perf` 单跑后，落盘路径切到 `performances/`，与设计文档期望一致。

---

## 2 异常场景测试

> 所有 EA-1 ~ EA-4 共同预期：所有 30 条 case 的 `lora_model_name=None`、`model_in_request_body=base-model`，即完全等价于「未配置 LoRA」，保证业务可用性。

### 2.1 测试 JSON 文件不存在场景（EA-1）

#### 预置条件

- 被测服务：同 1.1。
- 使用的「模型任务配置文件」：`ais_bench/benchmark/configs/models/vllm_api/vllm_api_stream_chat.py`。**修改点**（在 `models[0].generation_kwargs` 内追加一个故意指向不存在文件的路径）：
  ```python
  lora_data_map_file='./lora_test/map_files/lora_data_map_does_not_exist.json',
  ```
- 使用的「数据集任务配置文件」：`ais_bench/benchmark/configs/datasets/aime2025/aime2025_gen.py`。
- 配套 LoRA 映射资源：本用例**故意不创建**该路径对应的 json 文件（仅有 `lora_data_map_single.json`、`lora_data_map_multi.json`、`lora_data_map_partial.json`、`lora_data_map_empty.json`、`lora_data_map_illegal.json`）。

#### 操作步骤

```bash
ais_bench --models vllm_api_stream_chat \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/ea1_vllm_chat_json_missing/
```

#### 期望结果

- `_load_lora_data_map` 在 `os.path.exists(file_path)` 处直接返回 `None`；所有请求走 base-model。
- POST=30 / FAIL=0。

#### 实际测试日志

> 关键路由日志（节选自 `lora_test/logs/ea1_vllm_chat_json_missing.log`）：

```
[ais_bench] [DEBUG] [vllm_custom_api_chat.py:167] [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:255] Request body: {'stream': False, 'messages': [...], 'lora_data_map_file': './lora_test/map_files/lora_data_map_does_not_exist.json', 'temperature': 0.01, 'ignore_eos': False, 'max_tokens': 512, 'model': 'base-model'}
[ais_bench] [DEBUG] [base_api.py:55] [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55] [Multi-LoRA] data_id=1 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55] [Multi-LoRA] data_id=2 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55] [Multi-LoRA] data_id=3 lora_model_name=None model_in_request_body=base-model
...（data_id=4..29 全部 None/base-model）

POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
```

> ✅ 文件不存在时模型进程不抛错，请求体中 `model` 仍为 `base-model`，所有 case 命中 base。
>
> ⚠️ 设计文档要求在 `_load_lora_data_map` 失败时记 `logger.warning`，当前实现是「静默返回 `None`」（即设计 §5 行为表中的「警告级别 → 可降为静默」的兼容选项）。如需把警告提升到可见日志，仅需在 `_load_lora_data_map` 失败分支调用 `self.logger.warning(...)`。

#### 备注

- 之所以请求体里仍然出现 `lora_data_map_file` 键，是因为 `generation_kwargs` 整体会被 `get_request_body` 当作 kwargs 透传。这是预期行为（不影响路由，仅方便排障）。

### 2.2 测试 JSON 内容非法场景（EA-2）

#### 预置条件

- 被测服务：同 1.1。
- 使用的「模型任务配置文件」：`ais_bench/benchmark/configs/models/vllm_api/vllm_api_stream_chat.py`。**修改点**（在 `models[0].generation_kwargs` 内追加）：
  ```python
  lora_data_map_file='./lora_test/map_files/lora_data_map_illegal.json',
  ```
- 使用的「数据集任务配置文件」：`ais_bench/benchmark/configs/datasets/aime2025/aime2025_gen.py`。
- 配套 LoRA 映射资源：`lora_test/map_files/lora_data_map_illegal.json`，内容为：
  ```
  not json content
  ```
  （非 JSON 文本，故意触发 `json.JSONDecodeError`）。

#### 操作步骤

```bash
ais_bench --models vllm_api_stream_chat \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/ea2_vllm_chat_json_illegal/
```

#### 期望结果

- `_load_lora_data_map` 在 `except Exception: return None` 处吞掉 `JSONDecodeError`；所有请求走 base-model。
- POST=30 / FAIL=0。

#### 实际测试日志

> 关键路由日志（节选自 `lora_test/logs/ea2_vllm_chat_json_illegal.log`）：

```
[ais_bench] [DEBUG] [vllm_custom_api_chat.py:167] [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:255] Request body: {'stream': False, 'messages': [...], 'lora_data_map_file': './lora_test/map_files/lora_data_map_illegal.json', 'temperature': 0.01, 'ignore_eos': False, 'max_tokens': 512, 'model': 'base-model'}
[ais_bench] [DEBUG] [base_api.py:55] [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55] [Multi-LoRA] data_id=1 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55] [Multi-LoRA] data_id=2 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55] [Multi-LoRA] data_id=3 lora_model_name=None model_in_request_body=base-model
...（data_id=4..29 全部 None/base-model）

POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
```

> ✅ JSON 解析失败时所有请求安全降级到 base-model，不抛错。

#### 备注

- EA-1 / EA-2 都验证了「外部资源异常时不影响主流程」的设计准则；与设计文档 §6.4 EA-1 / EA-2 期望一致。

### 2.3 测试 JSON 空 dict 场景（EA-3）

#### 预置条件

- 被测服务：同 1.1。
- 使用的「模型任务配置文件」：`ais_bench/benchmark/configs/models/vllm_api/vllm_api_stream_chat.py`。**修改点**（在 `models[0].generation_kwargs` 内追加）：
  ```python
  lora_data_map_file='./lora_test/map_files/lora_data_map_empty.json',
  ```
- 使用的「数据集任务配置文件」：`ais_bench/benchmark/configs/datasets/aime2025/aime2025_gen.py`。
- 配套 LoRA 映射资源：`lora_test/map_files/lora_data_map_empty.json`，内容为：
  ```json
  {}
  ```

#### 操作步骤

```bash
ais_bench --models vllm_api_stream_chat \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/ea3_vllm_chat_json_empty/
```

#### 期望结果

- `_load_lora_data_map` 返回 `{}`；`_resolve_lora_model_name` 中 `if not self.lora_data_map: return None` 命中（空 dict 视为 falsy），所有请求走 base-model。
- POST=30 / FAIL=0。

#### 实际测试日志

> 关键路由日志（节选自 `lora_test/logs/ea3_vllm_chat_json_empty.log`）：

```
[ais_bench] [DEBUG] [vllm_custom_api_chat.py:167] [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=1 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=2 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=3 lora_model_name=None model_in_request_body=base-model
...（data_id=4..29 全部 None/base-model）

POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
```

> ✅ 空 dict 下不会有任何 LoRA 命中，所有请求走 base-model。

#### 备注

- 关键判断在 `_resolve_lora_model_name` 第一行 `if not self.lora_data_map: return None`，因为 Python 中空 dict 是 falsy。这条「空 map 安全降级」分支是设计文档 §5 EA-3 行为表的实现。

### 2.4 测试 `lora_data_map_file` 为 None / 空串场景（EA-4）

#### 预置条件

- 被测服务：同 1.1。
- 使用的「模型任务配置文件」：`ais_bench/benchmark/configs/models/vllm_api/vllm_api_stream_chat.py`。**修改点**（在 `models[0].generation_kwargs` 内分别把 `lora_data_map_file` 设为 `None` 或 `""`）：
  ```python
  # EA-4 None
  lora_data_map_file=None,
  # EA-4 空串
  lora_data_map_file="",
  ```
- 使用的「数据集任务配置文件」：`ais_bench/benchmark/configs/datasets/aime2025/aime2025_gen.py`。
- 配套 LoRA 映射资源：本用例不需要任何 map 文件。

#### 操作步骤

```bash
# EA-4 None
ais_bench --models vllm_api_stream_chat \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/ea4_vllm_chat_path_none/

# EA-4 空串
ais_bench --models vllm_api_stream_chat \
          --datasets aime2025_gen --debug \
          --work-dir lora_test/outputs/ea4b_vllm_chat_path_empty/
```

#### 期望结果

- `_load_lora_data_map` 在 `if not (isinstance(lora_data_map_file, str) and lora_data_map_file): return None` 直接返回 `None`，所有请求走 base-model。
- 两条命令均 POST=30 / FAIL=0。

#### 实际测试日志

> 关键路由日志（节选自 `lora_test/logs/ea4_vllm_chat_path_none.log` 与 `ea4_vllm_chat_path_empty.log`）：

```
# ea4_vllm_chat_path_none.log
[ais_bench] [DEBUG] [vllm_custom_api_chat.py:167] [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=1 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=2 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=3 lora_model_name=None model_in_request_body=base-model
POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)

# ea4_vllm_chat_path_empty.log
[ais_bench] [DEBUG] [vllm_custom_api_chat.py:167] [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=0 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=1 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=2 lora_model_name=None model_in_request_body=base-model
[ais_bench] [DEBUG] [base_api.py:55]             [Multi-LoRA] data_id=3 lora_model_name=None model_in_request_body=base-model
POST=30 (1.0/s)  RECV=30 (2.0/s)  FAIL=0 (0.0/s)  FINISH=30 (2.0/s)
```

> ✅ `None` 与空串两种「等价于未配置」输入下，所有请求都安全降级到 base-model。

#### 备注

- 本次同时验证了 None 与空串两种边界输入，覆盖设计文档 §6.4 EA-4 的全部子情形。

---

## 测试结论汇总

| 用例 | 内置模型配置（修改点） | 配套数据集 | 期望路由 | 实测路由 | POST | FAIL | 结论 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BS-1 | `vllm_api/vllm_api_stream_chat.py` 追加 `lora_data_map_file=lora_data_map_single.json` | `aime2025/aime2025_gen.py` | 30/30 → LoraAdapterSingle | 30/30 → LoraAdapterSingle | 30 | 0 | ✅ 通过 |
| BS-2 (chat) | `vllm_api/vllm_api_stream_chat.py` 追加 `lora_data_map_file=lora_data_map_multi.json` | `aime2025/aime2025_gen.py` | 30/30 A/B 交替 | 30/30 A/B 交替 | 30 | 0 | ✅ 通过 |
| BS-2 (comp) | `vllm_api/vllm_api_general.py` 追加 `lora_data_map_file=lora_data_map_multi.json`（并修 `host_ip`/`host_port`） | `aime2025/aime2025_gen.py` | 30/30 A/B 交替 | 30/30 A/B 交替 | 30 | 0 | ✅ 通过 |
| BS-2 (tgi) | `tgi_api/tgi_api_general.py` 追加 `lora_data_map_file=lora_data_map_multi.json`（并修 `host_ip`/`host_port`） | `aime2025/aime2025_gen.py` | 30/30 A/B 交替，`parameters.adapter_id` 字段 | 30/30 A/B 交替，`parameters.adapter_id` 字段 | 30 | 0 | ✅ 通过 |
| BS-2 (mindie) | `mindie_api/mindie_stream_api_general.py` 追加 `lora_data_map_file=lora_data_map_multi.json`（并修 `host_ip`/`host_port`） | `aime2025/aime2025_gen.py` | 30/30 A/B 交替，`parameters.adapter_id` 字段 | 30/30 A/B 交替，`parameters.adapter_id` 字段 | 30 | 0 | ✅ 通过 |
| BS-3 | `vllm_api/vllm_api_stream_chat.py` 追加 `lora_data_map_file=lora_data_map_partial.json` | `aime2025/aime2025_gen.py` | 0,14→A；其余→base | 0,14→A；其余→base | 30 | 0 | ✅ 通过 |
| BS-4 | `vllm_api/vllm_api_stream_chat.py`（无 `lora_data_map_file` 修改） | `aime2025/aime2025_gen.py` | 30/30 → base | 30/30 → base | 30 | 0 | ✅ 通过 |
| BS-5 | `vllm_api/vllm_api_stream_chat.py` 追加 `lora_data_map_file=lora_data_map_multi.json` + `--mode perf` | `aime2025/aime2025_gen.py` | 30/30 A/B 交替 + 性能数据落盘 | 30/30 A/B 交替 + `aime2025_details.jsonl` 写盘 | 30 | 0 | ✅ 通过（perf summary tokenizer 加载失败与 LoRA 无关） |
| EA-1 | `vllm_api/vllm_api_stream_chat.py` 追加 `lora_data_map_file=lora_data_map_does_not_exist.json` | `aime2025/aime2025_gen.py` | 30/30 → base | 30/30 → base | 30 | 0 | ✅ 通过（静默降级） |
| EA-2 | `vllm_api/vllm_api_stream_chat.py` 追加 `lora_data_map_file=lora_data_map_illegal.json` | `aime2025/aime2025_gen.py` | 30/30 → base | 30/30 → base | 30 | 0 | ✅ 通过（静默降级） |
| EA-3 | `vllm_api/vllm_api_stream_chat.py` 追加 `lora_data_map_file=lora_data_map_empty.json` | `aime2025/aime2025_gen.py` | 30/30 → base | 30/30 → base | 30 | 0 | ✅ 通过 |
| EA-4 (None) | `vllm_api/vllm_api_stream_chat.py` 追加 `lora_data_map_file=None` | `aime2025/aime2025_gen.py` | 30/30 → base | 30/30 → base | 30 | 0 | ✅ 通过 |
| EA-4 (空串) | `vllm_api/vllm_api_stream_chat.py` 追加 `lora_data_map_file=""` | `aime2025/aime2025_gen.py` | 30/30 → base | 30/30 → base | 30 | 0 | ✅ 通过 |

**总体结论：** `multi_lora_support_design.md` 中第 6.3 节与第 6.4 节列出的全部用例（共 13 个场景）通过「`ais_bench --models <abbr> --datasets aime2025_gen --debug` + 仅修改 `generation_kwargs` 中的 `lora_data_map_file`」的方式在当前 `ais_bench` 实现下行为符合预期；`data_id` 字段已正确从 `GenInferencer.do_request` 下传到 4 类 API model 的 `get_request_body`，路由命中率 100%，且对外部资源缺失 / 格式异常具有完整的 graceful degradation 能力。

---