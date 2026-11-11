
| 项目 | 内容 |
|---|---|
| 验证目的 | 核验 AISBench 使用 Harbor 跑出的 NL2RepoBench 得分，与 NL2RepoBench 官方评测方法（OpenHands 0.56 原生 harness）的复现得分是否一致 |
| 被测模型 | DeepSeek-Flash 官方 API（`https://api.deepseek.com`，litellm 模型名 `openai/deepseek-flash`） |
| AISBench 结果 | `/home/yanhe/yh_dev/benchmark/outputs/default/20261110_142210`（2026-11-10 14:22 ~ 20:37） |
| 官方方法复现结果 | `/home/yanhe/test_nl2repo`（主评测 + 网络修复后重试 best-of 合并，2026-11-06 ~ 11-10） |
| 验证结论 | **官方聚合指标（macro）差异 0.04 个百分点，微平均差异 0.62 个百分点，均在 1% 误差范围内** |
| 报告日期 | 2026-11-11 |

---
## 原始测试结果
AISBench：
<img width="1275" height="661" alt="image" src="https://github.com/user-attachments/assets/1d2b7cba-0d6b-44fe-b5fe-06f57a7a0b38" />
Nl2repobench官方：
<img width="1113" height="361" alt="img_v3_0217b_ad9439a9-a193-4351-8e74-e20f05aa6fag" src="https://github.com/user-attachments/assets/845d3b92-f97b-45ae-abfc-61fc8996c280" />



## 一、结论摘要

### 1.1 核心结论

按 NL2RepoBench 官方指标定义（104 个任务逐任务通过率上限 1.0 后取宏平均，失败/异常任务计 0），两套评测链路的得分如下：

| 指标 | AISBench（Harbor） | 官方方法复现 | 绝对差 | 1% 阈值 | 是否通过 |
|---|---:|---:|---:|---:|---|
| **Average test pass rate（macro）** | **85.37%** | **85.32%** | **0.04 pp** | ≤ 1 pp | ✅ 通过 |
| 微平均（相同 101 个任务 / 24,572 个用例） | 85.87% | 85.26% | 0.62 pp | ≤ 1 pp | ✅ 通过 |
| 逐任务用例总数（101 个共同任务） | 24,572 | 24,572 | 0（101/101 完全一致） | — | ✅ 一致 |

### 1.2 支撑证据

1. **评测口径一致**：两侧使用同一批 104 个任务、同一套官方评测镜像（`ghcr.io/multimodal-art-projection/nl2repobench/<task>:1.0`）、同一测试命令（`pytest --continue-on-collection-errors tests`）、同一判分公式（`min(passed / test_case_count, 1)`）；101 个可比任务的 `test_case_count` **逐任务完全相等**，合计 24,572 个用例，无一处差异。
2. **聚合得分一致**：AISBench 官方汇总 `avg_score = 0.8537`，官方方法复现 macro = `0.8532`，差值 0.04 pp。
3. **逐任务分布一致**：101 个共同任务中，38 个任务两侧同时满分；逐任务差值中位数为 **0.00 pp**，62% 的任务差值在 ±1 pp 内，72% 在 ±5 pp 内。
4. **无系统性偏差**：逐任务配对差（AISBench − 官方方法）均值 +2.76 pp，95% 置信区间 [−3.45, +8.96] pp，包含 0；偏差方向两侧均有（AISBench 更高 25 个任务、我方更高 13 个任务、其余 63 个基本持平），符合单次 agent 运行的随机波动特征。

> 结论限定：上述"1% 以内"是对**官方聚合指标**成立的；单任务层面因 agent 采样随机性存在较大波动（详见第五节），不宜按单任务分数逐一对齐。

---

## 二、两套评测链路对照

