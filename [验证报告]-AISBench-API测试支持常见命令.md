# 命令行支持覆盖 API 模型通用参数验证报告

> 对应设计文档：[design_doc.md](./design_doc.md)「命令行支持覆盖 API 模型通用参数」特性。
> 被测环境：`conda activate py310`，ais_bench（editable 安装于 `/home/y30044005/yh_dev/benchmark`）。
> 被测对象：本机已有虚拟推理服务 `http://0.0.0.0:8111`（`tools/infer_serve_simulator/flask_service.py`，gunicorn 启动）。
> 验收方法：运行结束后检查落盘 config 文件（`ConfigManager._dump_and_reload_config` 输出，`<work_dir>/<时间戳>/configs/*.py`）中的模型字段与命令行参数是否一致——命令行显式给定的字段须等于 CLI 值；未指定的字段保持配置文件原值、不新增 key。

## 1 测试环境与预置资源

#### 预置条件

> **被测服务**：`tools/infer_serve_simulator` 的 `flask_service.py`，由 gunicorn 启动并监听 `0.0.0.0:8111`：
> ```shell
> conda activate py310
> cd tools/infer_serve_simulator && gunicorn -w 4 -b 0.0.0.0:8111 flask_service:app --worker-class gevent
> ```
> 模拟服务已实现的路由（`flask_service.py`）：
> - `POST /v1/completions`（OpenAI completions，含流式）、`POST /v1/chat/completions`（OpenAI chat，含流式）
> - `POST /generate`、`POST /generate_stream`（TGI）
> - `POST /v2/models/qwen/generate`、`POST /v2/models/qwen/generate_stream`（Triton，模型名固定为 `qwen`）
> - `POST /infer`（MindIE）
>
> 验证服务可用性：
> ```shell
> curl -s -X POST http://0.0.0.0:8111/v1/chat/completions -H "Content-Type: application/json" \
>      -d '{"model":"Qwen","messages":[{"role":"user","content":"hi"}]}'   # 返回 {"choices":[{"message":{"content":"A "}}],...}
> ```
>
> **ais_bench 覆盖参数**：新增 `api_model_args` 命令组 12 个参数（`--path/--model-name/--request-rate/--retry/--api-key/--host-ip/--host-port/--url/--max-out-len/--batch-size/--trust-remote-code/--generation-kwargs`），全部默认 `None`。
>
> **tokenizer 路径**：`synthetic_*` 数据集需要模型 `path`（tokenizer 目录），统一使用 `/data/zhanggaohua/models/Qwen3-32B/`。
>
> **数据集**：`synthetic_gen_string`（10 条合成字符串样本，无需外部下载）。
>
> **URL 覆盖约定**：模型构造请求时会在 `url` 基础地址后追加接口路径（如 `v1/completions`），故覆盖 `--url` 时传基础地址 `http://0.0.0.0:8111/`（末尾带 `/`），避免出现 `/v1/completions/v1/completions` 双重路径。

#### 操作步骤

> ```shell
> conda activate py310
> cd /home/y30044005/yh_dev/benchmark
> # 通用基底参数（--models 入口场景）
> ais_bench --models <模型配置> --datasets synthetic_gen_string --summarizer example -m infer \
>           --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ \
>           <api_model_args 覆盖参数> --work-dir <输出目录>
> ```
> 全部 21 个用例的批量执行脚本与日志见 `test_outputs/api_model_overrides/`（`run_api_model_tests.py`、`logs/*.log`、`out/*`）。

#### 期望结果

> - 命令行显式提供的 `api_model_args` 覆盖所有模型配置中的对应字段，落盘 config 的模型字段等于 CLI 值；
> - `--model-name` 按模型 `type` 构造签名写入 `model`（vllm）或 `model_name`（triton）；对都不接收的类型（MindIE/TGI）打印 warning 且不新增键；
> - 未显式指定（值为 `None`）时行为与改造前完全一致（回归）；
> - vLLM / TGI / MindIE 协议可被 8111 模拟服务响应，推理链路跑通；Triton 协议因模拟服务模型名固定为 `qwen`（覆盖为 `Qwen` 后 404）仅验证配置覆盖，不验证端到端。

#### 备注

