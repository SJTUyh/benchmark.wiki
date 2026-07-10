# Agent Runtime 镜像自动集成数据集方案

## 一、核心目标

把 agent benchmark 的数据集**直接烤进 runtime 镜像**，让用户在容器内无需下载、无需挂载、无需修改配置中的 `path` 字段，就能直接跑测评。

## 二、设计动机

| 项 | 数据集 | case 沙箱镜像 |
|---|---|---|
| 单 tier 大小 | 几十 ~ 几百 MB | GB 级（mini-0.10 仅 2.6GB，full 高达 71GB） |
| 与评测逻辑的关系 | 强（task.toml / task.json 决定了评测内容） | 弱（评测代码只关心每个 case 镜像里跑出的结果） |
| 准备方式 | 应一次性分发 | 应分层分发（mini / full） |

→ **数据集小、且每个 tier 都需要 → 烤进镜像**；**case 镜像大、按 tier 差异巨大 → 保留运行时拉取**。

## 三、镜像内路径布局

```
/opt/agent-resources/datasets/                     ← AGENT_DATASETS_ROOT（容器内环境变量）
└── harbor/
    ├── full/terminal-bench-2/                     ← 89 case  全集
    ├── mini-0.10/terminal-bench-2-offline-selected_0.10/    ← 7 case  10%  K-means 采样
    ├── mini-0.14/terminal-bench-2-offline-selected_0.14/    ← 10 case 14%  K-means 采样
    └── mini-0.20/terminal-bench-2-offline-selected_0.20/    ← 14 case 20%  K-means 采样
```

