## 依赖核查结果

### 核查方法
对 `/home/ais_bench_ci/yh_dev/benchmark/ais_bench` 目录下所有 `.py` 文件，逐项搜索 `runtime.txt` 中声明的 52 个依赖的 import 语句（含 `import X`、`from X`、动态 import 字符串引用）。

### 冗余依赖清单（18 个）

以下依赖在 `ais_bench` 代码中**既无 import 语句也无有效引用**：

| # | 包名 (runtime.txt) | 预期 import 名 | 备注 |
|---|---|---|---|
| 1 | `accelerate` | `accelerate` | 唯一命中是注释中的动词"accelerate"，非包引用 |
| 2 | `cpm_kernels` | `cpm_kernels` | 仅在测试 conftest.py 中被 mock，主代码无引用 |
| 3 | `gradio-client` | `gradio_client` | 仅在测试 conftest.py 中被 mock |
| 4 | `h5py` | `h5py` | 完全无引用 |
| 5 | `httpx` | `httpx` | 仅在测试 conftest.py 中被 mock |
| 6 | `immutabledict` | `immutabledict` | 仅在测试 conftest.py 中被 mock |
| 7 | `importlib-metadata` | `importlib_metadata` | 代码使用的是标准库 `importlib.metadata`（[registry.py:2](file:///home/ais_bench_ci/yh_dev/benchmark/ais_bench/benchmark/registry.py#L2)），非第三方包 |
| 8 | `json5` | `json5` | 完全无引用 |
| 9 | `prettytable` | `prettytable` | 完全无引用 |
| 10 | `protobuf` | `google.protobuf` | 仅 detectron2 第三方代码注释中提及 |
| 11 | `rank_bm25==0.2.2` | `rank_bm25` | 完全无引用 |
| 12 | `retrying` | `retrying` | 完全无引用 |
| 13 | `seaborn` | `seaborn` | 仅在 [cibench.py](file:///home/ais_bench_ci/yh_dev/benchmark/ais_bench/benchmark/configs/summarizers/groups/cibench.py) 中作为**数据集类别标签字符串**出现，非实际 import（但 CIBench 数据集评估时可能需运行模型生成的 seaborn 代码，业务上可选保留）|
| 14 | `timeout_decorator` | `timeout_decorator` | 完全无引用 |
| 15 | `tokenizers` | `tokenizers` | 代码无 import；`tokenizers` 字符串命中均为 nltk 数据路径或注释，与 HuggingFace `tokenizers` 包无关（transformers 会传递依赖它）|
| 16 | `tree-sitter==0.21.3` | `tree_sitter` | 完全无引用 |
| 17 | `tree_sitter_languages>=1.10.2` | `tree_sitter_languages` | 完全无引用 |
| 18 | `typer` | `typer` | 完全无引用 |

### 间接证据：测试 conftest 中的 mock 列表

[tests/UT/tasks/oneig/conftest.py:254](file:///home/ais_bench_ci/yh_dev/benchmark/tests/UT/tasks/oneig/conftest.py#L254) 和 [tests/UT/tasks/swebp_pro/conftest.py:159-178](file:///home/ais_bench_ci/yh_dev/benchmark/tests/UT/tasks/swebp_pro/conftest.py#L159-178) 中 mock 了 `accelerate`、`cpm_kernels`、`gradio_client`、`httpx`、`immutabledict` 等模块，但这些 mock 是为了通过 UT——也就是说**主代码不直接 import，但这些包可能被某些被 mock 的下游依赖间接需要**（例如 vllm/hf 加载模型时动态 import）。

### 建议

**可安全移除（13 个，主代码及测试均无实际依赖）**：
- `cpm_kernels`、`h5py`、`json5`、`prettytable`、`rank_bm25`、`retrying`、`timeout_decorator`、`tree-sitter`、`tree_sitter_languages`、`typer`、`importlib-metadata`、`protobuf`、`tokenizers`

**建议保留（被测试 mock 暗示可能被下游间接使用）**：
- `accelerate`、`gradio-client`、`httpx`、`immutabledict` —— 这些在 swebench/oneig 任务运行时可能被外部 agent/sandbox 间接调用，建议先确认 swebench_pro 和 oneig 数据集的实际运行流程后再决定

**业务上建议保留**：
- `seaborn` —— CIBench 数据集评估模型生成 seaborn 代码的能力时，可能需要实际执行生成的代码

### 实际被使用的依赖（34 个）
absl-py、datasets、einops、evaluate、func_timeout、fuzzywuzzy、jieba、jsonlines、mmengine-lite、nltk、numpy、openai、opencv-python-headless、orjson、pandas、Pillow、plotly、pyext、python-Levenshtein、rapidfuzz、requests、rich、rouge、rouge_chinese、rouge_score、sacrebleu、scikit_learn、scipy、tabulate、tiktoken、torch、tqdm、transformers、janus

这些依赖在 `ais_bench` 代码中均有明确的 import 语句，是真实使用的。