| 维度 | NL2RepoBench 官方方法（本次复现） | AISBench（Harbor） |
|---|---|---|
| 编排框架 | 官方 `main.py` + `openhands_app.start_openhands` + `post_processor` | AISBench `HarborRunner` + `HarborAgentTask`，底层 Harbor trial |
| Agent | OpenHands 0.56（`docker.all-hands.dev/all-hands-ai/openhands:0.56`） | OpenHands（`/home/yanhe/yh_dev/harbor/agent-deps/openhands`） |
| Runtime | OpenHands runtime `0.56-nikolaik` | Harbor 通用 Python/Node sandbox |
| 模型参数 | `openai/deepseek-flash`，`temperature` 官方默认 | `openai/deepseek-flash`，`temperature=1.0`，`reasoning_effort=max` |
| 任务数 | 104 | 104 |
| 评测镜像 | `ghcr.io/multimodal-art-projection/nl2repobench/<task>:1.0` | 同一镜像（每个任务 `tests/Dockerfile` 的 `FROM`） |
| 判分命令 | `pytest --continue-on-collection-errors <test_files>` | 同左（`tests/config.json` 的 `test_commands`） |
| 判分公式 | `passed / test_case_count`，上限 1.0 | `min(passed / test_case_count, 1)`（`tests/test.sh`） |
| 判分容器网络 | 直连（部分任务因无代理出现依赖下载失败） | 代理 `127.0.0.1:8899`（agent 与 verifier 均注入） |
| 并发 | 主评测 40、重试 5 | 16 |
| 尝试次数 | 1 次主评测 + 对 40 个网络异常任务重试，按任务取最优（best-of） | 1 次（`n_attempts=1`，失败不重试） |
| verifier 超时 | 官方默认（无 900s 强制上限） | 900s（`task.toml` 的 `verifier.timeout_sec`） |
| 运行窗口 | 2026-11-06 09:59 ~ 11-10 14:31 | 2026-11-10 14:22 ~ 20:37 |

---

## 三、评测口径一致性核验

### 3.1 任务集与用例数

- AISBench：`details/result.json` 中 `n_total_trials = 104`，与官方任务表一致；AISBench 侧任务名为 `more-Itertools`，官方目录为 `more-itertools`，仅大小写差异，已按同一任务对齐。
- 用例总数：对 101 个成功判分的任务，逐任务比对 `test_case_count`，**101/101 完全一致**，两侧合计均为 24,572 个用例。
- 差异来源仅为 3 个 verifier 超时任务（`mootdx` 92、`pytorch-grad-cam` 178、`stable-baselines3` 798，合计 1,068 个用例），这 3 个任务在官方口径下计 0 分，见 5.3。

### 3.2 判分公式

AISBench 的 verifier 脚本与官方 `post_processor.py` 等价：

```text
# AISBench: /home/yanhe/yh_dev/datasets/nl2repobench/<task>/tests/test.sh
# 5) parse pytest pass/fail/error counts and compute reward
total = int(cfg["test_case_count"])
rate  = min(passed / total, 1) if total > 0 else 0
print("passed=%d failed=%d errors=%d total=%d reward=%s" % (...))
```

官方 `post_processor.post_process_task` 同样从 pytest 输出解析 passed，并以 `test_case_count` 为分母、上限 1.0。两者对 `pytest` 的调用参数、workspace 合并方式（参考仓库 + agent 产物覆盖、删除 agent 自写 tests）也一致。

### 3.3 汇总口径

- AISBench 汇总：`summary/summary_20261110_185138.csv` 中 `avg_score = 0.8537`，`correct=53, wrong=48, exception=3`；`details/result.json` 中 `n_trials=101, n_errors=3, metrics.mean=0.853654`。其宏平均把 3 个异常任务按 0 分计入 104 个任务，即 `0.8790 × 101/104 = 0.8537`，与官方"全部任务计入"一致。
- 官方方法复现：`merged_summary.json` 中 `macro = 0.853228`，同样按 104 个任务、失败计 0 计算。

---

## 四、总体得分对比

