# 基于AISBench（harbor框架）测评claude code + code agent数据集
## 依赖安装
找到一个python 3.12的环境,docker版本大于20.0.0，docker compose版本大于 2.0.0
安装依赖
```bash
git clone https://github.com/AISBench/benchmark.git
cd benchmark
pip3 install -e ./ --no-deps
pip install -r requirements/agent.txt # 过程中会安装好AISBench离线化改造后的harbor
```
## 资源准备
### claude code 离线依赖包准备（目前只支持x86_64,因为网络问题打包比较慢，后续提供aarch64版本的依赖包）
```bash
# terminal-bench 2 & terminal-bench 2.1 涉及
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/others/agent_offline_pack/claude-code/claude-code-debian-13-x86_64.tar.gz --no-check-certificate
# terminal-bench 2 & terminal-bench 2.1 & swebench pro & deepswe 涉及
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/others/agent_offline_pack/claude-code/claude-code-debian-12-x86_64.tar.gz --no-check-certificate
# terminal-bench 2 & terminal-bench 2.1 涉及
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/others/agent_offline_pack/claude-code/claude-code-debian-11-x86_64.tar.gz --no-check-certificate
# terminal-bench 2 & terminal-bench 2.1 涉及
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/others/agent_offline_pack/claude-code/claude-code-ubuntu-24.04-x86_64.tar.gz --no-check-certificate
# terminal-bench 2 & terminal-bench 2.1 & swebench-verified & swebench-multilingual 涉及
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/others/agent_offline_pack/claude-code/claude-code-ubuntu-22.04-x86_64.tar.gz --no-check-certificate
```
将这些镜像统一放到`/path/to/agent-deps/claude-code`文件夹内

### agent数据集准备
#### terminal-bench 2
```bash
git clone https://github.com/AISBench/terminal-bench-2.git
```
#### terminal-bench 2.1
```bash
git clone https://github.com/AISBench/terminal-bench-2.1.git
```
#### swebench-verified
```bash
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/datasets/harbor_adapt_datasets/swebench-verified-offline.zip --no-check-certificate
unzip swebench-verified-offline.zip
mv swebench-verified-offline swebench-verified
```
#### swebench-multilingual
```bash
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/datasets/harbor_adapt_datasets/swebench-multilingual-offline.zip --no-check-certificate
unzip swebench-multilingual-offline.zip
mv swebench-multilingual-offline swebench-multilingual
```
#### swebench-pro
```bash
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/datasets/harbor_adapt_datasets/swebench-pro-offline.zip --no-check-certificate
unzip swebench-pro-offline.zip
mv swebench-pro-offline swebench-pro
```

### agent数据集case镜像准备
#### terminal-bench 2
```bash
# x86_64:
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/terminal-bench-2-images/terminal-bench-2-prepared-images_x86_64.tar --no-check-certificate
docker load -i terminal-bench-2-prepared-images_x86_64.tar
# aarch64:
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/terminal-bench-2-images/terminal-bench-2-prepared-images_aarch64.tar --no-check-certificate
docker load -i terminal-bench-2-prepared-images_aarch64.tar
```
#### terminal-bench 2.1
```bash
# x86_64:
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/terminal-bench-2.1-images/terminal-bench-2.1-images-x86_64.tar --no-check-certificate
docker load -i terminal-bench-2.1-images-x86_64.tar
# aarch64:
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/terminal-bench-2.1-images/terminal-bench-2.1-images-aarch64.tar --no-check-certificate
docker load -i terminal-bench-2.1-images-aarch64.tar
```

#### swebench-verified
```bash
#x86_64:
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/datasets/SWEBenchData/verified.tar --no-check-certificate
docker load -i verified.tar
```

#### swebench-multilingual
```bash
#x86_64:
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/datasets/SWEBenchData/multilingual.tar --no-check-certificate
docker load -i multilingual.tar
```

#### swebench-pro
```bash
#x86_64:
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/swe_bench_pro_mini_images/swe_bench_pro_mini_images.tar.gz --no-check-certificate
docker load -i swe_bench_pro_mini_images.tar.gz
```


## agent测评流程-被测服务是商用API