> - ais_bench 进程退出码与任务级失败解耦：任务构建/推理失败时主进程退出码仍为 0，任务失败信息记录在日志 `RUNNER-TASK-001 task failed ... code 1` 及 `logs/infer/<model>/<dataset>.out` 中。故校验类用例以日志中的错误文案为验收依据，而非进程退出码。
> - 覆盖后的值沿用既有 `build_model_from_cfg` 内 `_validate_model_cfg` 统一校验，无需重复实现字段校验。

---

## 1 接口测试

### 1.1 `--generation-kwargs` 合法 JSON 解析并覆盖（I1）

#### 预置条件
> 见「测试环境与预置资源」。使用 `vllm_api_general` 模型，`--url http://0.0.0.0:8111/`。

#### 操作步骤
> ```shell
> ais_bench --models vllm_api_general --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ \
>   --model-name Qwen --generation-kwargs '{"temperature": 0.99, "ignore_eos": true}' \
>   --work-dir test_outputs/api_model_overrides/out/I1
> ```

#### 期望结果
> - `argparse` 通过 `type=json.loads` 将 JSON 字符串解析为 dict；
> - 落盘 config 的 `generation_kwargs` 被整体覆盖为 `{temperature: 0.99, ignore_eos: true}`；
> - 推理任务正常完成。

#### 实际测试日志
> 落盘 config（`out/I1/.../configs/*.py`）：
> ```python
> models=[
>     dict(abbr='vllm-api-general',
>         ...
>         generation_kwargs=dict(
>             ignore_eos=True,
>             temperature=0.99),
>         ...
>         model='Qwen',
>         ...)
> ]
> ```
> 任务输出（`logs/infer/vllm-api-general/synthetic.out` 尾部）：
> ```
> [INFO] Total data num: 10, per worker data num: [10]
> [INFO] Api infer task time elapsed: 4.60s
> [INFO] Task state is finish, exit loop
> ```

#### 备注
> 用例结果 **PASS**（`generation_kwargs` 覆盖生效且端到端推理成功）。

### 1.2 `--generation-kwargs` 非法 JSON 由 argparse 拒绝（I2）

#### 预置条件
> 见「测试环境与预置资源」。

#### 操作步骤
> ```shell
> ais_bench --models vllm_api_general --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ \
>   --generation-kwargs '{bad json' --work-dir test_outputs/api_model_overrides/out/I2
> ```

#### 期望结果
> - 非法 JSON 在参数解析期由 `argparse` 直接报错（退出码 2），不进入配置加载。

#### 实际测试日志
> ```
> ais_bench: error: argument --generation-kwargs: invalid loads value: '{bad json'
> ```

#### 备注
> 用例结果 **PASS**。JSON 解析失败由 argparse 兜底，无需模型侧处理。

### 1.3 覆盖值类型与范围校验（I3 request_rate / I4 retry / I5 host_port / I6 batch_size）

#### 预置条件
> 见「测试环境与预置资源」。覆盖后的值沿用 `_validate_model_cfg` 校验：`request_rate∈[0,64000]`、`retry∈[0,1000]`、`host_port∈(0,65536)`、`batch_size∈(0,100000]`。

#### 操作步骤
> ```shell
> # I3：request_rate 越界（-1）
> ais_bench --models vllm_api_general --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ --request-rate -1 \
>   --work-dir test_outputs/api_model_overrides/out/I3
> # I4：retry 越界（2000）      --retry 2000
> # I5：host_port 越界（70000） --host-port 70000
> # I6：batch_size 越界（0）    --batch-size 0
> ```

#### 期望结果
> - 越界值在 `build_model_from_cfg` 构建期被 `_validate_model_cfg` 拦截并报对应错误，模型构建失败、任务报错。

#### 实际测试日志
> I3 任务输出（`logs/infer/vllm-api-general/synthetic.out`）：
> ```
> [WARNING] Model config validation failed for VLLMCustomAPI: {'request_rate': 'request_rate must be a number in the range [0, 64000]'}
> ais_bench.benchmark.utils.logging.exceptions.AISBenchConfigError: [UTILS-CFG-002]model config validate failed. VLLMCustomAPI build failed with the following errors: {'request_rate': 'request_rate must be a number in the range [0, 64000]'}
> ```
> I4 对应 `retry must be an integer in the range [0, 1000]`；I5 对应 `host_port must be a valid port number in the range (0, 65536)`；I6 对应 `batch_size must be an integer in the range (0, 100000]`。