| 统计口径 | AISBench | 官方方法复现 | 差值 | 说明 |
|---|---:|---:|---:|---|
| 宏平均（104 任务，异常计 0） | 85.37% | 85.32% | **+0.04 pp** | 官方指标定义，主结论 |
| 宏平均（仅 101 个成功判分任务） | 87.90% | 85.14% | +2.76 pp | 剔除 AISBench 的 3 个 verifier 超时任务后重算 |
| 微平均（101 个共同任务，24,572 用例） | 85.87%（21,101） | 85.26%（20,949） | **+0.62 pp** | 用例级口径 |
| 满分任务数 | 53 | 48 | +5 | 见 5.2 |
| 0 分任务数 | 8 | 7 | +1 | 见 5.3 |

**结论**：在与官方完全一致的宏平均口径下，两套链路相差 0.04 pp；在完全相同的 24,572 个用例上做微平均，相差 0.62 pp。两项均在 1% 以内。

---

## 五、逐任务一致性分析

### 5.1 总体分布

以 101 个共同任务为样本，令 `d = AISBench − 官方方法`（单位 pp）：

| 统计量 | 数值 |
|---|---:|
| 逐任务差值中位数 | 0.00 pp |
| 平均绝对差 | 13.89 pp |
| 配对差均值（符号） | +2.76 pp |
| 配对差标准差 | 31.83 pp |
| 配对差 95% 置信区间 | [−3.45, +8.96] pp（包含 0） |
| Pearson 相关系数 | 0.444 |
| 差值 ≤ ±1 pp 的任务 | 62 / 101（61.4%） |
| 差值 ≤ ±2 pp 的任务 | 65 / 101（64.4%） |
| 差值 ≤ ±5 pp 的任务 | 72 / 101（71.3%） |
| AISBench 更高（>1 pp） | 25 个 |
| 官方方法更高（>1 pp） | 13 个 |
| 两侧同时满分 | 38 个 |

中位差为 0、配对差置信区间跨 0，说明两套评测**不存在方向性系统偏差**；平均绝对差较大（13.89 pp）反映的是 agent 单次运行的采样方差，而非评测方法差异。

### 5.2 单侧波动示例

| 任务 | 官方方法 | AISBench | 差值 | AISBench 侧原因（verifier 日志） |
|---|---:|---:|---:|---|
| `asteval` | 100.00% | 0.00% | −100.00 | 测试镜像内 2 个测试文件 collection error（agent 产物导入失败） |
| `trimming` | 100.00% | 0.00% | −100.00 | `ModuleNotFoundError: pytest_readme`（agent 未声明测试依赖） |
| `frontmatter` | 98.18% | 0.00% | −98.18 | `collected 0 items`，测试无法收集 |
| `unittest-parametrize` | 96.15% | 0.00% | −96.15 | `collected 0 items`，用例未被收集（agent 产物结构不符） |
| `wifiphisher` | 0.00% | 100.00% | +100.00 | 官方侧因缺 hostapd/无线网卡依赖失败，AISBench 侧该次运行实现完整 |
| `binaryalert` | 0.00% | 98.70% | +98.70 | 官方侧缺 AWS 凭证/CLI 失败，AISBench 侧通过 |
| `tsfresh` | 3.15% | 100.00% | +96.85 | 官方侧该次实现不完整（317 用例仅 10 通过），AISBench 侧完整实现 |
| `arxiv-mcp-server` | 0.00% | 78.26% | +78.26 | 官方侧 `setup.py` 结构问题，AISBench 侧部分通过 |

两侧都出现"同一任务一次成功、一次失败"的情况，且方向对称，属于 agent 轨迹随机性；这也解释了为什么逐任务相关系数只有 0.444 而聚合指标高度一致。

### 5.3 AISBench 的 3 个异常任务

| 任务 | 用例数 | 异常 | 影响 |
|---|---:|---|---|
| `mootdx` | 92 | `VerifierTimeoutError`（900s） | 计 0 分 |
| `pytorch-grad-cam` | 178 | `VerifierTimeoutError`（900s） | 计 0 分 |
| `stable-baselines3` | 798 | `VerifierTimeoutError`（900s） | 计 0 分 |

这 3 个任务的 pytest 用例量/耗时超过 Harbor 的 900 秒 verifier 上限；官方 harness 未设该上限，`stable-baselines3` 本次为 798/798。按官方"异常计 0"口径，它们仍是 0 分，因此不破坏聚合口径的可比性；但它解释了 5.1 中"仅 101 个成功判分任务"重算时 AISBench 分数会上升到 87.90% 的原因。

