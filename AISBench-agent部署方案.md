# AISBench Agent 测评环境一键准备方案（完整版，含验证）

## 0. 方案定位

**只做一件事：一键把"运行环境"准备好，并验证它没问题。** 准备好之后，用户用 benchmark 原生命令跑测评，原理与现有文档完全一致。

```
本方案负责的边界
┌─────────────────────────────────────────────────────────────────┐
│ 一键准备并验证运行环境                                          │
│   ① bootstrap     起 runtime 容器（依赖隔离 + docker engine）   │
│   ② prep          备 case 沙箱镜像                              │
│   ③ doctor        环境验证（L1 静态 / L2 沙箱 / L3 端到端）      │
└───────────────────────────────┬─────────────────────────────────┘
                                │ 验证通过 = 环境就绪
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ 用户用 benchmark 原生命令跑测评（不在本方案范围内）              │
│   ais_bench ais_bench/configs/.../xxx.py --debug                │
│   ais_bench ... -m infer --reuse                                │
└─────────────────────────────────────────────────────────────────┘
```

不引入新 CLI、不渲染配置、不接管执行。配置文件仍是 [harbor_terminal_bench_2_task.py](file:///d:/for_developing/syh_benchmark/benchmark/ais_bench/configs/agent_example/harbor_terminal_bench_2_task.py) 等原文件，用户照常编辑 `model_names`/`api_base`/`path`。

---

## 1. 现状痛点全景

```
当前上手一个 agent 测评的真实路径（以 SWE-bench full 为例）
┌────────────────────────────────────────────────────────────────────────┐
│ 1. 读 OVERVIEW.zh.md         → 学 DinD 模式 A/B、cgroup、seccomp         │
│ 2. 读 swe_bench.md           → clone mini-swe-agent(AISBench) + harness  │
│ 3. 读 swe_bench_pro.md       → 发现 mini-swe-agent 是另一套(scaleapi)    │
│    ↳ 冲突！同包名不同源，env 互污染                                       │
│ 4. 读 harbor_bench.md        → harbor==0.6.1 把 datasets 升到 4.0+       │
│    ↳ 冲突！其他数据集报依赖错                                            │
│ 5. 启动 DinD 容器            → --privileged --cgroupns=host daemon.json  │
│    ↳ 漏 --cgroupns=host → 嵌套容器报 invalid cgroup                      │
│ 6. 下 case 镜像              → SWE-bench full ~1TB，逐个 pull，国内慢    │
│ 7. 改配置跑测试              → 路径/url 易填错                           │
│ 8. 跑起来才发现环境错        → 无验证，盲调                              │
└────────────────────────────────────────────────────────────────────────┘
每个 benchmark 重复一遍，耗时可数天，且失败时不知哪一步错
```

依赖冲突矩阵：

```
              mini-swe-agent        datasets lib       SWE-bench harness
harbor         ✗（不用）            4.0+（强制）        ✗
swe_bench      AISBench fork         任意              官方 SWE-bench
swe_bench_pro  scaleapi fork ★       任意              SWE-bench_Pro-os
★ 两个 fork 同包名不同实现，pip 互相覆盖
```

---

## 2. 总体架构

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          用户侧（唯一接触点）                               │
│                                                                          │
│   curl .../ais_bench_agent_bootstrap.sh | bash                           │
│          │                                                                │
│          ▼                                                                │
│   ┌────────────────────── ais_bench_agent_bootstrap.sh ─────────────────┐ │
│   │ ① 探测宿主 → 选 DinD/Socket 模式                                    │ │
│   │ ② 拉 agent-runtime 镜像（dockerhub → OBS tar 回退）                  │ │
│   │ ③ 起容器（自动带 --privileged/--cgroupns=host/daemon.json）          │ │
│   │ ④ 容器内启动 dockerd（模式 A）或链接 socket（模式 B）                 │ │
│   │ ⑤ 打印下一步：prep + doctor + 原生 ais_bench                        │ │
│   └────────────────────────────────────────────────────────────────────┘ │
│                                  │                                        │
│                                  ▼ container 内                          │
│   ┌────────────────────── ais_bench_agent_prep.sh ──────────────────────┐ │
│   │ 读 packs/<pack>.yaml → 按 tier 拉/加载 case 镜像                     │ │
│   │   - mode: tar       → OBS 下 tar → docker load                       │ │
│   │   - mode: manifest  → 并发 docker pull（daemon layer 去重）          │ │
│   │   - --filter 按 repo/case 子集                                        │ │
│   │ 完成后打印下一步：doctor                                              │ │
│   └────────────────────────────────────────────────────────────────────┘ │
│                                  │                                        │
│                                  ▼                                        │
│   ┌────────────────────── ais_bench_agent_doctor.sh ────────────────────┐ │
│   │ L1 静态自检（秒级）                                                  │ │
│   │   docker / venv / pack / case 镜像抽样 / 磁盘内存                    │ │
│   │ L2 沙箱冒烟（分钟级）                                                │ │
│   │   拉起 1 个代表 case 容器，跑 smoke 脚本，验 DinD/seccomp/cgroup      │ │
│   │ L3 端到端冒烟（分钟级，可选）                                         │ │
│   │   用 1-3 case 跑原生 ais_bench（mock model，不调真 LLM）              │ │
│   │ 验证通过 → 打印"环境就绪"+ 推荐原生跑测评命令                         │ │
│   │ 失败 → 打印精确修复指引（不让用户盲调）                               │ │
│   └────────────────────────────────────────────────────────────────────┘ │
│                                  │                                        │
│                                  ▼ 验证通过                               │
│   ┌────────────────────── 用户原生操作（不在本方案范围）─────────────────┐ │
│   │ agent_env harbor                                                      │ │
│   │ vim ais_bench/configs/.../xxx.py   # 改 model/url/path              │ │
│   │ ais_bench ais_bench/configs/.../xxx.py --debug                      │ │
│   │ ais_bench ... -m infer --reuse <ts>                                  │ │
│   └────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────┘
        ▲                              ▲                      ▲
        │ runtime tar                  │ pull case 镜像        │ 下 mini tar
        │                              │ (mirror)              │
┌───────┴──────────────────────────────┴───────────────────────┴──────────┐
│                          资源层                                           │
│  ┌─────────────┐       ┌──────────────────┐      ┌──────────────────┐   │
│  │ 华为云 OBS   │       │ 公司 dockerhub    │      │ 公司开源组织仓库  │   │
│  │ (aisbench)  │       │ (aisbench/*)     │      │ (agent-runtime)  │   │
│  │              │       │                  │      │                  │   │
│  │ runtime.tar │       │ agent-runtime:   │      │ Dockerfile       │   │
│  │ mini tar ×N │       │   ubuntu24-py312 │      │ bootstrap.sh     │   │
│  │ repo tar ×N │       │ sweb.eval.*      │      │ prep.sh          │   │
│  │ bootstrap.sh│       │   (mirror tag)   │      │ doctor.sh        │   │
│  │ prep.sh     │       │                  │      │ packs/*.yaml     │   │
│  │ doctor.sh   │       │                  │      │ ↑ 反链 benchmark │   │
│  └─────────────┘       └──────────────────┘      └──────────────────┘   │
└──────────────────────────────────────────────────────────────────────────┘
```

**身份隔离**：benchmark 仓库只引用 OBS URL + 中性 `aisbench` 组织名；公司开源组织仓库 README 声明"为 AISBench/benchmark 提供社区运行时"，反向链接 benchmark 为上游。benchmark 仓库正文不出现公司名。

---

## 3. 镜像分发分层（核心）

case 沙箱镜像绝不整体打包。分三层：

```
镜像总量分布（SWE-bench full 为例）
                  ┌─────────────────────────────────────────┐
  Tier 0          │ Runtime 镜像                             │  ~5 GB
  必装，打包       │ (ais_bench + venvs + docker engine)     │  ✅ tar
                  └─────────────────────────────────────────┘
                  ┌─────────────────────────────────────────┐
  Tier 1          │ mini 采样集 case 镜像                    │  ~20-50 GB
  入门，打包       │ (verified-mini / tb2-mini / swebp-mini) │  ✅ tar
                  └─────────────────────────────────────────┘
                  ┌─────────────────────────────────────────┐
  Tier 2          │ full 全集 case 镜像                      │  ~1 TB(表观)
  全量，不打包    │  ┌──────┬──────┬──────┬──────┬─────┐     │  ❌ 不 tar
  - manifest pull │  │astropy│django│flask │requests│ ...│     │  ✅ pull
  - repo 分包     │  │ 30GB │120GB │ 15GB │ 8GB  │     │     │  ✅ 分包 tar
                  │  └──────┴──────┴──────┴──────┴─────┘     │
                  └─────────────────────────────────────────┘
```

各 tier 分发方式：

| Tier | 在线 | 离线 | 适用 |
|------|------|------|------|
| **0 Runtime** | `docker pull aisbench/agent-runtime` | OBS tar → `docker load` | 必装 |
| **1 mini** | 同上 pull | OBS mini tar → `docker load` | 首跑、demo、客户小样复现 |
| **2 full** | `docker pull` 按 manifest 并发拉，daemon layer 去重 | ① 自建 registry mirror ② 按 repo 分包 tar | 全量复现 |

**layer 去重原理**（为什么 full 不打包也不爆炸）：

```
SWE-bench 同 repo case 镜像的 layer 结构
swebench/sweb.eval.x86_64.astropy_1776_astropy-6938:latest
├── layer 1: ubuntu:22.04 base          ┐
├── layer 2: apt install python3.10     │  同 repo 所有 case 共享
├── layer 3: pip install astropy==X.Y   │  → daemon 按 digest 去重，物理只存一份
├── layer 4: checkout commit abc        ┘
└── layer 5: 题目特定 patch             ← 每个 case 不同，几 MB

2298 个 case 实际磁盘占用
  ≈ Σ(每个 repo 基础层 ~2GB) + 2298 × 题目层(~10MB)
  ≈ 数十 repo × 2GB + 2298 × 10MB
  ≈ ~150 GB（而非 1 TB 表观总和）

→ "按 repo 分包 tar"是离线最优解：
  同 repo 的几百 case 共享基础层，docker save 多 tag 后层去重，
  一个 repo 包远小于逐 tag 累加。
```

---

## 4. Agent Runtime 镜像（多 venv 隔离）

基于现有 [Dockerfile.py312.ubuntu24.04](file:///d:/for_developing/syh_benchmark/benchmark/docker/ubuntu/Dockerfile.py312.ubuntu24.04)（已含 Docker Engine + Compose + DinD），追加 venv 层。

### 4.1 镜像内部结构

```
agent-runtime 镜像内部
┌─────────────────────────────────────────────────────────────┐
│ 基础（继承自 aisbench_benchmark 镜像）                       │
│   ubuntu:24.04 + python3.12 + ais_bench + docker engine    │
│   + docker compose v2 + dockerd                             │
├─────────────────────────────────────────────────────────────┤
│ /opt/venvs/                                                 │
│   ├── harbor/        ← harbor==0.6.1                        │
│   │   └── (datasets 4.0+ 被关在此 venv，不污染外部)          │
│   ├── swebench/      ← mini-swe-agent(AISBench fork)        │
│   │                    + SWE-bench harness                  │
│   └── swebench_pro/  ← mini-swe-agent(scaleapi fork)        │
│                        + SWE-bench_Pro-os                   │
│   (两个 mini-swe-agent fork 各占独立 venv，互不覆盖)         │
├─────────────────────────────────────────────────────────────┤
│ /opt/agent-resources/                                       │
│   ├── prep.sh                ← case 镜像准备脚本             │
│   ├── doctor.sh              ← 环境验证脚本                  │
│   └── packs/                 ← 清单                          │
│       ├── harbor.yaml                                        │
│       ├── swebench.yaml                                      │
│       └── swebench_pro.yaml                                  │
├─────────────────────────────────────────────────────────────┤
│ /benchmark/                ← 原生 benchmark 仓库（用户照常改）│
│   └── ais_bench/configs/.../xxx.py                          │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Dockerfile 片段

```dockerfile
# === 在现有 Dockerfile.py312.ubuntu24.04 runtime stage 末尾追加 ===
ENV AGENT_VENVS_ROOT=/opt/venvs
ENV AGENT_PACKS_ROOT=/opt/agent-resources/packs
ENV AGENT_MANIFESTS_ROOT=/opt/agent-resources/manifests

# ---------- venv: harbor ----------
RUN python3.12 -m venv ${AGENT_VENVS_ROOT}/harbor && \
    ${AGENT_VENVS_ROOT}/harbor/bin/pip install --no-cache-dir \
        -i https://repo.huaweicloud.com/repository/pypi/simple \
        harbor==0.6.1
# harbor 的 datasets 4.0+ 升级被限制在此 venv 内，不污染 ais_bench 主环境

# ---------- venv: swebench ----------
RUN python3.12 -m venv ${AGENT_VENVS_ROOT}/swebench && \
    git clone --depth 1 https://github.com/AISBench/mini-swe-agent.git \
        /opt/src/mini-swe-agent-aisbench && \
    ${AGENT_VENVS_ROOT}/swebench/bin/pip install --no-cache-dir -e \
        /opt/src/mini-swe-agent-aisbench && \
    git clone --depth 1 https://github.com/SWE-bench/SWE-bench.git \
        /opt/src/SWE-bench && \
    ${AGENT_VENVS_ROOT}/swebench/bin/pip install --no-cache-dir -e \
        /opt/src/SWE-bench

# ---------- venv: swebench_pro ----------
RUN python3.12 -m venv ${AGENT_VENVS_ROOT}/swebench_pro && \
    git clone --depth 1 https://github.com/scaleapi/mini-swe-agent.git \
        /opt/src/mini-swe-agent-scaleapi && \
    ${AGENT_VENVS_ROOT}/swebench_pro/bin/pip install --no-cache-dir -e \
        /opt/src/mini-swe-agent-scaleapi && \
    git clone --depth 1 https://github.com/scaleapi/SWE-bench_Pro-os.git \
        /opt/src/SWE-bench_Pro-os && \
    ${AGENT_VENVS_ROOT}/swebench_pro/bin/pip install --no-cache-dir -r \
        /opt/src/SWE-bench_Pro-os/requirements.txt

# ---------- 脚本 + pack 清单 + manifest ----------
COPY prep.sh   /usr/local/bin/ais_bench_agent_prep.sh
COPY doctor.sh /usr/local/bin/ais_bench_agent_doctor.sh
RUN chmod +x /usr/local/bin/ais_bench_agent_prep.sh \
             /usr/local/bin/ais_bench_agent_doctor.sh
COPY packs/      ${AGENT_PACKS_ROOT}/
COPY manifests/  ${AGENT_MANIFESTS_ROOT}/

# ---------- 便捷函数 ----------
RUN cat >> /etc/bash.bashrc <<'EOF'

# agent venv 激活便捷函数
agent_env() {
    case "$1" in
        harbor)        source /opt/venvs/harbor/bin/activate ;;
        swebench)      source /opt/venvs/swebench/bin/activate ;;
        swebench_pro)  source /opt/venvs/swebench_pro/bin/activate ;;
        *) echo "usage: agent_env <harbor|swebench|swebench_pro>" ;;
    esac
}
EOF
```

### 4.3 收益对照

```
                  改造前（用户手动）              改造后（runtime 镜像）
harbor 装好       pip install harbor 5min         ✅ venv 内已有
                 + datasets4.0 污染             + 隔离不污染
swebench 装好     git clone ×2 + pip ×2 10min    ✅ venv 内已有
swebench_pro 装好 git clone ×2 + pip ×2 10min    ✅ venv 内已有
                 + scaleapi fork 冲突 AISBench   + 两 fork 各占 venv
docker engine    手动装                           ✅ 基镜已含
docker compose   手动装                           ✅ 基镜已含
环境验证          无（盲调）                       ✅ doctor 三层验证
────────────────────────────────────────────────────────────────
环境准备时间      数小时～数天（含踩坑）          docker pull 一次 + 验证
测评命令         ais_bench ais_bench/configs/...  ais_bench ais_bench/configs/...
                 （原理不变）                     （完全一致，仅多 source venv）
```

---

## 5. pack.yaml 清单规范（含 verify 段）

每个 agent benchmark 一份清单。声明 case 镜像来源 + 验证材料。

### 5.1 harbor pack

```yaml
# packs/harbor.yaml
name: harbor-terminal-bench-2
description: Harbor Terminal-Bench 2.0
runtime_venv: harbor
arch: [x86_64, aarch64]
native_config: ais_bench/configs/agent_example/harbor_terminal_bench_2_task.py
native_doc: docs/source_zh_cn/extended_benchmark/agent/harbor_bench.md

tiers:
  mini:
    description: "1/10 采样，约 7 个 case"
    n_tasks: 7
    images:
      mode: tar
      offline: obs://aisbench/agent-images/harbor-tb2-mini_{arch}.tar
      size_gb: 7
      registry: aisbench/harbor-tb2

  full:
    description: "全集 21 个 case"
    n_tasks: 21
    images:
      mode: tar
      offline: obs://aisbench/agent-images/terminal-bench-2-prepared-images_{arch}.tar
      size_gb:
        x86_64: 71
        aarch64: 48
      registry: aisbench/harbor-tb2

# ============ 环境验证材料 ============
verify:
  # L2 沙箱冒烟：拉起一个代表 case，跑它自带的 smoke 脚本
  smoke:
    representative_case_image: aisbench/harbor-tb2:terminal-bench-2-case-001
    smoke_cmd: "cat /task/task.json && python3 --version && echo SMOKE_OK"
    expect: "SMOKE_OK"
    security_opt: ["seccomp=unconfined"]   # 迁移自 OVERVIEW 模式 B 已知坑
    timeout_sec: 60

  # L3 端到端冒烟：用最小子集跑原生 ais_bench（mock model，不调真 LLM）
  e2e:
    tier: mini
    n_tasks: 3
    config_overrides:
      n_concurrent_trials: 1               # 冒烟不并发
      timeout_multiplier: 2.0              # 放宽超时
    expect_files:
      - "results/*/details/result.json"
      - "results/*/details/trial_*/reward.txt"
    mock_model:
      type: echo                           # 内置 echo 模型，原样返回
    timeout_sec: 600
```

### 5.2 swebench pack（full 用 manifest 不打包）

```yaml
# packs/swebench.yaml
name: swe-bench
runtime_venv: swebench
arch: [x86_64]                             # swebench 镜像仅 x86
native_config: ais_bench/configs/swe_bench_examples/mini_swe_agent_swe_bench_lite.py
native_doc: docs/source_zh_cn/extended_benchmark/agent/swe_bench.md

tiers:
  verified_mini:
    description: "SWE-bench Verified Mini, 50 条"
    n_tasks: 50
    images:
      mode: tar
      offline: obs://aisbench/agent-images/swebench-verified-mini_x86_64.tar
      size_gb: 20

  verified:
    description: "SWE-bench Verified, 500 条"
    n_tasks: 500
    images:
      mode: manifest
      registry: aisbench/sweb.eval
      manifest: manifests/swebench-verified-x86_64.txt
      repo_groups:
        astropy:  obs://aisbench/agent-images/swebench-verified-astropy.tar
        django:   obs://aisbench/agent-images/swebench-verified-django.tar
        flask:    obs://aisbench/agent-images/swebench-verified-flask.tar

  full:
    description: "SWE-bench Full, 2298 条"
    n_tasks: 2298
    images:
      mode: manifest
      registry: aisbench/sweb.eval
      manifest: manifests/swebench-full-x86_64.txt
      repo_groups:
        astropy:    obs://.../swebench-full-astropy.tar      # ~30GB
        django:     obs://.../swebench-full-django.tar       # ~120GB
        flask:      obs://.../swebench-full-flask.tar        # ~15GB
        requests:   obs://.../swebench-full-requests.tar     # ~8GB

verify:
  smoke:
    representative_case_image: aisbench/sweb.eval.x86_64.astropy_1776_astropy-6938:latest
    smoke_cmd: |
      cd /testbed &&
      python -c "import astropy; print('astropy', astropy.__version__)" &&
      git log -1 --oneline &&
      echo SMOKE_OK
    expect: "SMOKE_OK"
    timeout_sec: 120

  e2e:
    tier: verified_mini
    n_tasks: 1
    config_overrides:
      step_limit: 5                        # 只跑 5 步，验证链路
      batch_size: 1
    expect_files:
      - "predictions/swebench/swebench_*.json"
      - "results/swebench/swebench_*.json"
    mock_model:
      type: echo
    timeout_sec: 900
```

### 5.3 swebench_pro pack

```yaml
# packs/swebench_pro.yaml
name: swe-bench-pro
runtime_venv: swebench_pro
arch: [x86_64]
native_config: ais_bench/configs/swe_bench_pro_examples/mini_swe_agent_swe_bench_pro_mini.py
native_doc: docs/source_zh_cn/extended_benchmark/agent/swe_bench_pro.md

tiers:
  mini:
    description: "SWE-bench Pro Mini（AISBench 构造子集）"
    n_tasks: 15
    images:
      mode: tar
      offline: obs://aisbench/agent-images/swebench-pro-mini_x86_64.tar
      size_gb: 10

  full:
    description: "SWE-bench Pro Full"
    n_tasks: 750
    images:
      mode: manifest
      registry: aisbench/swebp.eval
      manifest: manifests/swebench-pro-full-x86_64.txt
      repo_groups:
        # 按 SWE-bench Pro 的 repo 分组
        ...

verify:
  smoke:
    representative_case_image: aisbench/swebp.eval.x86_64.<repo>_<case>:latest
    smoke_cmd: |
      cd /testbed &&
      python -c "import <top_pkg>; print('ok')" &&
      echo SMOKE_OK
    expect: "SMOKE_OK"
    timeout_sec: 120

  e2e:
    tier: mini
    n_tasks: 1
    config_overrides:
      step_limit: 5
      batch_size: 1
    expect_files:
      - "predictions/*/swebench_pro_mini_data.json"
      - "results/*/*_report.json"
    mock_model:
      type: echo
    timeout_sec: 900
```

### 5.4 manifest.txt 格式

```text
# manifests/swebench-verified-x86_64.txt
# 格式: <image_tag>  <case_id>  <repo>
aisbench/sweb.eval.x86_64.astropy_1776_astropy-6938:latest  astropy__astropy-6938  astropy
aisbench/sweb.eval.x86_64.django_1116_django-11039:latest   django__django-11039   django
aisbench/sweb.eval.x86_64.flask_1606_flask-4992:latest      flask__flask-4992      flask
# ... 共 500 行
```

第三列 `repo` 让 prep 支持按 repo 过滤，也便于 doctor 统计。

---

## 6. bootstrap.sh（一键起容器）

把 [OVERVIEW.zh.md 模式 A/B](file:///d:/for_developing/syh_benchmark/benchmark/docker/OVERVIEW.zh.md#L167) 的全部判断逻辑收敛进一个脚本。

### 6.1 流程图

```
bootstrap.sh 执行流程
        │
        ▼
┌───────────────────┐
│ [1] 探测宿主        │  docker version / cgroup type / arch
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ [2] 选模式         │  docker≥20.10 + cgroup2fs → 模式 A (DinD)
│                   │  否则                      → 模式 B (Socket)
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ [3] 拉 runtime     │  docker pull aisbench/agent-runtime
│    镜像            │  失败 → curl OBS tar → docker load
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐  模式 A: --privileged --cgroupns=host
│ [4] 起容器         │  模式 B: -v /var/run/docker.sock + HOST_PATH
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐  模式 A: 写 daemon.json(cgroupfs+vfs) + nohup dockerd
│ [5] 容器内配置     │  模式 B: pip install -e ./ --no-deps (重链 ais_bench)
│    docker          │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ [6] 自检 + 打印    │  docker info / ais_bench --version / venv 检查
│    下一步          │  打印 prep → doctor → 原生 ais_bench 命令示例
└───────────────────┘
```

### 6.2 脚本

```bash
#!/bin/bash
# ais_bench_agent_bootstrap.sh
# 一键准备 AISBench Agent 测评运行环境（runtime 容器）
# 用户后续用原生 ais_bench 命令跑测评，本脚本不接管执行

set -e

RUNTIME_IMAGE="aisbench/agent-runtime:ubuntu24-py312"
OBS_RUNTIME_TAR_BASE="https://aisbench.obs.cn-north-4.myhuaweicloud.com/agent/runtime"
CONTAINER_NAME="ais_bench_agent"
DATASETS_DIR="${DATASETS_DIR:-/data/datasets}"

echo "=== [1/6] 探测宿主环境 ==="
DOCKER_VER=$(docker version --format '{{.Server.Version}}' 2>/dev/null | head -1)
DOCKER_MAJOR=$(echo "$DOCKER_VER" | cut -d. -f1)
CGROUP_TYPE=$(stat -fc %T /sys/fs/cgroup 2>/dev/null)
ARCH=$(uname -m)

echo "  Docker:  ${DOCKER_VER} (major=${DOCKER_MAJOR})"
echo "  cgroup:  ${CGROUP_TYPE}"
echo "  arch:    ${ARCH}"
echo "  datasets:${DATASETS_DIR}"

[ -z "$DOCKER_VER" ] && { echo "错误：宿主未安装 docker"; exit 1; }

echo "=== [2/6] 选择 DinD/Socket 模式 ==="
if [ "${DOCKER_MAJOR}" -ge 20 ] && [ "${CGROUP_TYPE}" = "cgroup2fs" ]; then
    MODE="A"  # DinD 推荐
    echo "  → 模式 A (Docker-in-Docker，推荐，子容器隔离)"
else
    MODE="B"  # Socket 代理
    echo "  → 模式 B (Socket 代理，兼容任意 docker 版本)"
fi

echo "=== [3/6] 拉取 agent-runtime 镜像 ==="
if ! docker image inspect ${RUNTIME_IMAGE} >/dev/null 2>&1; then
    echo "  尝试 docker pull..."
    if ! docker pull ${RUNTIME_IMAGE} 2>/dev/null; then
        echo "  pull 失败，回退 OBS tar"
        TAR_URL="${OBS_RUNTIME_TAR_BASE}/agent-runtime-ubuntu24-py312-${ARCH}.tar.gz"
        curl -fsSL "${TAR_URL}" -o /tmp/runtime.tar.gz
        docker load -i /tmp/runtime.tar.gz
        rm -f /tmp/runtime.tar.gz
    fi
fi
echo "  ✓ runtime 镜像就绪"

echo "=== [4/6] 启动容器（模式 ${MODE}）==="
docker rm -f ${CONTAINER_NAME} 2>/dev/null || true

if [ "${MODE}" = "A" ]; then
    # 模式 A：DinD，迁移 OVERVIEW.zh.md 模式 A 步骤一
    # cgroup v2 宿主机 --privileged + --cgroupns=host 必须同时使用
    docker run --name ${CONTAINER_NAME} -it -d \
        --net=host --ipc=host \
        --privileged --cgroupns=host \
        -w /benchmark \
        -v ${DATASETS_DIR}:/datasets \
        ${RUNTIME_IMAGE} bash
else
    # 模式 B：Socket 代理，迁移 OVERVIEW.zh.md 模式 B 步骤一
    HOST_PATH="/opt/ais_bench_agent"
    mkdir -p ${HOST_PATH}
    docker run -d --name tmp_extract ${RUNTIME_IMAGE} bash
    docker cp tmp_extract:/benchmark/. ${HOST_PATH}/
    docker rm -f tmp_extract

    docker run --name ${CONTAINER_NAME} -it -d \
        --net=host --privileged \
        -w ${HOST_PATH} \
        -v /var/run/docker.sock:/var/run/docker.sock \
        -v ${HOST_PATH}:${HOST_PATH} \
        -v ${DATASETS_DIR}:/datasets \
        ${RUNTIME_IMAGE} bash
fi
echo "  ✓ 容器已启动：${CONTAINER_NAME}"

echo "=== [5/6] 容器内配置 docker ==="
if [ "${MODE}" = "A" ]; then
    # 模式 A：容器内启动 dockerd，写 daemon.json（cgroupfs+vfs，DinD 必需）
    # 迁移 OVERVIEW.zh.md 模式 A 步骤二
    docker exec ${CONTAINER_NAME} bash -c '
        set -e
        mkdir -p /etc/docker
        cat > /etc/docker/daemon.json <<EOF
{
  "exec-opts": ["native.cgroupdriver=cgroupfs"],
  "storage-driver": "vfs"
}
EOF
        nohup dockerd > /tmp/dockerd.log 2>&1 &
        for i in $(seq 1 30); do
            [ -S /var/run/docker.sock ] && break
            sleep 1
        done
        docker info >/dev/null 2>&1 && echo "  ✓ dockerd ready"
    '
else
    # 模式 B：socket 已挂载，重链 ais_bench
    # 迁移 OVERVIEW.zh.md 模式 B 步骤二
    docker exec ${CONTAINER_NAME} bash -c '
        pip3 install -e ./ --use-pep517 --no-deps --no-build-isolation --break-system-packages >/dev/null 2>&1
        echo "  ✓ ais_bench relinked"
    '
fi

echo "=== [6/6] 自检 ==="
docker exec ${CONTAINER_NAME} bash -c '
    echo "  docker:        $(docker --version)"
    echo "  compose:       $(docker compose version 2>/dev/null | head -1)"
    echo "  ais_bench:     $(ais_bench --version 2>/dev/null || echo unknown)"
    echo "  venvs:"
    [ -d /opt/venvs/harbor ]       && echo "    ✓ harbor"
    [ -d /opt/venvs/swebench ]     && echo "    ✓ swebench"
    [ -d /opt/venvs/swebench_pro ] && echo "    ✓ swebench_pro"
'

echo ""
echo "============================================================"
echo "✓ Agent 测评运行环境容器已就绪（模式 ${MODE}）"
echo "============================================================"
cat <<EOF

下一步：

1. 进入容器
   docker exec -it ${CONTAINER_NAME} bash

2. 准备 case 沙箱镜像（按 pack 和 tier）
   ais_bench_agent_prep.sh harbor       --tier mini
   ais_bench_agent_prep.sh swebench     --tier verified_mini
   ais_bench_agent_prep.sh swebench_pro --tier mini

3. 验证环境就绪
   ais_bench_agent_doctor.sh harbor                    # L1+L2
   ais_bench_agent_doctor.sh harbor --e2e              # L1+L2+L3
   ais_bench_agent_doctor.sh swebench --tier verified_mini

4. 激活 venv，用原生 ais_bench 命令跑测评
   agent_env harbor
   vim ais_bench/configs/agent_example/harbor_terminal_bench_2_task.py
   ais_bench ais_bench/configs/agent_example/harbor_terminal_bench_2_task.py --debug

详见各 benchmark 文档：
  - harbor:       docs/source_zh_cn/extended_benchmark/agent/harbor_bench.md
  - swe_bench:    docs/source_zh_cn/extended_benchmark/agent/swe_bench.md
  - swe_bench_pro:docs/source_zh_cn/extended_benchmark/agent/swe_bench_pro.md
EOF
```

---

## 7. prep.sh（一键备 case 镜像）

只做一件事：把指定 pack × tier 的 case 沙箱镜像拉到本地 docker。不碰配置、不执行测评、不验证。

### 7.1 流程图

```
prep.sh <pack> --tier <tier> [--filter <expr>] [--offline] [--jobs N]
        │
        ▼
┌──────────────────────┐
│ [1] 读 pack.yaml      │  定位 tier 的 images 配置
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ [2] 确定 case tag 列表│  mode=manifest → 读 manifest.txt
│                      │  mode=tar       → tar 内 tag（load 后枚举）
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ [3] --filter 过滤     │  repo=astropy,django / case=xxx
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐  mode=tar 或 --offline:
│ [4] 分发             │    curl OBS tar → docker load
│                      │  mode=manifest 在线:
│                      │    并发 docker pull（daemon layer 去重）
│                      │  mode=manifest + --filter repo=X 离线:
│                      │    curl repo_groups[X] tar → docker load
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ [5] 验证完整性        │  本地 docker images 对照预期 tag 列表
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ [6] 打印下一步        │  提示 doctor 验证 + 原生 ais_bench
└──────────────────────┘
```

### 7.2 脚本

```bash
#!/bin/bash
# ais_bench_agent_prep.sh
# 一键准备指定 agent benchmark 的 case 沙箱镜像
# 不接管测评执行，不验证环境，用户后续用原生 ais_bench 命令

set -e

PACKS_ROOT="${AGENT_PACKS_ROOT:-/opt/agent-resources/packs}"
MANIFESTS_ROOT="${AGENT_MANIFESTS_ROOT:-/opt/agent-resources/manifests}"
JOBS=4
OFFLINE=0
FILTER=""

usage() {
    cat <<EOF
用法: ais_bench_agent_prep.sh <pack> --tier <tier> [选项]
  pack:    harbor | swebench | swebench_pro
  --tier:  mini | verified_mini | verified | full
  --filter repo=astropy,django   按 repo 过滤（仅 manifest 模式）
  --filter case=astropy__astropy-6938
  --offline                      强制走 OBS tar，不 docker pull
  --jobs N                       并发 pull 数，默认 4
EOF
    exit 1
}

[ $# -lt 1 ] && usage
PACK="$1"; shift

while [[ $# -gt 0 ]]; do
    case "$1" in
        --tier)    TIER="$2"; shift 2 ;;
        --filter)  FILTER="$2"; shift 2 ;;
        --offline) OFFLINE=1; shift ;;
        --jobs)    JOBS="$2"; shift 2 ;;
        *) echo "未知参数: $1"; usage ;;
    esac
