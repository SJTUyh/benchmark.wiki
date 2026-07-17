我将并行读取该目录下的核心实现文件来梳理架构。
        
            
toolName: view_files
            
status: success
          
            
filePath: d:\for_developing\syh_benchmark\benchmark\docker\agent_runtime\README.md
          

        
            
toolName: view_files
            
status: success
          
            
filePath: d:\for_developing\syh_benchmark\benchmark\docker\agent_runtime\Dockerfile.agent-runtime
          

        
            
toolName: view_files
            
status: success
          
            
filePath: d:\for_developing\syh_benchmark\benchmark\docker\agent_runtime\ais_bench_agent_bootstrap.sh
          

        
            
toolName: view_files
            
status: success
          
            
filePath: d:\for_developing\syh_benchmark\benchmark\docker\agent_runtime\build_image_agent_runtime.sh
          

        
            
toolName: view_files
            
status: success
          
            
filePath: d:\for_developing\syh_benchmark\benchmark\docker\agent_runtime\doctor.sh
          
我也来看看 `packs` 目录和 `patches`，以便更全面地了解情况。
        
            
toolName: view_files
            
status: success
          
            
filePath: d:\for_developing\syh_benchmark\benchmark\docker\agent_runtime\packs\harbor.yaml
          

        
            
toolName: view_files
            
status: success
          
            
filePath: d:\for_developing\syh_benchmark\benchmark\docker\agent_runtime\packs\swebench.yaml
          

        
            
toolName: view_files
            
status: success
          
            
filePath: d:\for_developing\syh_benchmark\benchmark\docker\agent_runtime\packs\swebench_pro.yaml
          

        
            
toolName: view_files
            
status: success
          
            
filePath: d:\for_developing\syh_benchmark\benchmark\docker\agent_runtime\patches\harbor_compose_patch.py
          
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

## 四、一键方案 vs 从头部署 对比

| 维度 | 从头部署（按各 benchmark 文档手动） | 一键方案（agent_runtime） |
|---|---|---|
| **环境准备入口** | 多份文档（harbor_bench.md / swe_bench.md / swe_bench_pro.md）步骤各异 | 单一入口 `ais_bench_agent_bootstrap.sh`，6 步流程 |
| **依赖冲突处理** | 用户自己在主环境装 harbor / mini-swe-agent，极易污染 | 三个独立 venv 隔离，互不影响 |
| **subprocess 坑** | 用户需自行 debug "venv python 是 symlink 丢身份" / "sys.executable 是系统 python" 问题 | Dockerfile 注释详述三层坑 + ais_bench wrapper 已修 |
| **DinD / Socket 选择** | 用户需读 OVERVIEW.zh.md 自行判断 A/B + 手配 `--cgroupns=host` / daemon.json | 自动按 docker 版本 + cgroup 类型判断 |
| **seccomp 问题** | openEuler/RHEL 严格 profile 拦截 clone3，跑到 OpenBLAS 报错才暴露 | build 期 [harbor_compose_patch.py](file:///d:/for_developing/syh_benchmark/benchmark/docker/agent_runtime/patches/harbor_compose_patch.py) 自动 patch `seccomp=unconfined` |
| **数据集接入** | 用户 vim 改配置 `path` 字段，易错 | `--datasets <完整路径>` → env var 自动注入，**path 字段无需改** |
| **case 镜像加载** | 用户进容器手动 `docker pull` / `docker load` | `--case-tar` 自动 `docker cp` + `docker load`，支持文件/目录/多次 |
| **离线场景** | 用户自行解决镜像获取 | pull → OBS tar → `--runtime-tar` 三档回退 |
| **跑前验证** | 无，跑到一半报错才知 | `ais_bench_agent_doctor.sh <pack>` 秒级 L1 自检 + 精确修复指引 |
| **可复现性** | 依赖用户记忆/笔记 | 显式 `--runtime-image <tag>` 锁版本，配置全 CLI 参数化 |
| **多机/多 runtime** | 容器名冲突需手动管 | `--container-name` 区分 |
| **多 benchmark 切换** | 重新部署环境 | `agent_env harbor|swebench|swebench_pro` 切 venv 即可 |
| **维护负担** | 数据集/case 版本变化时用户重装环境 | runtime 镜像稳定，数据集/case 由用户外挂，不重建镜像 |
| **学习曲线** | 需读懂 3 份 benchmark 文档 + OVERVIEW.zh.md 模式 A/B | README 一份 + 6 步快速入门 |

## 五、一句话总结

一键方案把"依赖隔离 + 容器配置 + 数据集接入 + 离线回退 + 跑前自检"这五件原本散落在多份文档、需用户手动踩坑的事，固化成 **一个 bootstrap 脚本 + 一个分层镜像 + 一个 doctor 自检**，把 agent 测评环境准备从"小时级调试"压到"分钟级起容器"，跑测评仍走原生 `ais_bench`，不引入新概念。