#### 备注
> 用例 I3/I4/I5/I6 结果 **PASS**。任务级失败在主日志体现为 `RUNNER-TASK-001 task failed ... code 1`，主进程退出码为 0（见环境备注）。

### 1.4 未指定参数默认 `None`、不覆盖（回归，E3）

#### 预置条件
> 构造含 `models/datasets/summarizer/infer` 的完整 `--config` 文件（`test_cfgs/e3_config.py`），模型 `model='cfg-model'`、`host_port=8080`、`url='http://0.0.0.0:8111/'` 等字段已在配置中预设。

#### 操作步骤
> ```shell
> ais_bench test_outputs/api_model_overrides/test_cfgs/e3_config.py -m infer \
>   --work-dir test_outputs/api_model_overrides/out/E3
> ```

#### 期望结果
> - 不指定任何 `api_model_args` 时，所有覆盖参数为 `None`，落盘 config 的模型字段与配置文件完全一致（不新增、不修改 key）；
> - 推理链路正常完成。

#### 实际测试日志
> 落盘 config（`out/E3/.../configs/*.py`）：
> ```python
> models=[
>     dict(abbr='e3-model',
>         ...
>         model='cfg-model',
>         host_ip='localhost',
>         host_port=8080,
>         url='http://0.0.0.0:8111/',
>         generation_kwargs=dict(ignore_eos=False, temperature=0.01),
>         ...)
> ]
> ```
> 任务输出：`[INFO] Task state is finish, exit loop`。

#### 备注
> 用例结果 **PASS**，与改造前行为一致（回归通过）。另经参数解析直接验证：未指定时 `path/model_name/request_rate/retry/api_key/host_ip/host_port/url/max_out_len/batch_size/trust_remote_code/generation_kwargs` 均为 `None`；`--no-trust-remote-code` 解析为 `False`；`--request-rate 3.5`→`float`、`--host-port 8111`→`int`、`--generation-kwargs '{"a":1}'`→`dict`。

---

## 2 业务场景测试

### 2.1 vLLM 系列：`--model-name` 写入 `model` 字段（A1-A6）

#### 预置条件
> 见「测试环境与预置资源」。`vllm_api_general`（completions）/`vllm_api_general_stream`（completions 流式）/`vllm_api_general_chat`（chat）/`vllm_api_stream_chat`（chat 流式）/`vllm_api_stream_chat_multiturn`（多轮）/`vllm_api_function_call_chat`（function call）共 6 个配置；`VLLMCustomAPI/VLLMCustomAPIChat.__init__` 签名接收 `model`。

#### 操作步骤
> ```shell
> # A1：设计文档原场景（含 --host-port 8000）
> ais_bench --models vllm_api_general --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ \
>   --model-name Qwen --host-port 8000 --work-dir test_outputs/api_model_overrides/out/A1
> # A2-A6：仅 --model-name Qwen，模型名分别换为
> #   vllm_api_general_stream / vllm_api_general_chat / vllm_api_stream_chat / vllm_api_stream_chat_multiturn / vllm_api_function_call_chat
> ```

#### 期望结果
> - 落盘 config：`model=Qwen`，且不新增 `model_name` 键；A1 同时 `host_port=8000`；
> - 覆盖后的模型经 `v1/completions`/`v1/chat/completions` 请求 8111 虚拟服务，推理任务完成。

#### 实际测试日志
> A1 落盘 config（`out/A1/.../configs/*.py`）：
> ```python
> models=[
>     dict(abbr='vllm-api-general',
>         ...
>         host_ip='localhost',
>         host_port=8000,
>         model='Qwen',
>         url='http://0.0.0.0:8111/',
>         ...)
> ]
> ```
> A1 任务输出：`[INFO] Using custom URL: [http://0.0.0.0:8111/] ... [INFO] Task state is finish, exit loop`。
> A2-A6 落盘 config 中均为 `model='Qwen'` 且无 `model_name`，任务均 `exit=0`、`Task state is finish`。