### 使用AISBench测评
进入benchmark文件夹路径，执行
```shell
api_key={your api key}

ais_bench ais_bench/configs/agent_example/harbor_agent_task.py --mode agent \
  --agent claude-code \
  --model deepseek-v4-flash \
  --api-base https://api.deepseek.com/anthropic \ # 注意必须是athropic格式而不是openai格式
  --agent-deps /path/to/agent-deps/claude-code \ # 放置claude code agent依赖包的路径
  --n-attempts 1 \ # 单次尝试次数
  --timeout-multiplier 6.0 \ # 超时时间倍数
  --ae ANTHROPIC_AUTH_TOKEN=$api_key \
  --ae ANTHROPIC_BASE_URL=
  --ae ANTHROPIC_API_KEY=$api_key \
  --ae CLAUDE_CODE_EFFORT_LEVEL=max \
  --ae CLAUDE_CODE_MAX_OUTPUT_TOKENS=131072 \
  --no-delete \ # terminal-bench 系列必须加，swebench系列不建议加
   -n 16 # 并发数
#   --ae HTTP_PROXY=$proxy \ # 测评阶段的网络代理，terminal-bench 2 & terminal-bench 2.1 涉及测评阶段访问网络
#   --ae HTTPS_PROXY=$proxy \
#   --ae ALL_PROXY=$proxy \
#   --ae all_proxy=$proxy \
#   --ae http_proxy=$proxy \
#   --ae https_proxy=$proxy \
#   --ae NO_PROXY=127.0.0.1,localhost \
#   --ae no_proxy=127.0.0.1,localhost \
```
如果需要配置验证阶段的网络代理需要在配置文件`ais_bench/configs/agent_example/harbor_agent_task.py`中配置
```python
sub_tasks = ["terminal-bench-2-1"]
proxy="{your http proxy}"
for task in sub_tasks:
    datasets.append(
        dict(
            abbr=f'harbor_{task}',
            args=dict(
                # ......
                verifier_env={
                    "http_proxy": proxy,
                    "https_proxy": proxy,
                    "all_proxy": proxy,
                    "no_proxy": "127.0.0.1,localhost",
                    "HTTP_PROXY": proxy,
                    "HTTPS_PROXY": proxy,
                    "ALL_PROXY": proxy,
                    "NO_PROXY": "127.0.0.1,localhost",
                },
                # ......
            ),
        )
    )
```

### 直接使用harbor run测评(仅限claude code)

```shell
# run_harbor.sh
proxy={your http proxy}
api_key={your api key}

harbor run -p /path/to/datasets/terminal-bench-2-1/tasks \ # 放置agent数据集的路径，如果数据集路径内还有一层tasks，需要指定到tasks目录
  --agent claude-code \
  --model deepseek-v4-flash \
  --n-attempts 1 \ # 单次尝试次数
  --timeout-multiplier 6.0 \ # 超时时间倍数
  --agent-deps /path/to/agent-deps/claude-code \ # 放置claude code agent依赖包的路径
  --ae ANTHROPIC_AUTH_TOKEN=$api_key \
  --ae ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic \ # 注意必须是athropic格式而不是openai格式
  --ae ANTHROPIC_API_KEY=$api_key \
  --ae CLAUDE_CODE_EFFORT_LEVEL=max \
  --ae CLAUDE_CODE_MAX_OUTPUT_TOKENS=131072 \
#   --ae HTTP_PROXY=$proxy \ # 测评阶段的网络代理，terminal-bench 2 & terminal-bench 2.1 涉及测评阶段访问网络
#   --ae HTTPS_PROXY=$proxy \
#   --ae ALL_PROXY=$proxy \
#   --ae all_proxy=$proxy \
#   --ae http_proxy=$proxy \
#   --ae https_proxy=$proxy \
#   --ae NO_PROXY=127.0.0.1,localhost \
#   --ae no_proxy=127.0.0.1,localhost \
#   --verifier-env HTTP_PROXY=$proxy \ # 验证阶段的网络代理，terminal-bench 2 & terminal-bench 2.1 涉及验证阶段访问网络
#   --verifier-env HTTPS_PROXY=$proxy \
#   --verifier-env ALL_PROXY=$proxy \
#   --verifier-env all_proxy=$proxy \
#   --verifier-env http_proxy=$proxy \
#   --verifier-env https_proxy=$proxy \
#   --verifier-env NO_PROXY=127.0.0.1,localhost \
#   --verifier-env no_proxy=127.0.0.1,localhost \
#   --host-network \ # 启动的镜像与主机共享网络，建议配置上
  --no-delete \ # terminal-bench 系列必须加，swebench系列不建议加
   -n 16 # 并发数

```
执行 `bash run_harbor.sh`