---

## 六、差异归因

| 因素 | 影响方向 | 量化/说明 |
|---|---|---|
| Agent 采样随机性 | 双向，主导单任务波动 | 同一模型 temperature=1.0 两次运行，单任务平均绝对差 13.89 pp；配对差 95% CI 跨 0 |
| 重试 best-of 合并（官方方法侧） | 抬升官方方法得分 | 40 个网络异常任务重试后按任务取最优，宏平均由 71.01% → 85.32% |
| 代理注入（AISBench 侧） | 抬升 AISBench 得分 | agent 与 verifier 均走 `127.0.0.1:8899`，避免了官方首轮评测中的依赖下载超时 |
| Harbor verifier 900s 超时 | 压低 AISBench 得分 | 3 个任务计 0，占 104 个任务的 2.88% |
| 并发度差异（40/5 vs 16） | 双向，间接 | 主要影响耗时与资源竞争，不改变判分逻辑 |

上述因素在聚合层面相互抵消：AISBench 因代理完整而少损失网络分，官方方法因 best-of 重试而补回网络分；AISBench 因 900s 超时损失 3 个任务，官方方法则保留其满分。最终两侧宏平均落在 85.3% 附近。

---

## 七、验证结论

1. **评测方法等价**：AISBench（Harbor）与 NL2RepoBench 官方 harness 在任务集、评测镜像、测试命令、用例总数与判分公式上逐项一致，属于同一评测方法的两种实现。
2. **得分在 1% 误差范围内**：
   - 官方宏平均口径：AISBench **85.37%** vs 官方方法 **85.32%**，差 **0.04 pp**；
   - 相同 101 任务微平均口径：AISBench **85.87%** vs 官方方法 **85.26%**，差 **0.62 pp**。
3. **无系统性偏差**：逐任务配对差中位数 0.00 pp、95% CI 包含 0；单任务波动来自 agent 采样随机性，以及两侧网络/超时策略不同，不构成评测口径差异。
4. **使用建议**：对外汇报以官方宏平均（85.3%）为准；需要单任务结论时，应多次运行取平均/最优，并统一 verifier 超时（建议与官方一致，取消 900s 上限或对 `stable-baselines3` 等大用例任务单独放宽）。

---

## 八、附录 A：101 个共同任务逐任务对照