#### 备注
> 用例 A1-A6 结果 **PASS**。`vllm_api_old`（设计文档场景 A7）在本仓库版本中已不存在：`configs/models/vllm_api/vllm_api_old.py` 配置与 `VLLMCustomAPIOld` 类均缺失，`--models vllm_api_old` 报 `[UTILS-MATCH-001] Not matched patterns: vllm_api_old`；其「vllm 类型写入 `model`」语义已由 A1-A6 覆盖，故 A7 标注为**不适用（配置不可用）**。

### 2.2 Triton 系列：`--model-name` 写入 `model_name` 字段（B1-B2）

#### 预置条件
> 见「测试环境与预置资源」。`triton_api_general`、`triton_stream_api_general` 两个配置；`TritonCustomAPI.__init__` 签名接收 `model_name`。

#### 操作步骤
> ```shell
> ais_bench --models triton_api_general --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ \
>   --model-name Qwen --work-dir test_outputs/api_model_overrides/out/B1
> # B2：--models triton_stream_api_general
> ```

#### 期望结果
> - 落盘 config：`model_name=Qwen`，且不新增 `model` 键。

#### 实际测试日志
> B1 落盘 config（`out/B1/.../configs/*.py`）：
> ```python
> models=[
>     dict(abbr='triton-api-general',
>         ...
>         model_name='Qwen',
>         url='http://0.0.0.0:8111/',
>         ...)
> ]
> ```
> B1 任务日志：`[ERROR] [RUNNER-TASK-001]task failed ... failed reasons: {'NOT FOUND': 1}`（Triton 请求 URL 变为 `v2/models/Qwen/generate`）。

#### 备注
> 用例 B1-B2 结果 **PASS**（覆盖语义正确：`model_name=Qwen` 且无 `model`）。端到端推理未完成属于预期：8111 模拟服务的 Triton 路由模型名固定为 `qwen`（`flask_service.py` 中 `MODEL_NAME = "qwen"`），覆盖为 `Qwen` 后请求 `/v2/models/Qwen/generate` 返回 404——这恰好反向证明了 `--model-name` 覆盖真实驱动了 Triton 请求 URL；如需端到端跑通 Triton，应传 `--model-name qwen`。

### 2.3 MindIE：`--model-name` 告警且不配置（C1）

#### 预置条件
> 见「测试环境与预置资源」。`mindie_stream_api_general` 配置；`MindieStreamApi.__init__` 签名不接收 `model`/`model_name`。

#### 操作步骤
> ```shell
> ais_bench --models mindie_stream_api_general --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ \
>   --model-name Qwen --work-dir test_outputs/api_model_overrides/out/C1
> ```

#### 期望结果
> - 打印 `warning`：`--model-name` 被忽略；
> - 不新增 `model`/`model_name` 键，模型配置不改变；
> - 构建不报 `unexpected keyword`。

#### 实际测试日志
> 主日志：
> ```
> [WARNING] CLI --model-name=Qwen is ignored: model type MindieStreamApi accepts neither model nor model_name
> ```
> 落盘 config（`out/C1/.../configs/*.py`）无 `model`/`model_name` 键：
> ```python
> models=[
>     dict(abbr='mindie-stream-api',
>         ...
>         host_ip='localhost', host_port=8080, url='http://0.0.0.0:8111/',
>         ...)
> ]
> ```
> 任务输出：`[INFO] Task state is finish, exit loop`（MindIE `infer` 协议由 8111 模拟服务响应）。

#### 备注
> 用例结果 **PASS**。

### 2.4 TGI 系列：`--model-name` 告警且不配置（D1-D2）

#### 预置条件
> 见「测试环境与预置资源」。`tgi_api_general`、`tgi_stream_api_general` 两个配置；`TGICustomAPI.__init__` 签名不接收 `model`/`model_name`。

#### 操作步骤
> ```shell
> ais_bench --models tgi_api_general --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ \
>   --model-name Qwen --work-dir test_outputs/api_model_overrides/out/D1
> # D2：--models tgi_stream_api_general
> ```

#### 期望结果
> - 打印 `warning`：`--model-name` 被忽略；
> - 不新增 `model`/`model_name` 键；
> - 构建不报 `unexpected keyword`。

#### 实际测试日志
> D1 主日志：
> ```
> [WARNING] CLI --model-name=Qwen is ignored: model type TGICustomAPI accepts neither model nor model_name
> ```
> D1 落盘 config 无 `model`/`model_name` 键；任务输出 `Task state is finish, exit loop`，预测结果文件 10 条（TGI `generate` 协议由 8111 模拟服务响应）。