## agent测评流程-被测推理服务是本地启动的vllm服务
### 使用litellm[proxy]做api映射
claude-code的API格式是遵循athropic格式，vllm很多时候兼容不好，需要使用litellm[proxy]做api映射，将anthropic格式转换为openai格式。
#### 安装litellm
1. 创建一个新的python环境，安装litellm[proxy]
```bash
pip install litellm[proxy]
```

2. 创建一个litellm的yaml `litellm_transport_cfg.yaml`:
```yaml
model_list:
  - model_name: {model_name}             # 对外（claude-code / harbor）看到的模型名
    litellm_params:
      model: hosted_vllm/{model_name}         # 后端走 openai 兼容协议
      api_base: http://xxx.xxx.xxx.xxx:port/v1    # vllm推理服务的 的 OpenAI 端点，见下方探测说明
      api_key: local
      use_responses: false
      temperature: 1             # 可按需设置/强制注入采样参数, 注意claude-code传不了这些，可以在这里传
      top_p: 0.95
      max_tokens: 8192

litellm_settings:
  drop_params: true
```

3. 启动litellm
```bash
pkill -f "litellm --config" || true

export LITELLM_MASTER_KEY=local #

litellm --config ./litellm_transport_cfg.yaml --port 10011  --detailed_debug 2>&1 | tee litellm.log # --port是映射的端口

```