原生配置 `path` 字段直接复用这些绝对路径（[harbor_terminal_bench_2_task.py](file:///d:/for_developing/syh_benchmark/benchmark/ais_bench/configs/agent_example/harbor_terminal_bench_2_task.py#L21)）：

```python
DEFAULT_DATASET_PATH = "/opt/agent-resources/datasets/harbor/mini-0.10/terminal-bench-2-offline-selected_0.10"
```

切 tier 时改这一行即可，无需碰数据集本身。

## 四、Build 时自动集成（Dockerfile.agent-runtime 的第 140-170 行）

采用 **「网络拉取 + 本地兜底」** 的双层策略：

```dockerfile
RUN set -e; \
    # ===== 1. full 集：从 github clone（公开仓库） =====
    mkdir -p ${AGENT_DATASETS_ROOT}/harbor/full && \
    git clone --depth 1 https://github.com/AISBench/terminal-bench-2.git \
        ${AGENT_DATASETS_ROOT}/harbor/full/terminal-bench-2 && \
    rm -rf ${AGENT_DATASETS_ROOT}/harbor/full/terminal-bench-2/.git && \
    # ===== 2. mini-* 集：sparse-checkout 从 modelers 克隆（华为云魔乐社区） =====
    git clone --depth 1 --filter=blob:none --sparse \
        https://modelers.cn/AISBench/terminal-bench-2-offline-mini.git \
        /tmp/tb2-offline-mini && \
    cd /tmp/tb2-offline-mini && \
    git sparse-checkout set \
        terminal-bench-2-offline-selected_0.10 \
        terminal-bench-2-offline-selected_0.14 \
        terminal-bench-2-offline-selected_0.20 && \
    for tier in 0.10 0.14 0.20; do \
        src="terminal-bench-2-offline-selected_${tier}"; \
        dst="${AGENT_DATASETS_ROOT}/harbor/mini-${tier}/terminal-bench-2-offline-selected_${tier}"; \
        mkdir -p "$(dirname "$dst")" && \
        mv "$src" "$dst"; \
    done && \
    rm -rf /tmp/tb2-offline-mini && \
    find ${AGENT_DATASETS_ROOT} -name .gitkeep -delete 2>/dev/null || true && \
    echo "[baked-in datasets] full + mini-{0.10,0.14,0.20} cloned OK"

# 兜底：本地 datasets/ 下的文件可覆盖（通常为空）
COPY docker/agent_runtime/datasets/   ${AGENT_DATASETS_ROOT}/
```

### 关键点

1. **构建期一次性 clone**：build 镜像时联网拉数据，**用户使用镜像时无需任何网络请求**。
2. **sparse-checkout**：mini-* 集所在的 modelers 仓库很大（70 case 的多个采样 + 元数据），只取需要的 3 个子目录，节省 build 时间与镜像层大小。
3. **`rm -rf .git`**：剥离 git 元数据，缩小镜像体积（datasets 本身只剩 task.toml、verification、tests 等业务文件）。
4. **`find .gitkeep -delete`**：清理本仓库为占位而预放的 `.gitkeep`，让真实数据覆盖。
5. **COPY 兜底**：本仓库 `docker/agent_runtime/datasets/` 下的额外文件（如未来某天数据集不再公开、需本地维护）可以叠加进镜像，不会冲突。

## 五、构建期自动校验（[build_image_agent_runtime.sh](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/build_image_agent_runtime.sh#L320-L356) 的 `[5/5]` 段）

镜像构建完成后，脚本会逐个 tier 校验：

```bash
docker run --rm "${image_name}" python3.12 -c "
import yaml, os, glob
for f in sorted(glob.glob('/opt/agent-resources/packs/*.yaml')):
    pack = os.path.basename(f).rsplit('.', 1)[0]
    c = yaml.safe_load(open(f))
    for tier, info in c.get('tiers', {}).items():
        p = info.get('dataset_path', '')
        exists = os.path.isdir(p)
        has_data = exists and any(
            os.path.isfile(os.path.join(p, n))
            for n in ['task.json', 'task.yaml', 'task.yml', 'README.md']
        )
        mark = 'OK' if has_data else ('EMPTY' if exists else 'MISS')
        print('  %s.%s: %s  [%s]' % (pack, tier, p, mark))
        if not has_data: sys.exit(2)
"
```

校验逻辑：
- 读取每个 pack 的 `tiers.*.dataset_path`
- 校验该路径在镜像内存在 **且** 含 `task.json` / `task.yaml` / `README.md` 等业务文件
- 任一 tier 不达标 → 镜像构建失败，避免把"空壳镜像"推到 ghcr.io

## 六、用户使用期自动校验（[doctor.sh](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/doctor.sh#L142-L165) 的 L1 `[4/6]` 段）

用户跑测评前，doctor 会在 L1 静态层校验 baked-in 数据集：

```bash
DATASET_PATH=$(yq "print(c['tiers']['$TIER'].get('dataset_path',''))")
if [ -d "$DATASET_PATH" ]; then
    N=$(find "$DATASET_PATH" -maxdepth 2 -name "task.json" 2>/dev/null | wc -l)
    SIZE=$(du -sh "$DATASET_PATH" 2>/dev/null | cut -f1)
    echo "    ✓ dataset_path: ${DATASET_PATH}  (${N} 个 task, ${SIZE})"
else
    echo "    ✗ dataset_path 不存在: ${DATASET_PATH}"
    echo "      修复: 重新构建 runtime 镜像..."
fi
```

失败时给精确修复指引：**`docker pull ghcr.io/aisbench/agent-runtime:latest-...`**（数据集版本与镜像版本天然绑定）。

## 七、版本对齐策略

**数据集版本与 runtime 镜像版本天然绑定**：

| 升级场景 | 流程 |
|---|---|
| AISBench 终端维护者发布新版数据集 | 重新跑 build_image_agent_runtime.sh → push 新镜像 tag → 通知用户 `docker pull` |
| 用户使用 | 只需 `docker pull ghcr.io/aisbench/agent-runtime:<tag>` 即可获得对应版本数据集 |

无需在用户侧处理 dataset release / tag 选版本 / hash 校验——docker pull 一次全部到位。

## 八、未来扩展（swebench / swebench_pro 接入）

按相同规范追加即可，例如：

```dockerfile
RUN set -e; \
    git clone --depth 1 https://github.com/AISBench/SWE-bench.git \
        ${AGENT_DATASETS_ROOT}/swebench/full/SWE-bench && \
    rm -rf ${AGENT_DATASETS_ROOT}/swebench/full/SWE-bench/.git
```

并在 `packs/swebench.yaml` 的 `tiers.full.dataset_path` 中声明镜像内路径即可，build 校验会自动捕获。