#### 备注
> 用例 D1-D2 结果 **PASS**。

### 2.5 其它通用参数覆盖（E1）

#### 预置条件
> 见「测试环境与预置资源」。使用 `vllm_api_general`，以 `--host-ip/--host-port` 指向 8111 虚拟服务。

#### 操作步骤
> ```shell
> ais_bench --models vllm_api_general --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ \
>   --request-rate 5 --retry 3 --api-key sk-test-123 --host-ip 0.0.0.0 --host-port 8111 \
>   --max-out-len 256 --batch-size 2 --trust-remote-code \
>   --generation-kwargs '{"temperature": 0.9, "top_p": 0.8}' \
>   --work-dir test_outputs/api_model_overrides/out/E1
> ```

#### 期望结果
> - 除 `model` 外的 9 个通用参数：CLI 显式提供且键存在于配置时全部覆盖生效；`trust_remote_code` 由 `BooleanOptionalAction` 置为 `True`；`generation_kwargs` 整体替换；
> - 未指定的 `model` 字段保持配置文件原值（`''`）。

#### 实际测试日志
> 落盘 config（`out/E1/.../configs/*.py`）：
> ```python
> models=[
>     dict(abbr='vllm-api-general',
>         api_key='sk-test-123',
>         batch_size=2,
>         generation_kwargs=dict(temperature=0.9, top_p=0.8),
>         host_ip='0.0.0.0',
>         host_port=8111,
>         max_out_len=256,
>         model='',
>         request_rate=5.0,
>         retry=3,
>         trust_remote_code=True,
>         url='',
>         ...)
> ]
> ```
> 任务输出：`Task state is finish, exit loop`（经 `v1/completions` 请求 8111 虚拟服务，`exit=0`）。

#### 备注
> 用例结果 **PASS**。覆盖值经 `--request-rate 5` 解析为 `5.0`（float）写入。

### 2.6 `--config` 入口生效（E2）

#### 预置条件
> 构造含 `models/datasets/summarizer/infer` 的完整配置 `test_cfgs/e2_config.py`，模型 `model='cfg-model'`、`url='http://cfg.example.com/'`（预设值）。

#### 操作步骤
> ```shell
> ais_bench test_outputs/api_model_overrides/test_cfgs/e2_config.py -m infer \
>   --url http://0.0.0.0:8111/ --work-dir test_outputs/api_model_overrides/out/E2
> ```

#### 期望结果
> - `--config` 入口下 `_get_config_from_arg` 的 `--config` 分支对 `config['models']` 执行覆盖：`url` 被 CLI 值覆盖；
> - 未显式指定的 `model` 保持配置文件值 `cfg-model`。

#### 实际测试日志
> 落盘 config（`out/E2/.../configs/*.py`）：
> ```python
> models=[
>     dict(abbr='e2-model',
>         ...
>         model='cfg-model',
>         url='http://0.0.0.0:8111/',
>         ...)
> ]
> ```
> 任务输出：`Task state is finish, exit loop`（`exit=0`）。

#### 备注
> 用例结果 **PASS**。两条配置入口（`--config` 与 `--models/--datasets`）行为一致。

### 2.7 回归：不指定任何覆盖参数（E3）

#### 预置条件
> 同 1.4（E3 用例）。

#### 操作步骤
> 同 1.4。

#### 期望结果
> 落盘 config 的模型字段与配置文件完全一致，行为与改造前相同。

#### 实际测试日志
> 同 1.4（`model='cfg-model'`、`host_port=8080`、`url='http://0.0.0.0:8111/'`、`generation_kwargs={ignore_eos:False, temperature:0.01}`），任务 `exit=0`。

#### 备注
> 用例结果 **PASS**（回归通过）。

---

## 3 异常场景测试

### 3.1 `--model-name` 作用于不接收模型名的类型（MindIE/TGI）不报 `unexpected keyword`

#### 预置条件
> 见「测试环境与预置资源」。覆盖逻辑按 `type.__init__` 签名判断，`MindieStreamApi`/`TGICustomAPI` 均不接收 `model`/`model_name`。

#### 操作步骤
> ```shell
> ais_bench --models mindie_stream_api_general --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ \
>   --model-name Qwen --work-dir test_outputs/api_model_overrides/out/C1
> # D1/D2 同理（tgi_api_general / tgi_stream_api_general）
> ```