日志大致如下(一开始会卡一会儿)：
```
15:30:53 - LiteLLM:WARNING: get_model_cost_map.py:289 - LiteLLM: Failed to fetch remote model cost map from https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json: [Errno 101] Network is unreachable. Falling back to local backup.
INFO:     Started server process [3455725]
INFO:     Waiting for application startup.
15:31:00 - LiteLLM Proxy:DEBUG: proxy_server.py:914 - litellm.proxy.proxy_server.py::startup() - CHECKING PREMIUM USER - False
15:31:00 - LiteLLM Proxy:DEBUG: proxy_server.py:923 - worker_config: {"model": null, "alias": null, "api_base": null, "api_version": "2025-02-01-preview", "debug": false, "detailed_debug": true, "temperature": null, "max_tokens": null, "request_timeout": null, "max_budget": null, "telemetry": true, "drop_params": false, "add_function_to_prompt": false, "headers": null, "save": false, "config": "./litellm_transport_cfg.yaml", "use_queue": false}

   ██╗     ██╗████████╗███████╗██╗     ██╗     ███╗   ███╗
   ██║     ██║╚══██╔══╝██╔════╝██║     ██║     ████╗ ████║
   ██║     ██║   ██║   █████╗  ██║     ██║     ██╔████╔██║
   ██║     ██║   ██║   ██╔══╝  ██║     ██║     ██║╚██╔╝██║
   ███████╗██║   ██║   ███████╗███████╗███████╗██║ ╚═╝ ██║
   ╚══════╝╚═╝   ╚═╝   ╚══════╝╚══════╝╚══════╝╚═╝     ╚═╝

15:31:00 - LiteLLM Proxy:DEBUG: proxy_server.py:4700 -  setting litellm.drop_params=True
15:31:00 - LiteLLM:DEBUG: utils.py:5241 - checking potential_model_names in litellm.model_cost: {'split_model': 'b5ef6e5bd1cac2c3f41619ba7bf135e334d4b2ee6860b53508cae98505ecb221', 'combined_model_name': 'b5ef6e5bd1cac2c3f41619ba7bf135e334d4b2ee6860b53508cae98505ecb221', 'stripped_model_name': 'b5ef6e5bd1cac2c3f41619ba7bf135e334d4b2ee6860b53508cae98505ecb221', 'combined_stripped_model_name': 'b5ef6e5bd1cac2c3f41619ba7bf135e334d4b2ee6860b53508cae98505ecb221', 'custom_llm_provider': None}
15:31:00 - LiteLLM:DEBUG: utils.py:5551 - Error getting model info: This model isn't mapped yet. Add it here - https://github.com/BerriAI/litellm/blob/main/model_prices_and_context_window.json
15:31:00 - LiteLLM:WARNING: utils.py:2722 - register_model: model=b5ef6e5bd1cac2c3f41619ba7bf135e334d4b2ee6860b53508cae98505ecb221 not in built-in cost map and no prefix/region variant matched; cache cost fields will default to 0. To track cache cost, add cache_creation_input_token_cost and cache_read_input_token_cost to model_info
15:31:00 - LiteLLM:DEBUG: utils.py:2757 - added/updated model=b5ef6e5bd1cac2c3f41619ba7bf135e334d4b2ee6860b53508cae98505ecb221 in litellm.model_cost: b5ef6e5bd1cac2c3f41619ba7bf135e334d4b2ee6860b53508cae98505ecb221
15:31:00 - LiteLLM:DEBUG: utils.py:5241 - checking potential_model_names in litellm.model_cost: {'split_model': 'qwen3', 'combined_model_name': 'hosted_vllm/qwen3', 'stripped_model_name': 'hosted_vllm/qwen3', 'combined_stripped_model_name': 'hosted_vllm/qwen3', 'custom_llm_provider': 'hosted_vllm'}
15:31:00 - LiteLLM:DEBUG: utils.py:5551 - Error getting model info: This model isn't mapped yet. Add it here - https://github.com/BerriAI/litellm/blob/main/model_prices_and_context_window.json
15:31:00 - LiteLLM:WARNING: utils.py:2722 - register_model: model=hosted_vllm/qwen3 not in built-in cost map and no prefix/region variant matched; cache cost fields will default to 0. To track cache cost, add cache_creation_input_token_cost and cache_read_input_token_cost to model_info
15:31:00 - LiteLLM:DEBUG: utils.py:2757 - added/updated model=hosted_vllm/qwen3 in litellm.model_cost: hosted_vllm/qwen3
15:31:00 - LiteLLM Router:DEBUG: router.py:8020 -
Initialized Model List ['qwen3']
15:31:00 - LiteLLM Router:INFO: router.py:943 - Routing strategy: simple-shuffle
15:31:00 - LiteLLM Proxy:DEBUG: proxy_server.py:5150 - Policy engine: no policies in config, skipping
15:31:00 - LiteLLM:DEBUG: logging_callback_manager.py:303 - Custom logger of type SkillsInjectionHook, key: SkillsInjectionHook-max_iterations=10-sandbox_timeout=120-message_logging=True-turn_off_message_logging=False already exists in [<litellm.proxy.hooks.litellm_skills.main.SkillsInjectionHook object at 0x7f7a668b15b0>, <litellm.proxy.hooks.model_max_budget_limiter._PROXY_VirtualKeyModelMaxBudgetLimiter object at 0x7f7a64c4ef90>, <litellm.proxy.hooks.max_budget_limiter._PROXY_MaxBudgetLimiter object at 0x7f7a6454e510>, <litellm.proxy.hooks.parallel_request_limiter_v3._PROXY_MaxParallelRequestsHandler_v3 object at 0x7f7a6460c050>, <litellm.proxy.hooks.cache_control_check._PROXY_CacheControlCheck object at 0x7f7a64b1eba0>, <litellm.proxy.hooks.responses_id_security.ResponsesIDSecurity object at 0x7f7a642884a0>], not adding again..
15:31:00 - LiteLLM Proxy:DEBUG: proxy_server.py:1042 - About to initialize semantic tool filter
15:31:00 - LiteLLM Proxy:DEBUG: proxy_server.py:1045 - litellm_settings keys = ['drop_params']
15:31:00 - LiteLLM Proxy:DEBUG: proxy_server.py:7872 - Semantic tool filter not configured or not enabled, skipping initialization
15:31:00 - LiteLLM Proxy:DEBUG: proxy_server.py:1050 - After semantic tool filter initialization
15:31:00 - LiteLLM Proxy:DEBUG: proxy_server.py:1064 - prisma_client: None
15:31:00 - LiteLLM Proxy:DEBUG: proxy_server.py:8683 - LiteLLM: Pyroscope profiling is disabled (set LITELLM_ENABLE_PYROSCOPE=true to enable).
15:31:00 - LiteLLM Proxy:INFO: proxy_server.py:857 - SESSION REUSE: Created shared aiohttp session for connection pooling (ID: 140163643114848, limit=1000, limit_per_host=500)
15:31:00 - LiteLLM Proxy:DEBUG: hanging_request_check.py:153 - Checking for hanging requests....
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:10011 (Press CTRL+C to quit)

```