| # | 任务 | 官方方法 | AISBench | 差值 (pp) | 备注 |
|---:|---|---:|---:|---:|---|
| 1 | `asteval` | 100.00% | 0.00% | -100.00 | 官方方法更高 |
| 2 | `autojump` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 3 | `bleach` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 4 | `boltons` | 100.00% | 99.53% | -0.47 | 基本一致 |
| 5 | `coverage_shield` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 6 | `dbutils` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 7 | `decouple` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 8 | `emoji` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 9 | `fastapi-users` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 10 | `ftfy` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 11 | `funcy` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 12 | `fuzzywuzzy` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 13 | `google-images-download` | 100.00% | 93.33% | -6.67 | 官方方法更高 |
| 14 | `humanize` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 15 | `icecream` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 16 | `ipytest` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 17 | `jinja` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 18 | `jsonlines` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 19 | `markdownify` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 20 | `markupsafe` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 21 | `math-verify` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 22 | `mechanicalsoup` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 23 | `more-itertools` | 100.00% | 99.56% | -0.44 | 基本一致 |
| 24 | `paillier` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 25 | `parse` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 26 | `pathlib2` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 27 | `pdfplumber-stable` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 28 | `plac` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 29 | `pss` | 100.00% | 95.65% | -4.35 | 官方方法更高 |
| 30 | `pyperclip` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 31 | `pytestify` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 32 | `python-fsutil` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 33 | `python-jose` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 34 | `python-pathspec` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 35 | `python-patterns` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 36 | `pythonprojecttemplate` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 37 | `pytz` | 100.00% | 98.30% | -1.70 | 官方方法更高 |
| 38 | `requests-html` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 39 | `retrying` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 40 | `schedule-master` | 100.00% | 45.68% | -54.32 | 官方方法更高 |
| 41 | `six` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 42 | `sklearn` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 43 | `sqlparse` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 44 | `trimming` | 100.00% | 0.00% | -100.00 | 官方方法更高 |
| 45 | `wsgidav` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 46 | `ydata-profiling` | 100.00% | 100.00% | +0.00 | 两侧满分 |
| 47 | `autopep8` | 99.82% | 99.82% | +0.00 | 基本一致 |
| 48 | `typing_extensions` | 99.81% | 99.81% | +0.00 | 基本一致 |
| 49 | `dictdatabase` | 99.66% | 50.51% | -49.15 | 官方方法更高 |
| 50 | `cerberus` | 99.60% | 99.60% | -0.00 | 基本一致 |
| 51 | `pytest-cov` | 99.46% | 99.46% | -0.00 | 基本一致 |
| 52 | `voluptuous` | 99.34% | 99.34% | +0.00 | 基本一致 |
| 53 | `freezegun` | 99.25% | 99.25% | -0.00 | 基本一致 |
| 54 | `tinydb` | 99.02% | 99.02% | -0.00 | 基本一致 |
| 55 | `cookiecutter` | 98.95% | 68.50% | -30.45 | 官方方法更高 |
| 56 | `docopt-ng` | 98.86% | 100.00% | +1.14 | AISBench 更高 |
| 57 | `tablib` | 98.84% | 98.84% | -0.00 | 基本一致 |
| 58 | `xlrd` | 98.81% | 100.00% | +1.19 | AISBench 更高 |
| 59 | `deepdiff` | 98.76% | 99.59% | +0.83 | 基本一致 |
| 60 | `pypinyin` | 98.76% | 98.76% | -0.00 | 基本一致 |
| 61 | `pyquery` | 98.65% | 94.59% | -4.06 | 官方方法更高 |
| 62 | `deslib` | 98.50% | 98.68% | +0.18 | 基本一致 |
| 63 | `unidecode` | 98.46% | 98.46% | +0.00 | 基本一致 |
| 64 | `pyjwt` | 98.33% | 98.33% | -0.00 | 基本一致 |
| 65 | `schema` | 98.31% | 93.22% | -5.09 | 官方方法更高 |
| 66 | `frontmatter` | 98.18% | 0.00% | -98.18 | 官方方法更高 |
| 67 | `tqdm` | 97.84% | 97.12% | -0.72 | 基本一致 |
| 68 | `flasky` | 97.06% | 94.12% | -2.94 | 官方方法更高 |
| 69 | `structlog` | 96.86% | 96.01% | -0.85 | 基本一致 |
| 70 | `tenacity` | 96.77% | 100.00% | +3.23 | AISBench 更高 |
| 71 | `aiofiles` | 96.21% | 99.05% | +2.84 | AISBench 更高 |
| 72 | `unittest-parametrize` | 96.15% | 0.00% | -96.15 | 官方方法更高 |
| 73 | `sortedcontainers` | 95.61% | 100.00% | +4.39 | AISBench 更高 |
| 74 | `rich-click` | 94.48% | 94.48% | +0.00 | 基本一致 |
| 75 | `pylama` | 94.12% | 94.12% | -0.00 | 基本一致 |
| 76 | `gitingest` | 92.48% | 97.74% | +5.26 | AISBench 更高 |
| 77 | `databases` | 92.21% | 92.21% | -0.00 | 基本一致 |
| 78 | `pysondb-v2` | 90.62% | 100.00% | +9.38 | AISBench 更高 |
| 79 | `flask-restful` | 90.33% | 98.62% | +8.29 | AISBench 更高 |
| 80 | `pandarallel` | 88.94% | 100.00% | +11.06 | AISBench 更高 |
| 81 | `stamina` | 88.37% | 100.00% | +11.63 | AISBench 更高 |
| 82 | `python-slugify` | 86.59% | 100.00% | +13.41 | AISBench 更高 |
| 83 | `justext` | 85.25% | 100.00% | +14.75 | AISBench 更高 |
| 84 | `python-dotenv` | 77.51% | 87.56% | +10.05 | AISBench 更高 |
| 85 | `cachier` | 73.33% | 100.00% | +26.67 | AISBench 更高 |
| 86 | `uiautomator` | 67.33% | 98.02% | +30.69 | AISBench 更高 |
| 87 | `box` | 48.98% | 99.32% | +50.34 | AISBench 更高 |
| 88 | `autorccar` | 46.15% | 92.31% | +46.16 | AISBench 更高 |
| 89 | `records` | 38.71% | 100.00% | +61.29 | AISBench 更高 |
| 90 | `verifiers` | 28.65% | 30.99% | +2.34 | AISBench 更高 |
| 91 | `arguably` | 28.57% | 100.00% | +71.43 | AISBench 更高 |
| 92 | `cherry` | 26.47% | 100.00% | +73.53 | AISBench 更高 |
| 93 | `tsfresh` | 3.15% | 100.00% | +96.85 | AISBench 更高 |
| 94 | `python-pytest-cases` | 1.53% | 1.53% | +0.00 | 基本一致 |
| 95 | `arxiv-mcp-server` | 0.00% | 78.26% | +78.26 | AISBench 更高 |
| 96 | `binaryalert` | 0.00% | 98.70% | +98.70 | AISBench 更高 |
| 97 | `boto` | 0.00% | 0.00% | +0.00 | 基本一致 |
| 98 | `graphneuralnetwork` | 0.00% | 0.00% | +0.00 | 基本一致 |
| 99 | `pyautogui` | 0.00% | 0.00% | +0.00 | 基本一致 |
| 100 | `synthetic` | 0.00% | 0.00% | +0.00 | 基本一致 |
| 101 | `wifiphisher` | 0.00% | 100.00% | +100.00 | AISBench 更高 |
| 102 | `pytorch-grad-cam` | 100.00% | —（verifier 超时计 0） | — | 仅 AISBench 异常 |
| 103 | `stable-baselines3` | 100.00% | —（verifier 超时计 0） | — | 仅 AISBench 异常 |
| 104 | `mootdx` | 73.91% | —（verifier 超时计 0） | — | 仅 AISBench 异常 |