#### 期望结果
> - 打印 `warning` 且不向模型 dict 注入 `model`/`model_name` 多余键；
> - 构建阶段不出现 `unexpected keyword` 类型错误。

#### 实际测试日志
> ```
> [WARNING] CLI --model-name=Qwen is ignored: model type MindieStreamApi accepts neither model nor model_name
> [WARNING] CLI --model-name=Qwen is ignored: model type TGICustomAPI accepts neither model nor model_name
> ```
> 落盘 config 无 `model`/`model_name` 键；任务日志中无 `unexpected keyword`。

#### 备注
> 用例结果 **PASS**（C1/D1/D2）。

### 3.2 命令行传入字段在配置中不存在时静默不新增

#### 预置条件
> `mindie_stream_api_general` 模型配置不含 `api_key` 字段。

#### 操作步骤
> ```shell
> ais_bench --models mindie_stream_api_general --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ \
>   --api-key sk-extra --work-dir test_outputs/api_model_overrides/out/X2
> ```

#### 期望结果
> - `api_key` 因不存在于模型配置而被静默跳过，不新增键；
> - 构建不受影响，不报 `unexpected keyword`。

#### 实际测试日志
> 落盘 config 无 `api_key` 键（`dict(abbr='mindie-stream-api', ...)` 中无 `api_key`）；任务日志中无 `unexpected keyword`。

#### 备注
> 用例结果 **PASS**。该机制保障了对不支持某字段的模型类的向后兼容。

### 3.3 `vllm_api_old` 配置（设计文档场景 A7）—— 当前仓库不可用

#### 预置条件
> 本仓库版本中 `configs/models/vllm_api/vllm_api_old.py` 与模型类 `VLLMCustomAPIOld` 均已不存在（仅历史样例 `ais_bench/configs/api_examples/infer_vllm_api_old.py` 引用了已删除的类）。

#### 操作步骤
> ```shell
> ais_bench --models vllm_api_old --datasets synthetic_gen_string --summarizer example -m infer \
>   --path /data/zhanggaohua/models/Qwen3-32B/ --url http://0.0.0.0:8111/ \
>   --model-name Qwen --work-dir test_outputs/api_model_overrides/out/A7
> ```

#### 期望结果
> - 配置匹配失败并给出明确报错（符合预期，因配置不存在）。

#### 实际测试日志
> ```
> ais_bench.benchmark.utils.logging.exceptions.FileMatchError: [UTILS-MATCH-001]match config file failed.
> +------------------------+
> | Not matched patterns   |
> |------------------------|
> | vllm_api_old           |
> +------------------------+
> ```

#### 备注
> 场景 A7 标注为**不适用（配置不可用）**。其核心语义「vllm 类型将 `--model-name` 写入 `model` 字段」已由 A1-A6 完整覆盖验证，不影响特性验收。

---

## 测试结论

| 类别 | 用例（对应 runner 编号） | 结果 |
|--|--|--|
| 接口测试 | I1 合法 JSON 覆盖 / I2 非法 JSON 拒绝 / I3 request_rate 越界 / I4 retry 越界 / I5 host_port 越界 / I6 batch_size 越界 | 6/6 PASS |
| 业务场景测试 | A1-A6 vLLM `model` 写入 / B1-B2 Triton `model_name` 写入 / C1 MindIE warning / D1-D2 TGI warning / E1 其它通用参数 / E2 `--config` 入口 / E3 回归（含 1.4 默认 None 回归） | 14/14 PASS |
| 异常场景测试 | 3.1 不接收模型名类型 warning 且无 unexpected keyword（C1/D1/D2） / 3.2 缺失字段静默不新增（X2） | 2/2 PASS |
| 附注 | A7 `vllm_api_old` | 不适用（配置/类在当前仓库版本已删除） |

**总体结论**：命令行 `api_model_args` 覆盖 API 模型通用参数特性在接口解析、模型名按 type 解析（`model`/`model_name`）、仅覆盖已存在字段、两条配置入口行为一致、值校验复用等方面均符合设计文档预期，全部可执行用例通过（21/21，另有现有 UT 81 用例全部通过）。相关执行日志与落盘配置见 `test_outputs/api_model_overrides/`。