### 使用AISBench测评
进入benchmark文件夹路径，执行
```shell


ais_bench ais_bench/configs/agent_example/harbor_agent_task.py --mode agent \
  --agent claude-code \
  --model deepseek-v4-flash \
  --api-base http://127.0.0.1:10011/v1 \ # 端口和litellm中 --port设置的一致
  --agent-deps /path/to/agent-deps/claude-code \ # 放置claude code agent依赖包的路径
  --n-attempts 1 \ # 单次尝试次数
  --timeout-multiplier 6.0 \ # 超时时间倍数
  --ae ANTHROPIC_AUTH_TOKEN=local \ # 与 LITELLM_MASTER_KEY一致
  --ae ANTHROPIC_API_KEY=local \ # 与 LITELLM_MASTER_KEY一致
  --ae CLAUDE_CODE_EFFORT_LEVEL=max \
  --ae CLAUDE_CODE_MAX_OUTPUT_TOKENS=131072 \
  --no-delete \ # terminal-bench 系列必须加，swebench系列不建议加
   -n 16 # 并发数
#   --ae HTTP_PROXY=$proxy \ # 测评阶段的网络代理，terminal-bench 2 & terminal-bench 2.1 涉及测评阶段访问网络
#   --ae HTTPS_PROXY=$proxy \
#   --ae ALL_PROXY=$proxy \
#   --ae all_proxy=$proxy \
#   --ae http_proxy=$proxy \
#   --ae https_proxy=$proxy \
#   --ae NO_PROXY=127.0.0.1,localhost \
#   --ae no_proxy=127.0.0.1,localhost \
```
如果需要配置验证阶段的网络代理需要在配置文件`ais_bench/configs/agent_example/harbor_agent_task.py`中配置
```python
sub_tasks = ["terminal-bench-2-1"]
proxy="{your http proxy}"
for task in sub_tasks:
    datasets.append(
        dict(
            abbr=f'harbor_{task}',
            args=dict(
                # ......
                verifier_env={
                    "http_proxy": proxy,
                    "https_proxy": proxy,
                    "all_proxy": proxy,
                    "no_proxy": "127.0.0.1,localhost",
                    "HTTP_PROXY": proxy,
                    "HTTPS_PROXY": proxy,
                    "ALL_PROXY": proxy,
                    "NO_PROXY": "127.0.0.1,localhost",
                },
                # ......
            ),
        )
    )
```

### 直接使用harbor run测评
```shell
# run_harbor.sh
proxy={your http proxy}

harbor run -p /path/to/datasets/terminal-bench-2-1/tasks \ # 放置agent数据集的路径，如果数据集路径内还有一层tasks，需要指定到tasks目录
  --agent claude-code \
  --model {model_name} \
  --n-attempts 1 \ # 单次尝试次数
  --timeout-multiplier 6.0 \ # 超时时间倍数
  --agent-deps /path/to/agent-deps/claude-code \ # 放置claude code agent依赖包的路径
  --ae ANTHROPIC_AUTH_TOKEN=local \ # 与 LITELLM_MASTER_KEY一致
  --ae ANTHROPIC_BASE_URL=http://127.0.0.1:10011/v1 \ # 端口和litellm中 --port设置的一致
  --ae ANTHROPIC_API_KEY=local \ # 与 LITELLM_MASTER_KEY一致
  --ae CLAUDE_CODE_EFFORT_LEVEL=max \
  --ae CLAUDE_CODE_MAX_OUTPUT_TOKENS=131072 \
#   --ae HTTP_PROXY=$proxy \ # 测评阶段的网络代理，terminal-bench 2 & terminal-bench 2.1 涉及测评阶段访问网络
#   --ae HTTPS_PROXY=$proxy \
#   --ae ALL_PROXY=$proxy \
#   --ae all_proxy=$proxy \
#   --ae http_proxy=$proxy \
#   --ae https_proxy=$proxy \
#   --ae NO_PROXY=127.0.0.1,localhost \
#   --ae no_proxy=127.0.0.1,localhost \
#   --verifier-env HTTP_PROXY=$proxy \ # 验证阶段的网络代理，terminal-bench 2 & terminal-bench 2.1 涉及验证阶段访问网络
#   --verifier-env HTTPS_PROXY=$proxy \
#   --verifier-env ALL_PROXY=$proxy \
#   --verifier-env all_proxy=$proxy \
#   --verifier-env http_proxy=$proxy \
#   --verifier-env https_proxy=$proxy \
#   --verifier-env NO_PROXY=127.0.0.1,localhost \
#   --verifier-env no_proxy=127.0.0.1,localhost \
#   --host-network \ # 启动的镜像与主机共享网络，建议配置上
  --no-delete \ # terminal-bench 系列必须加，swebench系列不建议加
   -n 16 # 并发数

```
执行 `bash run_harbor.sh`