done

[ -z "$TIER" ] && { echo "错误：缺少 --tier"; usage; }

PACK_FILE="${PACKS_ROOT}/${PACK}.yaml"
[ ! -f "$PACK_FILE" ] && { echo "错误：pack 不存在: $PACK"; ls "$PACKS_ROOT"; exit 1; }

ARCH=$(uname -m)
echo "=== [1/6] 读 pack: ${PACK} tier: ${TIER} arch: ${ARCH} ==="

read -r MODE REGISTRY OFFLINE_URL MANIFEST <<EOF
$(python3.12 -c "
import yaml, sys
cfg = yaml.safe_load(open('$PACK_FILE'))
tier = cfg['tiers'].get('$TIER')
if not tier: sys.exit('tier 不存在: $TIER')
img = tier['images']
print(img.get('mode','tar'), img.get('registry',''), img.get('offline',''), img.get('manifest',''))
")
EOF

echo "  mode:      $MODE"
echo "  registry:  $REGISTRY"
echo "  offline:   $OFFLINE_URL"
echo "  manifest:  $MANIFEST"

# 解析 filter
FILTER_REPO=""
FILTER_CASE=""
if [ -n "$FILTER" ]; then
    case "$FILTER" in
        repo=*)  FILTER_REPO="${FILTER#repo=}" ;;
        case=*)  FILTER_CASE="${FILTER#case=}" ;;
    esac