> 共 101 个共同任务 + 3 个 AISBench verifier 超时任务；差值 = AISBench − 官方方法，单位百分点。


## 九、附录 B：数据来源与复算方法

| 数据 | 路径 |
|---|---|
| AISBench 汇总 | `/home/yanhe/yh_dev/benchmark/outputs/default/20261110_142210/summary/summary_20261110_185138.csv` |
| AISBench 逐任务奖励 | `.../results/openhands/harbor_nl2repobench/details/result.json`（`stats.evals.*.reward_stats.reward`） |
| AISBench 逐任务 verifier 输出 | `.../details/<task>__<id>/verifier/{reward.json,test-stdout.txt}` |
| AISBench 运行配置 | `.../configs/20261110_185138_3972175.py`（`n_concurrent_trials=16`、`n_attempts=1`、代理与模型参数） |
| 官方方法复现逐任务得分 | `/home/yanhe/test_nl2repo/merged_per_task.csv`、`merged_summary.json` |
| 官方方法复现报告 | `/home/yanhe/test_nl2repo/NL2RepoBench_DeepSeek-Flash_复现报告.md` |

复算方法：

1. 从 AISBench `reward_stats.reward` 展开 `{reward: [trial_name,...]}`，按 `trial_name` 前缀得到任务名，并将 `more-Itertools` 映射为 `more-itertools`；
2. 从 `merged_per_task.csv` 读取官方方法复现的 `pass_rate`（百分数，已按 `test_case_count` 截断）；
3. 宏平均 = 各任务通过率的算术平均（104 个任务，异常/超时计 0）；微平均 = 共同任务通过用例数之和 / 用例总数之和；
4. 配对差 `d = AISBench − 官方方法`，统计中位数、平均绝对差、均值、标准差与 95% CI。
