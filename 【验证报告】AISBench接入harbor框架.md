Monitor服务：
健康：api/health
<img width="554" height="46" alt="image" src="https://github.com/user-attachments/assets/3f8808cb-808c-45b8-9ecd-33d524dd0c90" />

Task信息：api/tasks
<img width="554" height="404" alt="image" src="https://github.com/user-attachments/assets/0bf1835d-be62-4610-a722-de8ba8d8e90f" />


单个task：api/tasks/terminus-2/harbor_terminal-bench-2
<img width="553" height="396" alt="image" src="https://github.com/user-attachments/assets/3fb3b71b-2051-4a91-ab16-6e9b0e8d7ff6" />


单个case:api/tasks/terminus-2/harbor_terminal-bench-2/axios__axios-4738__he6VMnB
<img width="553" height="592" alt="image" src="https://github.com/user-attachments/assets/0422d874-1f28-4d09-8788-26d7036fd7cd" />


jobs总览：api/jobs
<img width="554" height="369" alt="image" src="https://github.com/user-attachments/assets/55e4c149-0f55-486b-88e8-ba07d9736ecb" />



精度：
Harbor执行的结果：
harbor run \
  -p /home/yanhe/datasets/SWE-Bench_Multilingual_mini/harbor_adapt_SWE-Bench_Multilingual_selected_0.05/ \
  -a mini-swe-agent \
  --n-attempts 3 \
  -m openai/qwen3 \
  --ae OPENAI_API_KEY=dummy-key \
  --ae OPENAI_BASE_URL=http://192.168.9.103:2498/v1 \
  --agent-deps ./agent-deps/mini-swe-agent \
  --ak config='{"model": {"model_class": "litellm"}}' \
  --ak model_info='{"max_input_tokens":128000,"max_output_tokens":4096,"input_cost_per_token":0.0,"output_cost_per_token":0.0}' \
  --host-network \
  --no-delete \
  -n 6
<img width="554" height="605" alt="image" src="https://github.com/user-attachments/assets/5d08ade4-3df2-412d-b0e9-c74996be810a" />



AISBench执行结果：
is_bench ais_bench/configs/agent_example/harbor_agent_task.py \
--mode agent \
-p /home/yanhe/datasets/SWE-Bench_Multilingual_mini/harbor_adapt_SWE-Bench_Multilingual_selected_0.05/ \
-a mini-swe-agent \
--api-base http://192.168.9.103:2498/v1 \
--api-key dummy-key \
--n-attempts 3 \
--model openai/qwen3 \
--agent-deps ./agent-deps/mini-swe-agent \
--monitor-port 8788 \
--no-delete \
--host-network \
-n 8
<img width="553" height="599" alt="image" src="https://github.com/user-attachments/assets/46ecd030-eb8b-4625-957c-80acea087bf1" />



精度整体差异在（25-23）/3 =0.66题 < 1题，满足精度要求