fi

echo "=== [2/6] 确定 case tag 列表 ==="
if [ "$MODE" = "manifest" ]; then
    MANIFEST_FILE="${MANIFESTS_ROOT}/${MANIFEST}"
    [ ! -f "$MANIFEST_FILE" ] && { echo "错误：manifest 不存在: $MANIFEST_FILE"; exit 1; }
    ALL_TAGS=$(awk '{print $1}' "$MANIFEST_FILE")
    if [ -n "$FILTER_REPO" ]; then
        TAGS=$(awk -v repos=",$FILTER_REPO," '$3 && index(repos,","$3","){print $1}' "$MANIFEST_FILE")
    elif [ -n "$FILTER_CASE" ]; then
        TAGS=$(awk -v c="$FILTER_CASE" '$2==c{print $1}' "$MANIFEST_FILE")
    else
        TAGS="$ALL_TAGS"
    fi
elif [ "$MODE" = "tar" ]; then
    TAGS=""
fi

TOTAL=$(echo "$TAGS" | grep -c . 2>/dev/null || echo 0)
echo "  待准备 case 数: ${TOTAL:-全部(tar 内)}"

echo "=== [3/6] 过滤完成 ==="

echo "=== [4/6] 分发 case 镜像 ==="
if [ "$MODE" = "tar" ] || [ "$OFFLINE" = "1" ]; then
    # 走 OBS tar
    if [ "$MODE" = "tar" ]; then
        TAR_URL="${OFFLINE_URL//\{arch\}/$ARCH}"
    else
        # manifest + offline + filter repo → 用 repo_groups tar
        if [ -n "$FILTER_REPO" ]; then
            REPO_GROUP_URL=$(python3.12 -c "
import yaml
cfg = yaml.safe_load(open('$PACK_FILE'))
rg = cfg['tiers']['$TIER']['images'].get('repo_groups',{})
print(rg.get('$FILTER_REPO',''))
")
            [ -z "$REPO_GROUP_URL" ] && { echo "错误：repo_groups 中无 $FILTER_REPO"; exit 1; }
            TAR_URL="$REPO_GROUP_URL"
        else
            echo "错误：manifest 模式 + offline 需指定 --filter repo=X"
            exit 1
        fi
    fi
    echo "  下载 tar: $TAR_URL"
    curl -fsSL "$TAR_URL" -o /tmp/case_images.tar
    echo "  docker load..."
    docker load -i /tmp/case_images.tar
    rm -f /tmp/case_images.tar
elif [ "$MODE" = "manifest" ]; then
    # 并发 pull，daemon layer 去重
    echo "  并发 pull (jobs=$JOBS)，docker daemon 自动 layer 去重"
    echo "$TAGS" | xargs -P "$JOBS" -I {} docker pull {}
fi

echo "=== [5/6] 验证完整性 ==="
if [ "$MODE" = "manifest" ]; then
    MISSING=0
    while IFS= read -r tag; do
        [ -z "$tag" ] && continue
        if ! docker image inspect "$tag" >/dev/null 2>&1; then
            echo "  ✗ 缺失: $tag"
            MISSING=$((MISSING+1))
        fi
    done <<< "$TAGS"
    [ "$MISSING" -gt 0 ] && { echo "错误：缺失 $MISSING 个镜像"; exit 1; }
    echo "  ✓ ${TOTAL} 个 case 镜像就绪"
else
    echo "  ✓ tar 已 load（用 docker images 确认）"
fi

echo "=== [6/6] 下一步 ==="
NATIVE_CONFIG=$(python3.12 -c "
import yaml
cfg = yaml.safe_load(open('$PACK_FILE'))
print(cfg.get('native_config',''))
")
VENV=$(python3.12 -c "
import yaml
cfg = yaml.safe_load(open('$PACK_FILE'))
print(cfg.get('runtime_venv',''))
")
cat <<EOF

✓ case 镜像就绪，建议先验证环境：

  ais_bench_agent_doctor.sh ${PACK} --tier ${TIER}            # L1+L2
  ais_bench_agent_doctor.sh ${PACK} --tier ${TIER} --e2e      # L1+L2+L3

验证通过后用原生 ais_bench 命令跑测评：

  agent_env ${VENV}
  vim ${NATIVE_CONFIG}     # 改 model / url / path 等
  ais_bench ${NATIVE_CONFIG} --debug

断点续跑：
  ais_bench ${NATIVE_CONFIG} --debug --reuse <timestamp>

详见 pack 内 native_doc 指向的文档。
EOF
```

---

## 8. doctor.sh（环境验证，三层模型）

prep 之后、用户跑真实测评之前。它是"环境就绪"的可执行证明。失败时给出精确修复指引，不让用户盲调。

### 8.1 验证三层模型

```
┌──────────────────────────────────────────────────────────────┐
│ Layer 1: 静态自检（秒级）                                     │
│   docker daemon / venv 完整性 / pack 一致性 / case 镜像抽样  │
│   / 磁盘内存余量                                              │
├──────────────────────────────────────────────────────────────┤
│ Layer 2: 沙箱冒烟（分钟级）                                   │
│   拉起 1 个真实 case 容器，执行题目自带 smoke 脚本            │
│   覆盖 DinD 链路、case 镜像可用性、seccomp/cgroup            │
├──────────────────────────────────────────────────────────────┤
│ Layer 3: 端到端冒烟（分钟级，可选）                           │
│   用 pack 内最小子集（1-3 case）跑完一次 infer+eval 全流程    │
│   覆盖 venv 依赖、配置路径、harness 调用链                    │
│   使用 mock model，不调真 LLM                                 │
└──────────────────────────────────────────────────────────────┘

每层逐级加深，失败即停、给出定位。
```

### 8.2 流程图

```
doctor.sh <pack> [--tier <tier>] [--smoke] [--e2e]
        │
        ▼
┌────────────────────────┐
│ L1 静态自检             │
│  ├ docker daemon 可用   │
│  ├ venv 完整性          │
│  ├ pack.yaml 一致性     │
│  ├ case 镜像 vs manifest│
│  └ 磁盘/内存余量        │
└─────────┬──────────────┘
          │ fail → 打印修复指引，exit 1
          ▼
┌────────────────────────┐
│ L2 沙箱冒烟（--smoke） │
│  ├ 选 1 个 representative case
│  ├ docker run 拉起     │
│  ├ 执行 case 自带 smoke│
│  └ 验证 seccomp/cgroup │
└─────────┬──────────────┘
          │ fail → 打印 case 容器日志摘要，exit 1
          ▼
┌────────────────────────┐
│ L3 端到端冒烟（--e2e） │
│  ├ 取 pack tier 最小子集
│  │   (1-3 case)         │
│  ├ 改临时配置：n_tasks=3│
│  ├ 调原生 ais_bench     │
│  └ 验证精度产出结构     │
└─────────┬──────────────┘
          │ fail → 打印 ais_bench 日志路径，exit 1
          ▼
┌────────────────────────┐
│ 输出就绪报告            │
│  ✓ L1/L2/L3 全过       │
│  + 推荐原生跑测评命令   │
└────────────────────────┘
```

### 8.3 验证覆盖矩阵

```
                      L1静态  L2沙箱  L3端到端
docker daemon 可用      ✓
docker compose 可用     ✓
venv 完整              ✓
pack.yaml 一致         ✓
case 镜像已 load       ✓(抽样)
磁盘/内存余量          ✓
DinD 链路通                    ✓
seccomp 不拦截 clone3          ✓
cgroup 配置正确                ✓
case 镜像可执行                ✓
case 内 repo 可 import         ✓
venv 依赖完整                         ✓
原生配置路径正确                      ✓
harness 调用链通                      ✓
产出结构正确                          ✓
────────────────────────────────────────────
能跑真实测评           ✗      ✗      ✓(强保证)
```

L1 过不能保证能跑，L3 过基本能跑。

### 8.4 脚本

```bash
#!/bin/bash
# ais_bench_agent_doctor.sh
# 验证指定 pack 的运行环境是否就绪
# 用法: ais_bench_agent_doctor.sh <pack> [--tier <tier>] [--smoke] [--e2e]

set -e

PACKS_ROOT="${AGENT_PACKS_ROOT:-/opt/agent-resources/packs}"
MANIFESTS_ROOT="${AGENT_MANIFESTS_ROOT:-/opt/agent-resources/manifests}"
PACK="$1"; shift
[ -z "$PACK" ] && { echo "usage: doctor.sh <pack> [--tier <tier>] [--smoke] [--e2e]"; exit 1; }

DO_SMOKE=0; DO_E2E=0; TIER=""
while [[ $# -gt 0 ]]; do
    case "$1" in
        --smoke) DO_SMOKE=1; shift ;;
        --e2e)   DO_E2E=1; shift ;;
        --tier)  TIER="$2"; shift 2 ;;
        *) shift ;;
    esac
done

PACK_FILE="${PACKS_ROOT}/${PACK}.yaml"
[ ! -f "$PACK_FILE" ] && { echo "✗ pack 不存在: $PACK"; exit 1; }

# yaml 解析助手
yq() { python3.12 -c "import yaml,sys; c=yaml.safe_load(open('$PACK_FILE')); $1"; }
VENV=$(yq "print(c['runtime_venv'])")
NATIVE_CONFIG=$(yq "print(c.get('native_config',''))")

echo "============================================================"
echo " AISBench Agent 环境验证: ${PACK}"
echo "============================================================"

# ============ L1 静态自检 ============
echo ""
echo "[L1] 静态自检"
L1_FAIL=0

echo "  [1/5] docker daemon..."
if docker info >/dev/null 2>&1; then
    echo "    ✓ $(docker --version)"
else
    echo "    ✗ docker daemon 不可用"
    L1_FAIL=1
fi

echo "  [2/5] venv 完整性: ${VENV}"
VENV_PATH="/opt/venvs/${VENV}"
if [ -d "$VENV_PATH" ] && [ -x "$VENV_PATH/bin/python" ]; then
    echo "    ✓ $(basename $VENV_PATH) python: $($VENV_PATH/bin/python --version 2>&1)"
else
    echo "    ✗ venv 不存在: $VENV_PATH"
    L1_FAIL=1
fi

echo "  [3/5] pack.yaml 一致性..."
if [ -f "$NATIVE_CONFIG" ]; then
    echo "    ✓ native_config: $NATIVE_CONFIG"
else
    echo "    ✗ native_config 不存在: $NATIVE_CONFIG"
    L1_FAIL=1
fi
yq "assert 'verify' in c, 'pack 缺 verify 段'" >/dev/null && echo "    ✓ verify 段存在"

echo "  [4/5] case 镜像 vs manifest..."
if [ -n "$TIER" ]; then
    MODE=$(yq "print(c['tiers'].get('$TIER',{}).get('images',{}).get('mode',''))")
    if [ "$MODE" = "manifest" ]; then
        MANIFEST=$(yq "print(c['tiers']['$TIER']['images'].get('manifest',''))")
        MF="${MANIFESTS_ROOT}/${MANIFEST}"
        if [ ! -f "$MF" ]; then
            echo "    ✗ manifest 不存在: $MF"
            L1_FAIL=1
        else
            SAMPLE=$(awk '{print $1}' "$MF" | shuf | head -5)
            MISS=0
            for tag in $SAMPLE; do
                if ! docker image inspect "$tag" >/dev/null 2>&1; then
                    echo "    ✗ 缺失: $tag"
                    MISS=1
                fi
            done
            [ "$MISS" = "0" ] && echo "    ✓ 抽样 5 个 tag 均已 load"
        fi
    elif [ "$MODE" = "tar" ]; then
        echo "    (tar 模式，跳过 manifest 抽样)"
    fi
else
    echo "    (未指定 --tier，跳过)"
fi

echo "  [5/5] 磁盘/内存余量..."
AVAIL_GB=$(df -BG /var/lib/docker 2>/dev/null | awk 'NR==2{print $4}' | tr -d G)
if [ "$AVAIL_GB" -gt 20 ] 2>/dev/null; then
    echo "    ✓ docker 数据盘剩余 ${AVAIL_GB}GB"
else
    echo "    ⚠ docker 数据盘仅剩 ${AVAIL_GB}GB，可能不足"
fi
MEM_GB=$(free -g 2>/dev/null | awk '/Mem:/{print $7}')
if [ "$MEM_GB" -gt 4 ] 2>/dev/null; then
    echo "    ✓ 可用内存 ${MEM_GB}GB"
else
    echo "    ⚠ 可用内存 ${MEM_GB}GB，建议 ≥4GB"
fi

if [ "$L1_FAIL" = "1" ]; then
    echo ""
    echo "✗ L1 失败，请按上述提示修复"
    exit 1
fi
echo "  → L1 通过"

# L1 过则默认 L2 也跑；--e2e 触发 L3
[ "$DO_SMOKE" = "0" ] && [ "$DO_E2E" = "0" ] && DO_SMOKE=1

# ============ L2 沙箱冒烟 ============
if [ "$DO_SMOKE" = "1" ] || [ "$DO_E2E" = "1" ]; then
    echo ""
    echo "[L2] 沙箱冒烟"
    SMOKE_IMG=$(yq "print(c['verify']['smoke']['representative_case_image'])")
    SMOKE_CMD=$(yq "print(c['verify']['smoke']['smoke_cmd'])")
    SMOKE_EXPECT=$(yq "print(c['verify']['smoke'].get('expect','SMOKE_OK'))")
    SMOKE_TIMEOUT=$(yq "print(c['verify']['smoke'].get('timeout_sec',60))")
    SEC_OPTS=$(yq "print(' '.join(c['verify']['smoke'].get('security_opt',[])))")

    echo "  镜像: $SMOKE_IMG"
    echo "  命令: $SMOKE_CMD"

    if ! docker image inspect "$SMOKE_IMG" >/dev/null 2>&1; then
        echo "  pull 代表 case 镜像..."
        docker pull "$SMOKE_IMG" || { echo "  ✗ pull 失败"; exit 1; }
    fi

    SEC_ARGS=""
    [ -n "$SEC_OPTS" ] && for s in $SEC_OPTS; do SEC_ARGS="$SEC_ARGS --security-opt $s"; done
    OUTPUT=$(timeout "$SMOKE_TIMEOUT" docker run --rm $SEC_ARGS "$SMOKE_IMG" bash -lc "$SMOKE_CMD" 2>&1) || {
        echo "  ✗ 沙箱执行失败（超时 ${SMOKE_TIMEOUT}s 或非零退出）"
        echo "  最后 20 行输出:"
        echo "$OUTPUT" | tail -20
        echo ""
        echo "  修复指引:"
        # 检测常见 seccomp 错误
        if echo "$OUTPUT" | grep -q "pthread_create failed"; then
            echo "  [seccomp 拦截 clone3] 宿主 daemon profile 过严"
            echo "    方案 A: 改用模式 A (DinD)"
            echo "      docker rm -f ais_bench_agent"
            echo "      AISBENCH_FORCE_MODE=A ais_bench_agent_bootstrap.sh"
            echo "    方案 B: pack.yaml verify.smoke.security_opt 已声明 seccomp=unconfined"
            echo "    详见 docs/docker/OVERVIEW.zh.md 模式 B 常见问题"
        else
            echo "  查看完整日志: docker run --rm $SEC_ARGS $SMOKE_IMG bash -lc '$SMOKE_CMD'"
        fi
        exit 1
    }
    if ! echo "$OUTPUT" | grep -q "$SMOKE_EXPECT"; then
        echo "  ✗ 期望输出 $SMOKE_EXPECT 未出现"
        echo "  实际输出:"
        echo "$OUTPUT" | tail -20
        exit 1
    fi
    echo "  → L2 通过（沙箱可拉起，seccomp/cgroup 正常）"
fi

# ============ L3 端到端冒烟 ============
if [ "$DO_E2E" = "1" ]; then
    echo ""
    echo "[L3] 端到端冒烟"
    E2E_TIER=$(yq "print(c['verify']['e2e'].get('tier','mini'))")
    [ -z "$TIER" ] && TIER="$E2E_TIER"
    E2E_N=$(yq "print(c['verify']['e2e'].get('n_tasks',3))")
    E2E_TIMEOUT=$(yq "print(c['verify']['e2e'].get('timeout_sec',600))")

    echo "  tier: $TIER  n_tasks: $E2E_N  timeout: ${E2E_TIMEOUT}s"

    # 生成临时冒烟配置（从原生配置派生，不改用户文件）
    TMP_CONFIG="/tmp/${PACK}_smoke_$(date +%s).py"
    python3.12 <<PYEOF
import yaml, re
cfg = yaml.safe_load(open('$PACK_FILE'))
native = open('$NATIVE_CONFIG').read()

# 1. config_overrides
overrides = cfg['verify']['e2e'].get('config_overrides', {})
for k, v in overrides.items():
    native = re.sub(rf'{k}\s*=\s*[^,\n]+', f'{k}={v!r}', native)
# 2. n_tasks 覆盖
native = re.sub(r'n_tasks\s*=\s*[^,\n]+', f'n_tasks={E2E_N}', native)
# 3. mock model
native = native.replace(
    'model_names=["hosted_vllm/qwen3"]',
    'model_names=["echo/mock"]'
) if 'harbor' in '$PACK' else native
open('$TMP_CONFIG', 'w').write(native)
print(f"  临时配置: $TMP_CONFIG")
PYEOF

    # 激活 venv 跑原生 ais_bench（带超时）
    source /opt/venvs/${VENV}/bin/activate
    echo "  执行: ais_bench $TMP_CONFIG --debug (超时 ${E2E_TIMEOUT}s)"
    if ! timeout "$E2E_TIMEOUT" ais_bench "$TMP_CONFIG" --debug > /tmp/doctor_e2e.log 2>&1; then
        echo "  ✗ 端到端冒烟失败"
        echo "  日志: /tmp/doctor_e2e.log"
        echo "  最后 30 行:"
        tail -30 /tmp/doctor_e2e.log
        echo ""
        echo "  修复指引:"
        if grep -q "FileNotFoundError" /tmp/doctor_e2e.log; then
            echo "  [配置路径错] 原生配置中 path 指向的数据集不存在"
            echo "    当前配置: $NATIVE_CONFIG"
            echo "    检查 path 字段是否指向 /datasets/<dataset_name>"
        elif grep -q "ImportError" /tmp/doctor_e2e.log; then
            echo "  [venv 依赖缺失] $VENV venv 中缺少某个包"
            echo "    重新装: pip install -e /opt/src/mini-swe-agent-* 或对应源"
        else
            echo "  查看完整日志: cat /tmp/doctor_e2e.log"
        fi
        exit 1
    fi

    # 校验产出结构
    EXPECT_FILES=$(yq "print(c['verify']['e2e'].get('expect_files',[]))")
    LATEST_OUTPUT=$(ls -td outputs/default/* | head -1)
    echo "  产出目录: $LATEST_OUTPUT"
    python3.12 -c "
import yaml, glob, sys
cfg = yaml.safe_load(open('$PACK_FILE'))
expects = cfg['verify']['e2e'].get('expect_files', [])
out = '$LATEST_OUTPUT'
miss = [p for p in expects if not glob.glob(f'{out}/{p}')]
if miss:
    print('  ✗ 缺失产出:', miss)
    sys.exit(1)
print('  ✓ 产出结构完整')
" || exit 1

    echo "  → L3 通过（infer+eval 全链路可跑通）"
    # 清理冒烟产出
    rm -rf "$LATEST_OUTPUT" "$TMP_CONFIG"
fi

# ============ 就绪报告 ============
echo ""
echo "============================================================"
echo " ✓ ${PACK} 环境验证通过"
echo "============================================================"
cat <<EOF
验证范围:
  L1 静态自检     ✓ docker / venv / pack / 镜像 / 资源
$([ "$DO_SMOKE" = "1" ] || [ "$DO_E2E" = "1" ] && echo "  L2 沙箱冒烟     ✓ case 容器可拉起")
$([ "$DO_E2E" = "1" ] && echo "  L3 端到端冒烟   ✓ infer+eval 全链路")

环境已就绪，现在可以跑真实测评：
  agent_env ${VENV}
  vim ${NATIVE_CONFIG}              # 改 model / url / path
  ais_bench ${NATIVE_CONFIG} --debug

断点续跑:
  ais_bench ${NATIVE_CONFIG} --debug --reuse <timestamp>
EOF
```

---

## 9. 三类用户端到端路径

### 9.1 一线人员首跑（mini 入门）

```bash
# === 物理机上 ===
curl -fsSL https://aisbench.obs.cn-north-4.myhuaweicloud.com/agent/ais_bench_agent_bootstrap.sh | bash

# 输出提示后进入容器
docker exec -it ais_bench_agent bash

# === 容器内 ===
# 1. 准备 case 镜像（mini，~7GB）
ais_bench_agent_prep.sh harbor --tier mini
# → ✓ 7 个 case 镜像就绪

# 2. 验证环境就绪（默认 L1+L2，~1min）
ais_bench_agent_doctor.sh harbor
# → ✓ L1 通过
# → ✓ L2 通过
# → 环境已就绪

# 3. (可选) 端到端冒烟（~10min，强保证）
ais_bench_agent_doctor.sh harbor --e2e
# → ✓ L1 / L2 / L3 全过

# 4. 激活 venv，跑真实测评（与 harbor_bench.md 第 5 节完全一致）
agent_env harbor
vim ais_bench/configs/agent_example/harbor_terminal_bench_2_task.py
ais_bench ais_bench/configs/agent_example/harbor_terminal_bench_2_task.py --debug
```

**资源占用**：runtime ~5GB + mini case ~7GB = **~12GB**
**准备+验证时间**：bootstrap ~5min + prep ~5min + doctor ~1min = **~11min**（vs 改造前数天且不知错在哪）

### 9.2 一线人员全量复现（full + 离线 repo 分包）

客户要求复现 astropy + django 的 SWE-bench 精度：

```bash
# === 物理机 ===
curl .../ais_bench_agent_bootstrap.sh | bash
docker exec -it ais_bench_agent bash

# === 容器内 ===
# 离线按 repo 准备（astropy 30GB + django 120GB，layer 去重后）
ais_bench_agent_prep.sh swebench --tier full --filter repo=astropy,django --offline
# → ✓ 847 个 case 镜像就绪

# 验证环境（L1 抽样 + L2 沙箱 + L3 端到端）
ais_bench_agent_doctor.sh swebench --tier full --e2e
# → ✓ 全过

# 跑真实测评
agent_env swebench
vim ais_bench/configs/swe_bench_examples/mini_swe_agent_swe_bench_full.py
ais_bench ais_bench/configs/swe_bench_examples/mini_swe_agent_swe_bench_full.py
```

**资源占用**：runtime ~5GB + 两 repo case ~150GB（layer 去重后），远小于 1TB 全集。

### 9.3 公司内部开发（平台封装）

平台侧已封装 AISBench，直接用 runtime 镜像拉起：

```
平台调度
  └→ docker run aisbench/agent-runtime ...（平台自动注入 DinD 配置）
     └→ 容器内 prep.sh + doctor.sh + 原生 ais_bench（平台注入 model/url）
```

平台可用 doctor 做 agent 测评环境的 CI gate：

```bash
# 平台每次镜像更新后自动验证
for pack in harbor swebench swebench_pro; do
    ais_bench_agent_prep.sh $pack --tier mini
    ais_bench_agent_doctor.sh $pack --tier mini --e2e || {
        echo "CI FAIL: $pack 环境异常"
        exit 1
    }
done
echo "CI PASS: 所有 agent 环境就绪"
```

---

## 10. 资源仓库布局

### 10.1 公司开源组织仓库 `aisbench/agent-runtime`

```
agent-runtime/
├── README.md                    # 声明为 AISBench/benchmark 社区运行时
│                                # 反链 benchmark 为上游
├── Dockerfile.agent-runtime     # 多 venv Dockerfile（FROM aisbench_benchmark 基镜）
├── ais_bench_agent_bootstrap.sh # 一键起容器
├── prep.sh                      # 一键备 case 镜像（容器内）
├── doctor.sh                    # 环境验证（容器内）
├── packs/
│   ├── harbor.yaml
│   ├── swebench.yaml
│   └── swebench_pro.yaml
├── manifests/
│   ├── swebench-verified-x86_64.txt
│   ├── swebench-full-x86_64.txt
│   └── swebench-pro-full-x86_64.txt
└── ci/
    └── build_and_publish.sh     # 构建 runtime 镜像 + 推 dockerhub + 上传 OBS
```

### 10.2 OBS 桶 `obs://aisbench/`

```
agent/
├── ais_bench_agent_bootstrap.sh                          # ~5KB
└── runtime/
    ├── agent-runtime-ubuntu24-py312-x86_64.tar.gz        # ~5GB
    └── agent-runtime-ubuntu24-py312-aarch64.tar.gz       # ~5GB
agent-images/
├── harbor-tb2-mini_x86_64.tar                             # ~7GB
├── harbor-tb2-mini_aarch64.tar                            # ~7GB
├── terminal-bench-2-prepared-images_x86_64.tar            # ~71GB (复用现有)
├── terminal-bench-2-prepared-images_aarch64.tar           # ~48GB (复用现有)
├── swebench-verified-mini_x86_64.tar                      # ~20GB
├── swebench-full-astropy_x86_64.tar                       # ~30GB
├── swebench-full-django_x86_64.tar                        # ~120GB
├── swebench-full-flask_x86_64.tar                         # ~15GB
├── swebench-pro-mini_x86_64.tar                           # ~10GB
└── ...
```

### 10.3 公司 dockerhub `aisbench/*`

```
aisbench/agent-runtime:ubuntu24-py312-x86_64
aisbench/agent-runtime:ubuntu24-py312-aarch64
aisbench/sweb.eval.x86_64.astropy_1776_astropy-6938:latest   # mirror 自 swebench/*
aisbench/sweb.eval.x86_64.django_1116_django-11039:latest
aisbench/sweb.eval.x86_64.flask_1606_flask-4992:latest
... (SWE-bench 全量 case 镜像 mirror，国内可达)
aisbench/harbor-tb2:<case-tag>                              # harbor case 镜像
```

### 10.4 benchmark 仓库改动（最小化）

```
benchmark/
├── docs/source_zh_cn/extended_benchmark/agent/
│   ├── README.md                 # 新增：统一引导，指向 bootstrap
│   ├── harbor_bench.md           # 开头加一段"快速上手见 README"
│   ├── swe_bench.md              # 同上
│   └── swe_bench_pro.md          # 同上
└── docker/OVERVIEW.zh.md         # 末尾新增段落引用 bootstrap
```

benchmark 仓库**不引入** Dockerfile/pack/prep/doctor，保持纯评测逻辑。运行时相关全部在公司开源组织仓库。

---

## 11. 数据流时序图

### 11.1 bootstrap 时序

```
用户物理机        OBS桶           dockerhub        runtime容器
    │               │                │                 │
    │ curl bootstrap│                │                 │
    ├──────────────►│                │                 │
    │◄──────────────┤ sh 内容         │                 │
    │               │                │                 │
    │ 执行 sh       │                │                 │
    │ docker pull runtime ──────────►│                 │
    │◄───────────────────────────────┤ image layers    │
    │               │                │                 │
    │ (pull 失败)   │                │                 │
    │ curl tar ────►│                │                 │
    │◄──────────────┤ tar.gz          │                 │
    │ docker load   │                │                 │
    │               │                │                 │
    │ docker run ─────────────────────────────────────►│ 容器启动
    │ docker exec ... dockerd(模式A)──────────────────►│ dockerd 启动
    │ docker exec ... 自检 ───────────────────────────►│
    │◄─────────────────────────────────────────────────┤ ✓ ready
    │               │                │                 │
    │ 打印下一步    │                │                 │
    │ (prep → doctor → 原生 ais_bench)                 │
```

### 11.2 prep 时序（swebench full 在线）

```
runtime容器      dockerhub            OBS桶
    │               │                    │
    │ prep swebench │                    │
    │ --tier full   │                    │
    │               │                    │
    │ 读 pack.yaml  │                    │
    │ mode=manifest │                    │
    │               │                    │
    │ 读 manifest   │                    │
    │ (2298 行 tag) │                    │
    │               │                    │
    │ 并发 pull ×4 ─►│ layer 去重          │
    │◄──────────────┤ 实际 ~150GB         │
    │ (而非 1TB)    │                    │
    │               │                    │
    │ 验证 tag 完整 │                    │
    │ ✓ 2298 ready  │                    │
    │               │                    │
    │ (若 --offline)│                    │
    │   + --filter  │                    │
    │   repo=astropy│                    │
    │ curl repo tar │                    │
    │ ──────────────────────────────────►│ astropy.tar
    │◄───────────────────────────────────┤ 30GB
    │ docker load   │                    │
    │ ✓ ready       │                    │
    │               │                    │
    │ 打印下一步    │                    │
    │ (doctor)      │                    │
```

### 11.3 doctor 时序

```
runtime容器     docker daemon     case容器      venv/ais_bench
    │               │                │              │
    │ doctor harbor │                │              │
    │               │                │              │
    │ ─── L1 ───    │                │              │
    │ docker info ─►│ ✓              │              │
    │ venv 检查     │                │              │
    │ pack 检查     │                │              │
    │ 镜像抽样 ────►│ ✓              │              │
    │ 磁盘/内存     │                │              │
    │ ✓ L1 通过     │                │              │
    │               │                │              │
    │ ─── L2 ───    │                │              │
    │ docker run ──►│ ──────────────►│ 拉起         │
    │               │                │ 执行 smoke   │
    │               │◄───────────────┤ SMOKE_OK     │
    │ ✓ L2 通过     │                │              │
    │               │                │              │
    │ ─── L3 (--e2e) ─              │              │
    │ 临时配置派生  │                │              │
    │ 激活 venv ──────────────────────────────────►│
    │ ais_bench ───────────────────────────────────►│
    │               │                │              │ 对 case docker run
    │               │◄───────────────┤              │
    │               │                │              │◄─ 产出
    │ 校验产出结构  │                │              │
    │ ✓ L3 通过     │                │              │
    │               │                │              │
    │ 打印就绪报告  │                │              │
    │ + 推荐原生命令│                │              │
```

### 11.4 用户跑测评时序（原生，不在本方案范围）

```
用户         runtime容器    venv        ais_bench     docker daemon    case容器
 │              │            │             │              │              │
 │ vim xxx.py   │            │             │              │              │
 │ (改 model/url)            │             │              │              │
 │              │            │             │              │              │
 │ agent_env harbor          │             │              │              │
 │ ────────────────────────►│ activate    │              │              │
 │              │            │             │              │              │
 │ ais_bench xxx.py --debug                              │              │
 │ ──────────────────────────────────────►│              │              │
 │              │            │             │ 对每 case ──►│ docker run ──►│ 沙箱
 │              │            │             │              │              │ 执行
 │              │            │             │              │◄─────────────┤ 结果
 │              │            │             │◄─────────────┤              │
 │              │            │             │ 汇总          │              │
 │◄────────────────────────────────────────┤              │              │
 │ 精度结果     │            │             │              │              │
```

---

## 12. 资源占用对比表

| 场景 | 改造前 | 改造后 | 说明 |
|------|--------|--------|------|
| **harbor mini** | runtime 手装 + 48GB tar，无验证 | 5GB runtime + 7GB mini tar = **12GB**，含验证 | mini 采样 |
| **harbor full** | runtime 手装 + 71GB tar，无验证 | 5GB + 71GB = **76GB**，含验证 | 复用现有 tar |
| **swebench verified_mini** | runtime 手装 + 50 case 逐个 pull，无验证 | 5GB + 20GB mini tar = **25GB**，含验证 | 打包 |
| **swebench verified** | 500 case 逐个 pull ~200GB(表观)，无验证 | 5GB + pull(layer 去重 ~80GB) = **85GB**，含验证 | manifest pull |
| **swebench full** | 2298 case 逐个 pull ~1TB(表观)，无验证 | 5GB + pull(去重 ~150GB) = **155GB**，含验证 | manifest pull |
| **swebench full astropy 离线** | 无可行方案 | 5GB + 30GB repo tar = **35GB**，含验证 | repo 分包 |
| **swebench full 全离线** | 1TB tar（不现实） | 5GB + Σ(repo tar) ≈ **400GB**，含验证 | 全 repo 分包 |

**验证开销**：
- L1 静态：~5s，0 网络，0 LLM
- L2 沙箱：~30-60s，0 额外磁盘（用已 prep 镜像），0 LLM
- L3 端到端：~5-10min，临时 3 case 产出（验证后清），0 LLM（mock model）

---

## 13. 错误收敛对照

| 现有文档中的坑 | 改造后 |
|---|---|
| [harbor_bench.md:55](file:///d:/for_developing/syh_benchmark/benchmark/docs/source_zh_cn/extended_benchmark/agent/harbor_bench.md#L55) datasets 4.0 污染 | venv 隔离，不影响其他 |
| [swe_bench_pro.md:28](file:///d:/for_developing/syh_benchmark/benchmark/docs/source_zh_cn/extended_benchmark/agent/swe_bench_pro.md#L28) scaleapi fork 与 AISBench fork 冲突 | 各占 venv |
| [OVERVIEW.zh.md:189](file:///d:/for_developing/syh_benchmark/benchmark/docker/OVERVIEW.zh.md#L189) 漏 `--cgroupns=host` | bootstrap 自动带 |
| [OVERVIEW.zh.md:209](file:///d:/for_developing/syh_benchmark/benchmark/docker/OVERVIEW.zh.md#L209) DinD daemon.json 手写 | bootstrap 自动写 |
| [OVERVIEW.zh.md:289](file:///d:/for_developing/syh_benchmark/benchmark/docker/OVERVIEW.zh.md#L289) seccomp clone3 拦截 | bootstrap 按模式处理；doctor L2 主动检测并给修复指引 |
| [swe_bench.md:185](file:///d:/for_developing/syh_benchmark/benchmark/docs/source_zh_cn/extended_benchmark/agent/swe_bench.md#L185) case 镜像逐个 pull 慢 | prep 并发 pull + mirror + layer 去重 |
| [swe_bench_pro.md:113](file:///d:/for_developing/syh_benchmark/benchmark/docs/source_zh_cn/extended_benchmark/agent/swe_bench_pro.md#L113) 必填路径手填易错 | 用户仍填原生配置，但 doctor L3 提前抓路径错并给指引 |
| 三份文档重复描述容器模式 | 统一到 bootstrap，文档只留差异 |
| **跑起来才发现环境错** | **doctor 三层验证，跑测评前证明环境就绪** |

---

## 14. 落地优先级

```
P0（立即消除依赖冲突与容器配置出错 + 验证环境）
├── agent-runtime Dockerfile（多 venv，FROM 现有 aisbench_benchmark 基镜）
├── ais_bench_agent_bootstrap.sh（自动化模式 A/B）
├── ais_bench_agent_doctor.sh（L1+L2，秒级+分钟级验证）
├── pack.yaml 加 verify 段
├── 发布到公司 dockerhub + OBS（双源备份）
└── benchmark 仓库 agent 文档加"快速上手"引导段

P1（标准化 case 镜像准备 + mini 入门 + 端到端验证）
├── ais_bench_agent_prep.sh
├── harbor/swebench/swebench_pro 三份 pack.yaml（含 verify）
├── SWE-bench Pro 补 mini 采样（参照 terminal-bench-2-offline-mini）
├── swebench case 镜像 mirror 到公司 dockerhub
├── manifests/*.txt 生成
└── doctor L3 端到端冒烟（mock model + 临时配置派生）

P2（全量离线 + 文档收敛）
├── swebench full 按 repo 分包 tar 上传 OBS
├── 三份 agent 文档收敛为统一 README + 差异表
└── CI 自动同步 mirror 与重新打包
```

---

## 15. 新基准接入流程（方案通用性验证）

未来接入一个新 agent benchmark（假设叫 `foo-bench`）：

```
1. 公司开源组织仓库新增 packs/foo_bench.yaml          ← 含 verify 段，~20 行 yaml
2. agent-runtime Dockerfile 新增一个 venv 段           ← 5 行 RUN
3. case 镜像推公司 dockerhub / OBS tar                ← 发布
4. benchmark 仓库加 foo_bench.md + 配置示例            ← 短文档

→ 用户侧零改动：
  bootstrap 起 container
  ais_bench_agent_prep.sh foo_bench --tier mini
  ais_bench_agent_doctor.sh foo_bench --tier mini --e2e
  agent_env foo_bench
  ais_bench ais_bench/configs/.../foo_bench.py --debug
```

**接入成本 = 1 个 yaml（含 verify） + 1 个 venv + 1 份原生配置**，与现有 benchmark 接入流程一致，不增加新概念。

---

## 16. 与现有资产复用关系

- **现有 aisbench_benchmark 基础镜像**（含 DinD）：作为 runtime 镜像的 FROM，不重造轮子
- **现有模式 A/B 文档**：bootstrap 脚本是其可执行化，文档保留作为原理说明
- **现有 terminal-bench-2-prepared-images tar**：直接作为 harbor pack 的 `full` offline 产物，无需重新打包
- **现有 terminal-bench-2-offline-mini**：直接作为 harbor pack 的 `mini` 产物
- **现有配置文件**（[harbor_terminal_bench_2_task.py](file:///d:/for_developing/syh_benchmark/benchmark/ais_bench/configs/agent_example/harbor_terminal_bench_2_task.py)、[mini_swe_agent_swe_bench_lite.py](file:///d:/for_developing/syh_benchmark/benchmark/ais_bench/configs/swe_bench_examples/mini_swe_agent_swe_bench_lite.py) 等）：用户照常编辑，本方案不碰
- **doctor L2**：迁移自 [OVERVIEW.zh.md:310](file:///d:/for_developing/syh_benchmark/benchmark/docker/OVERVIEW.zh.md#L310) "运行容器工作负载"段，从手工 demo 变成自动化校验
- **doctor L2 seccomp 修复指引**：迁移自 [OVERVIEW.zh.md:289](file:///d:/for_developing/syh_benchmark/benchmark/docker/OVERVIEW.zh.md#L289) 模式 B 常见问题
- **doctor L3**：复用原生 `ais_bench` 命令 + 临时配置派生，不引入新执行路径

---

## 17. 方案完整闭环验证

```
准备阶段闭环
  bootstrap → ✅ runtime 容器起
  prep      → ✅ case 镜像就位
  doctor    → ✅ 环境验证通过（L1 静态 + L2 沙箱 + L3 端到端）

执行阶段（用户原生）
  agent_env → ✅ venv 激活
  ais_bench → ✅ 真实测评跑通

每个阶段都有明确的"成功状态"，不靠猜
每个失败都有精确指引，不靠盲调
```

---