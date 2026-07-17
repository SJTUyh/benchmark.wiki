# AISBench Agent 测评环境一键准备方案 — 架构梳理

## 一、方案定位

本方案是 [benchmark 核心评测逻辑](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/README.md#L5) 的**社区运行时补充**：只负责把 runtime 容器准备好，跑测评仍用原生 `ais_bench` 命令，原理与各 benchmark 文档完全一致。

## 二、主要架构（四层分工）

```
┌─────────────────────────────────────────────────────────────┐
│  物理机（用户侧）                                            │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ ais_bench_agent_bootstrap.sh  ← 用户唯一入口         │    │
│  │  • 探测 docker/cgroup/arch → 自动选 DinD(A)/Socket(B)│    │
│  │  • docker pull / OBS tar 回退 / --runtime-tar 离线   │    │
│  │  • docker run --privileged --cgroupns=host ...       │    │
│  │  • --datasets 挂载 + 注入 AISBENCH_AGENT_DATASET_PATH│    │
│  │  • --case-tar 自动 docker cp + docker load           │    │
│  └─────────────────────────────────────────────────────┘    │
│                          ↓ docker exec                       │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  runtime 容器（agent-runtime 镜像）                          │
│  基镜像: aisbench_benchmark (已含 docker engine + ais_bench) │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Layer 1: 多 venv 隔离（Dockerfile.agent-runtime）    │    │
│  │   /opt/venvs/harbor        ← harbor==0.6.1           │    │
│  │   /opt/venvs/swebench      ← AISBench fork mini-swe  │    │
│  │   /opt/venvs/swebench_pro  ← scaleapi fork mini-swe  │    │
│  │   每个 venv: --system-site-packages --copies          │    │
│  │            + ais_bench wrapper (shebang→venv python)  │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │ Layer 2: pack 元数据  /opt/agent-resources/packs/    │    │
│  │   harbor.yaml / swebench.yaml / swebench_pro.yaml    │    │
│  │   (name / runtime_venv / native_config / native_doc) │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │ Layer 3: 补丁  patches/harbor_compose_patch.py       │    │
│  │   build 期给 harbor compose 加 seccomp=unconfined    │    │
│  │   + network_mode=host                                │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │ Layer 4: doctor.sh / agent_env 便捷函数              │    │
│  │   L1 静态自检（秒级）：docker / venv / pack / 资源   │    │
│  │   agent_env harbor|swebench|swebench_pro             │    │
│  └─────────────────────────────────────────────────────┘    │
│                          ↓                                    │
│  原生 ais_bench 命令跑测评（不在本方案管辖范围）              │
└─────────────────────────────────────────────────────────────┘
```

## 三、关键设计点

| 设计点 | 实现 | 解决的痛点 |
|---|---|---|
| **venv 隔离** | 三个独立 venv + `--system-site-packages --copies` | harbor 升 datasets 4.0+ / 两个 mini-swe-agent fork 同包名冲突 |
| **ais_bench wrapper** | 每个 venv/bin 下放 shebang 指向 venv python 的 wrapper | subprocess 启动系统 python 找不到 venv-local 包的坑 |
| **模式 A/B 自动选择** | [bootstrap.sh](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/ais_bench_agent_bootstrap.sh#L215-L232) 按 docker 版本 + cgroup 类型自动判 | DinD/Socket 易错配 |
| **CLI 参数化** | `--datasets / --runtime-tar / --case-tar / --mode / --container-name / --host-path` | 替代环境变量，显式可复现 |
| **数据集路径注入** | 首个 `--datasets` → `AISBENCH_AGENT_DATASET_PATH` env var | 原生配置 `path` 字段无需 vim 改 |
| **刻意不预置** | 数据集 / case 镜像不烤入 runtime 镜像 | 71GB case 集频繁过期问题 |
| **doctor 静态自检** | [doctor.sh](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/doctor.sh#L84-L127) L1 检查 docker/venv/pack/磁盘内存 | 跑前秒级验证，避免跑到一半才报错 |
| **离线三档** | pull → OBS tar 回退 → `--runtime-tar` 完全离线 | 内网/隔离环境部署 |

需要获取官方 Harbor 文档来对比"从物理机从头部署"的原始方案。
        

# AISBench Agent 测评环境：一键方案 vs 从物理机无 DinD 能力从头部署

## 一、起点设定

**物理机初始状态**：已装 docker（≥ 20.10 或更低），但**无 docker-in-docker 能力**——即没有在容器内起 dockerd、也没有为 agent 测评准备过任何隔离环境。从这开始到能跑出第一行 `ais_bench` 评测结果，两条路径的对比。

## 二、原始从头部署路径（基于 [harbor_bench.md](file:///d:/for_developing/syh_benchmark/benchmark/docs/source_zh_cn/extended_benchmark/agent/harbor_bench.md#L95-L256) + [OVERVIEW.zh.md 模式 A/B](file:///d:/for_developing/syh_benchmark/benchmark/docker/OVERVIEW.zh.md#L167-L330)）

```
物理机（docker ≥ 20.10）
  │
  ├─ [A] 源码安装路径（2.1）
  │    1. 装 python3.12 运行环境
  │    2. 装 AISBench（按 install.md）
  │    3. pip install harbor==0.6.1   ← 会污染 datasets 4.0+
  │    4. 跑其他数据集需手动降级 datasets
  │
  └─ [B] 容器内安装路径（2.2 + OVERVIEW 模式 A/B）
       1. docker pull aisbench_benchmark:...py312... 镜像
       2. 手动判断模式 A/B（读 OVERVIEW.zh.md "如何选择"）
       3. 模式 A：
          - docker run --privileged --cgroupns=host --net=host --ipc=host ...
          - docker exec 进容器
          - 手动写 /etc/docker/daemon.json（cgroupfs + vfs）
          - nohup dockerd & + 等 socket 就绪
       3'. 模式 B：
          - 手动 mkdir HOST_PATH
          - docker run tmp_extract + docker cp /benchmark → HOST_PATH + docker rm
          - docker run --privileged -v /var/run/docker.sock ... -v HOST_PATH ...
          - docker exec + pip install -e ./ --no-deps 重链 ais_bench
       4. pip install harbor==0.6.1 --break-system-packages
       5. 手动 vim harbor/environments/docker/docker-compose-base.yaml
          加 security_opt: seccomp=unconfined + network_mode: host
          （模式 B 必需，否则 OpenBLAS 报 clone3 EPERM）
       6. docker load -i terminal-bench-2-prepared-images_*.tar  (48-71GB)
          · 源码安装：在物理机 load
          · 模式 A：进容器 load
          · 模式 B：在物理机 load
       7. vim harbor_terminal_bench_2_task.py 改 path 字段为数据集绝对路径
       8. vim 改 model_names / api_base
       9. ais_bench ... --debug
       (无环境验证步骤，跑到一半报错才知道哪步漏了)
```

**主要痛点**：
- 第 4 步装 harbor 会污染 datasets，影响其他数据集测评
- 第 2 步模式选择需读懂 OVERVIEW.zh.md，漏 `--cgroupns=host` 或 `daemon.json` 会跑到一半报错
- 第 5 步 seccomp 问题在模式 B 下跑到 OpenBLAS 初始化才暴露
- 第 7 步每换一个数据集都要重新 vim 改 path
- 第 6 步 48-71GB tar 在物理机/容器内 load，位置容易搞错
- 多 benchmark（harbor / swebench / swebench_pro）之间依赖冲突需各自独立环境，从头来一遍

## 三、一键方案路径（基于 [bootstrap.sh](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/ais_bench_agent_bootstrap.sh)）

```
物理机（docker ≥ 20.10 或更低都兼容）
  │
  ├─ 1. 准备数据集目录（git clone terminal-bench-2-offline-mini）
  ├─ 2. 准备 case tar（wget OBS 上的 prepared-images tar）
  ├─ 3. curl bootstrap.sh | bash -s -- \
  │        --datasets <数据集完整路径> \
  │        --case-tar  <case tar 路径>
  │     脚本自动完成 6 步：
  │     [1/6] 探测 docker/cgroup/arch
  │     [2/6] 自动选 DinD(A)/Socket(B)（按 docker 版本 + cgroup 类型）
  │     [3/6] 拉 runtime 镜像（pull → OBS tar 回退 → --runtime-tar 离线）
  │     [4/6] docker run（自动带 --privileged/--cgroupns=host + 挂载数据集
  │           + 注入 AISBENCH_AGENT_DATASET_PATH env var）
  │     [5/6] 容器内自动配置 docker（模式 A 写 daemon.json + nohup dockerd；
  │           模式 B 重链 ais_bench）
  │     [6/6] case tar 自动 docker cp + docker load（支持多文件/目录）
  │     [7/7] 自检（docker/venv/pack + 数据集挂载可见性）
  │
  ├─ 4. docker exec -it ais_bench_agent bash
  ├─ 5. ais_bench_agent_doctor.sh harbor   ← L1 秒级自检 + 失败给修复指引
  ├─ 6. vim 仅改 model_names / api_base（path 已自动从 env var 读）
  └─ 7. agent_env harbor && ais_bench ... --debug
```

## 四、逐项对比

| 维度 | 原始从头部署 | 一键方案 |
|---|---|---|
| **依赖隔离** | harbor==0.6.1 装在主环境，强制升 datasets 4.0+，污染其他数据集测评 | runtime 镜像内 `/opt/venvs/harbor` 独立 venv，`--system-site-packages --copies` 隔离 |
| **多 benchmark 共存** | harbor / swebench / swebench_pro 各自冲突（两个 mini-swe-agent fork 同包名），需手动分开环境 | 一个镜像内 3 个 venv 并存，`agent_env <name>` 切换 |
| **subprocess 坑** | 未处理：venv python 是 symlink 丢身份 / `sys.executable` 落到系统 python 找不到 venv-local 包 | Dockerfile 详注三层坑 + 每 venv 放 `ais_bench` wrapper（shebang 指向 venv python） |
| **模式 A/B 选择** | 用户读 OVERVIEW.zh.md "如何选择" 章节自行判断 | [bootstrap.sh:215-232](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/ais_bench_agent_bootstrap.sh#L215-L232) 按 `DOCKER_MAJOR + CGROUP_TYPE` 自动判 |
| **`--cgroupns=host`** | 漏配会跑到一半报 `cannot enter cgroupv2 ... invalid state` | 模式 A 自动带 |
| **`daemon.json`** | 模式 A 需手动写 `cgroupfs + vfs`，否则 DinD 在 cgroup v2 起不来 | [bootstrap.sh:343-363](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/ais_bench_agent_bootstrap.sh#L343-L363) 自动写 + 启动 dockerd + 等 socket |
| **模式 B 的 `docker cp /benchmark`** | 用户手动 `docker run tmp_extract` + `docker cp` + `docker rm` 三步 | 自动完成 |
| **模式 B 重链 ais_bench** | 用户手动 `pip install -e ./ --no-deps --break-system-packages` | 自动执行 |
| **seccomp 问题**（模式 B） | 跑到 OpenBLAS 初始化才报 `pthread_create failed: Operation not permitted`，用户需自行定位到 clone3 被拦截，再 vim compose 模板 | build 期 [harbor_compose_patch.py](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/patches/harbor_compose_patch.py) 自动 patch `seccomp=unconfined + network_mode=host`，构建脚本会校验 |
| **数据集 path 配置** | 每换一个数据集都要 `vim harbor_terminal_bench_2_task.py` 改 path | `--datasets <完整路径>` → env var `AISBENCH_AGENT_DATASET_PATH` 自动注入，原生配置直接读，**path 字段无需改** |
| **case 镜像加载** | 48-71GB tar，源码装在物理机 load / 模式 A 进容器 load / 模式 B 物理机 load，位置易搞错 | `--case-tar` 自动 `docker cp` 进容器 + `docker load`，支持文件/目录/多次 |
| **runtime 镜像获取** | `docker pull aisbench_benchmark:...` 一档 | 三档回退：`docker pull` → OBS tar 下载 → `--runtime-tar` 完全离线 |
| **离线部署** | 内网机需自行解决镜像获取，无统一入口 | `--runtime-tar` + `--case-tar` 任意组合，零外网请求 |
| **跑前验证** | 无，跑到一半报错才知道哪步漏 | [doctor.sh](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/doctor.sh) L1 秒级自检 docker/venv/pack/磁盘内存 + 失败给精确修复指引 |
| **可复现性** | 依赖用户记忆/笔记，模式选择、daemon.json、seccomp patch 都靠手动 | `--runtime-image <tag>` 锁版本，配置全 CLI 参数化 |
| **多机/多 runtime** | 容器名冲突手动管 | `--container-name` 区分 |
| **学习曲线** | 需读 harbor_bench.md（409 行）+ OVERVIEW.zh.md 模式 A/B（~170 行）+ 自行处理冲突 | README 一份 + 6 步快速入门，跑测评仍走原生 `ais_bench` |
| **`/opt` 不可写环境** | 模式 B 默认 `/opt/ais_bench_agent`，不可写时用户自行排查 | `--host-path` 显式改写 |
| **切换数据集/case 集** | 销毁容器 + 重走上面 9 步 | `docker rm -f` + 重跑 bootstrap（一条命令） |

## 五、核心差异总结

**原始从头部署**把"环境准备"这件事完全留给用户：依赖冲突自己处理、模式选择自己读文档、`daemon.json` 自己写、seccomp patch 自己加、数据集 path 自己 vim、case 镜像 load 位置自己判断、跑前没有任何验证。每个坑都要跑到测评报错才暴露，debug 成本高。

**一键方案**的本质是把 [OVERVIEW.zh.md 模式 A/B](file:///d:/for_developing/syh_benchmark/benchmark/docker/OVERVIEW.zh.md#L167-L330) 那一章的手动步骤 + [harbor_bench.md](file:///d:/for_developing/syh_benchmark/benchmark/docs/source_zh_cn/extended_benchmark/agent/harbor_bench.md) 第 2-5 节的环境配置，**固化成 bootstrap 脚本 + 分层 runtime 镜像 + doctor 自检**三件事：

1. **bootstrap.sh** 收敛模式选择 / daemon 配置 / 数据集挂载 / case 加载 / 离线回退为单一入口
2. **Dockerfile.agent-runtime** 把依赖隔离 / subprocess 坑 / seccomp patch 在 build 期一次解决，用户拿到的镜像就是"配好的"
3. **doctor.sh** 把"跑到一半才报错"压成"跑前秒级自检"

**不接管的部分**（刻意保留）：跑测评仍用原生 `ais_bench` 命令、数据集和 case 镜像不烤入镜像（避免 71GB 频繁过期）、`model_names/api_base` 仍需用户 vim 改。这与原始方案完全一致，不引入新概念。