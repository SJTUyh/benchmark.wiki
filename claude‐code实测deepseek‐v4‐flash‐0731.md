# 总览
## 执行记录
第一次：得分：76.40 （68/89） 
基于第一次重试badcase： 得分79.78 （70/89）
基于第二次重试badcase：得分85.39 （76/89）

## 基准
huggingface leaderboard得分：82.7 （某次单次执行记录）
官方leaderboard 使用claude-code的得分波动在2.5分左右（测5次以上）

## 结论
claude‐code + deepseek‐v4‐flash‐0731 可以达到复现论文的水平，但是必须确保网络通畅

# 测试记录
## 预置条件
蓝区服务器，访问deepseek官方API
## 第一次测试
得分：76.40 （68/89）  huggingface leaderboard得分：82.7
具体results：
```json
{
    "id": "a9437943-a87e-48d7-9e4d-e19a3c19d177",
    "started_at": "2026-09-03T17:34:32.703835",
    "updated_at": "2026-09-04T01:42:31.733006",
    "finished_at": "2026-09-04T01:42:31.733006",
    "n_total_trials": 89,
    "stats": {
        "n_completed_trials": 89,
        "n_errored_trials": 9,
        "n_running_trials": 0,
        "n_pending_trials": 0,
        "n_cancelled_trials": 0,
        "n_retries": 0,
        "evals": {
            "claude-code__deepseek-v4-flash__tasks": {
                "n_trials": 87,
                "n_errors": 9,
                "metrics": [
                    {
                        "mean": 0.7640449438202247
                    }
                ],
                "pass_at_k": {},
                "reward_stats": {
                    "reward": {
                        "1.0": [
                            "regex-chess__NuhUsYD",
                            "build-pov-ray__yEJLKtZ",
                            "large-scale-text-editing__EFYkm8G",
                            "git-leak-recovery__nNan4Nc",
                            "openssl-selfsigned-cert__zcps3aZ",
                            "reshard-c4-data__bo5aKSM",
                            "portfolio-optimization__fU9GjWx",
                            "polyglot-rust-c__PCyjQdf",
                            "sqlite-db-truncate__SC5tCBR",
                            "git-multibranch__iw6jYhX",
                            "circuit-fibsqrt__JYaKrQK",
                            "mteb-leaderboard__bm2VNmi",
                            "fix-git__qQeKGYq",
                            "code-from-image__7gR5R9c",
                            "db-wal-recovery__dg9ErMv",
                            "break-filter-js-from-html__Vyvrxoe",
                            "compile-compcert__nz2stQY",
                            "password-recovery__YtJdxvQ",
                            "video-processing__UCjvNJA",
                            "crack-7z-hash__zg5CKqA",
                            "path-tracing-reverse__HWZZeBK",
                            "sanitize-git-repo__cjPgXr2",
                            "modernize-scientific-stack__mAkdi2e",
                            "prove-plus-comm__Mnkw3dF",
                            "path-tracing__NYMwr6q",
                            "polyglot-c-py__5965rbx",
                            "cancel-async-tasks__bYtXsue",
                            "bn-fit-modify__DKKvavB",
                            "build-pmars__8EUi6sP",
                            "count-dataset-tokens__SGeJbe7",
                            "qemu-alpine-ssh__gZs9Siz",
                            "caffe-cifar-10__TJSLk6w",
                            "financial-document-processor__UR4zcWA",
                            "write-compressor__L8NBeHU",
                            "sqlite-with-gcov__igg93MM",
                            "pytorch-model-cli__kHJtVbm",
                            "merge-diff-arc-agi-task__LbVU6wu",
                            "dna-insert__CVhkujT",
                            "rstan-to-pystan__x8AJR8x",
                            "build-cython-ext__Becq34h",
                            "custom-memory-heap-crash__sDAQdsC",
                            "hf-model-inference__8CbuPpS",
                            "overfull-hbox__q6LLSfE",
                            "pytorch-model-recovery__2Vx9auV",
                            "largest-eigenval__Xx3q7fC",
                            "fix-ocaml-gc__R7pxomk",
                            "sam-cell-seg__WKp7bBA",
                            "mteb-retrieve__4yLZHXA",
                            "sparql-university__awNakVd",
                            "winning-avg-corewars__9iZQYKR",
                            "mailman__HRnj39U",
                            "constraints-scheduling__AfJ33KQ",
                            "fix-code-vulnerability__T59PRsk",
                            "cobol-modernization__BxAqBYB",
                            "extract-elf__aws8bnD",
                            "chess-best-move__3DBZo54",
                            "regex-log__qbotTgv",
                            "vulnerable-secret__Fqvw8Ut",
                            "train-fasttext__VGSjBG7",
                            "torch-tensor-parallelism__oQQEwGj",
                            "llm-inference-batching-scheduler__dAJFYkg",
                            "feal-differential-cryptanalysis__huJFQiD",
                            "feal-linear-cryptanalysis__D9k5ZKh",
                            "mcmc-sampling-stan__ugMyDGq",
                            "log-summary-date-ranges__T5LfUPE",
                            "tune-mjcf__xUsvbqE",
                            "dna-assembly__5eLP594",
                            "multi-source-data-merger__qsWck46"
                        ],
                        "0.0": [
                            "kv-store-grpc__hAvLa6r",
                            "schemelike-metacircular-eval__n4CNVY2",
                            "filter-js-from-html__gZUSu8M",
                            "adaptive-rejection-sampler__GhvaDio",
                            "protein-assembly__gUc7LWt",
                            "pypi-server__TWsY6BF",
                            "make-mips-interpreter__6EhTjjt",
                            "gcode-to-text__m94eDGd",
                            "raman-fitting__AEDagoe",
                            "model-extraction-relu-logits__aqvayGJ",
                            "query-optimize__UQNshm6",
                            "qemu-startup__psbCtjL",
                            "configure-git-webserver__RSTNKPV",
                            "make-doom-for-mips__oQTDsbJ",
                            "gpt2-codegolf__oHP6GP3",
                            "install-windows-3.11__gVGKmZh",
                            "extract-moves-from-video__2YsvSZW",
                            "torch-pipeline-parallelism__Svhpo2q",
                            "nginx-request-logging__PEZP2Tc"
                        ]
                    }
                },
                "exception_stats": {
                    "AgentTimeoutError": [
                        "adaptive-rejection-sampler__GhvaDio",
                        "gcode-to-text__m94eDGd",
                        "model-extraction-relu-logits__aqvayGJ",
                        "make-doom-for-mips__oQTDsbJ",
                        "gpt2-codegolf__oHP6GP3",
                        "extract-moves-from-video__2YsvSZW"
                    ],
                    "NonZeroAgentExitCodeError": [
                        "headless-terminal__xSzUVh5"
                    ],
                    "UnknownApiError": [
                        "sam-cell-seg__WKp7bBA"
                    ],
                    "VerifierTimeoutError": [
                        "distribution-search__GJVnWLy"
                    ]
                }
            }
        },
        "n_input_tokens": 344142623,
        "n_cache_tokens": 336251008,
        "n_output_tokens": 10249282,
        "cost_usd": 385.0637080000001
    }
}
```
结果分析：
在执行过程中发现，整体进度 70%时，得分是在82左右（这个时间段网络代理应该是稳定的），以下3道题都是显示的网络问题（验证阶段网络卡死，请求失败，请求异常）
```
"NonZeroAgentExitCodeError": [
                        "headless-terminal__xSzUVh5"
                    ],
                    "UnknownApiError": [
                        "sam-cell-seg__WKp7bBA"
                    ],
                    "VerifierTimeoutError": [
                        "distribution-search__GJVnWLy"
                    ]
```
同时还发现约10道简单题（按历史经验用更弱的agent都能跑通的）都没跑通，非常奇怪，怀疑是部分tool call执行网络操作是失败，影响了claude-code的执行效果。

## 第二次测试
将第一次测试的简单题 + 显式网络故障的题都重试一次。
得分79.78 （70/89）  huggingface leaderboard得分：82.7
具体results.json:
```json
{
    "id": "a9437943-a87e-48d7-9e4d-e19a3c19d177",
    "started_at": "2026-09-03T17:34:32.703835",
    "updated_at": "2026-09-04T04:40:03.917666Z",
    "finished_at": null,
    "n_total_trials": 89,
    "stats": {
        "n_completed_trials": 89,
        "n_errored_trials": 6,
        "n_running_trials": 0,
        "n_pending_trials": 0,
        "n_cancelled_trials": 1,
        "n_retries": 0,
        "evals": {
            "claude-code__deepseek-v4-flash__tasks": {
                "n_trials": 88,
                "n_errors": 6,
                "metrics": [
                    {
                        "mean": 0.797752808988764
                    }
                ],
                "pass_at_k": {},
                "reward_stats": {
                    "reward": {
                        "1.0": [
                            "sqlite-db-truncate__SC5tCBR",
                            "feal-differential-cryptanalysis__huJFQiD",
                            "regex-log__qbotTgv",
                            "circuit-fibsqrt__JYaKrQK",
                            "bn-fit-modify__DKKvavB",
                            "torch-tensor-parallelism__oQQEwGj",
                            "large-scale-text-editing__EFYkm8G",
                            "vulnerable-secret__Fqvw8Ut",
                            "compile-compcert__nz2stQY",
                            "overfull-hbox__q6LLSfE",
                            "tune-mjcf__xUsvbqE",
                            "qemu-alpine-ssh__gZs9Siz",
                            "mteb-retrieve__4yLZHXA",
                            "portfolio-optimization__fU9GjWx",
                            "sqlite-with-gcov__igg93MM",
                            "cobol-modernization__BxAqBYB",
                            "regex-chess__NuhUsYD",
                            "mailman__HRnj39U",
                            "dna-assembly__5eLP594",
                            "chess-best-move__3DBZo54",
                            "reshard-c4-data__bo5aKSM",
                            "custom-memory-heap-crash__sDAQdsC",
                            "caffe-cifar-10__TJSLk6w",
                            "crack-7z-hash__zg5CKqA",
                            "mcmc-sampling-stan__ugMyDGq",
                            "pytorch-model-recovery__2Vx9auV",
                            "path-tracing__NYMwr6q",
                            "multi-source-data-merger__qsWck46",
                            "openssl-selfsigned-cert__zcps3aZ",
                            "llm-inference-batching-scheduler__dAJFYkg",
                            "build-pmars__8EUi6sP",
                            "build-cython-ext__Becq34h",
                            "cancel-async-tasks__bYtXsue",
                            "fix-ocaml-gc__R7pxomk",
                            "rstan-to-pystan__x8AJR8x",
                            "password-recovery__YtJdxvQ",
                            "log-summary-date-ranges__T5LfUPE",
                            "video-processing__UCjvNJA",
                            "write-compressor__L8NBeHU",
                            "prove-plus-comm__Mnkw3dF",
                            "largest-eigenval__Xx3q7fC",
                            "code-from-image__7gR5R9c",
                            "build-pov-ray__yEJLKtZ",
                            "modernize-scientific-stack__mAkdi2e",
                            "count-dataset-tokens__SGeJbe7",
                            "break-filter-js-from-html__Vyvrxoe",
                            "fix-code-vulnerability__T59PRsk",
                            "polyglot-c-py__5965rbx",
                            "sparql-university__awNakVd",
                            "merge-diff-arc-agi-task__LbVU6wu",
                            "pytorch-model-cli__kHJtVbm",
                            "dna-insert__CVhkujT",
                            "git-multibranch__iw6jYhX",
                            "winning-avg-corewars__9iZQYKR",
                            "path-tracing-reverse__HWZZeBK",
                            "financial-document-processor__UR4zcWA",
                            "hf-model-inference__8CbuPpS",
                            "polyglot-rust-c__PCyjQdf",
                            "mteb-leaderboard__bm2VNmi",
                            "train-fasttext__VGSjBG7",
                            "db-wal-recovery__dg9ErMv",
                            "extract-elf__aws8bnD",
                            "feal-linear-cryptanalysis__D9k5ZKh",
                            "fix-git__qQeKGYq",
                            "sanitize-git-repo__cjPgXr2",
                            "git-leak-recovery__nNan4Nc",
                            "constraints-scheduling__AfJ33KQ",
                            "kv-store-grpc__WsrN7G6",
                            "distribution-search__hxfm7sv",
                            "model-extraction-relu-logits__4r2Giat",
                            "torch-pipeline-parallelism__NPf7NP4"
                        ],
                        "0.0": [
                            "filter-js-from-html__gZUSu8M",
                            "extract-moves-from-video__2YsvSZW",
                            "make-mips-interpreter__6EhTjjt",
                            "install-windows-3.11__gVGKmZh",
                            "make-doom-for-mips__oQTDsbJ",
                            "gpt2-codegolf__oHP6GP3",
                            "raman-fitting__AEDagoe",
                            "pypi-server__EwLsexb",
                            "qemu-startup__cLrxVX9",
                            "headless-terminal__zqbdAMp",
                            "nginx-request-logging__SBTY3LW",
                            "configure-git-webserver__7PVouLJ",
                            "protein-assembly__wM4ZCdr",
                            "query-optimize__zfcGw5v",
                            "sam-cell-seg__JLzMjrf",
                            "adaptive-rejection-sampler__39Zp3C7",
                            "gcode-to-text__zE9CWtR"
                        ]
                    }
                },
                "exception_stats": {
                    "AgentTimeoutError": [
                        "extract-moves-from-video__2YsvSZW",
                        "make-doom-for-mips__oQTDsbJ",
                        "gpt2-codegolf__oHP6GP3",
                        "adaptive-rejection-sampler__39Zp3C7",
                        "gcode-to-text__zE9CWtR"
                    ],
                    "CancelledError": [
                        "schemelike-metacircular-eval__7Tt4LHQ"
                    ]
                }
            }
        },
        "n_input_tokens": 330606207,
        "n_cache_tokens": 322683904,
        "n_output_tokens": 9913448,
        "cost_usd": 377.85570200000006
    }
}
```

结果分析：
这次重试只多对2题，但是都是打错了，没有新增任何异常。

## 第三次尝试
将第二次尝试中所有得分为0的题重跑（不含超时）
得分85.39 （76/89） huggingface leaderboard得分：82.7
具体results.json
```json
{
    "id": "a9437943-a87e-48d7-9e4d-e19a3c19d177",
    "started_at": "2026-09-03T17:34:32.703835",
    "updated_at": "2026-09-04T06:48:08.448320Z",
    "finished_at": null,
    "n_total_trials": 89,
    "stats": {
        "n_completed_trials": 89,
        "n_errored_trials": 5,
        "n_running_trials": 0,
        "n_pending_trials": 0,
        "n_cancelled_trials": 2,
        "n_retries": 0,
        "evals": {
            "claude-code__deepseek-v4-flash__tasks": {
                "n_trials": 87,
                "n_errors": 5,
                "metrics": [
                    {
                        "mean": 0.8539325842696629
                    }
                ],
                "pass_at_k": {},
                "reward_stats": {
                    "reward": {
                        "1.0": [
                            "sqlite-db-truncate__SC5tCBR",
                            "feal-differential-cryptanalysis__huJFQiD",
                            "regex-log__qbotTgv",
                            "torch-pipeline-parallelism__NPf7NP4",
                            "circuit-fibsqrt__JYaKrQK",
                            "bn-fit-modify__DKKvavB",
                            "distribution-search__hxfm7sv",
                            "torch-tensor-parallelism__oQQEwGj",
                            "large-scale-text-editing__EFYkm8G",
                            "vulnerable-secret__Fqvw8Ut",
                            "compile-compcert__nz2stQY",
                            "overfull-hbox__q6LLSfE",
                            "tune-mjcf__xUsvbqE",
                            "qemu-alpine-ssh__gZs9Siz",
                            "mteb-retrieve__4yLZHXA",
                            "portfolio-optimization__fU9GjWx",
                            "sqlite-with-gcov__igg93MM",
                            "cobol-modernization__BxAqBYB",
                            "regex-chess__NuhUsYD",
                            "mailman__HRnj39U",
                            "dna-assembly__5eLP594",
                            "chess-best-move__3DBZo54",
                            "reshard-c4-data__bo5aKSM",
                            "custom-memory-heap-crash__sDAQdsC",
                            "caffe-cifar-10__TJSLk6w",
                            "crack-7z-hash__zg5CKqA",
                            "mcmc-sampling-stan__ugMyDGq",
                            "pytorch-model-recovery__2Vx9auV",
                            "path-tracing__NYMwr6q",
                            "multi-source-data-merger__qsWck46",
                            "openssl-selfsigned-cert__zcps3aZ",
                            "llm-inference-batching-scheduler__dAJFYkg",
                            "build-pmars__8EUi6sP",
                            "build-cython-ext__Becq34h",
                            "cancel-async-tasks__bYtXsue",
                            "fix-ocaml-gc__R7pxomk",
                            "rstan-to-pystan__x8AJR8x",
                            "password-recovery__YtJdxvQ",
                            "log-summary-date-ranges__T5LfUPE",
                            "video-processing__UCjvNJA",
                            "write-compressor__L8NBeHU",
                            "prove-plus-comm__Mnkw3dF",
                            "largest-eigenval__Xx3q7fC",
                            "code-from-image__7gR5R9c",
                            "build-pov-ray__yEJLKtZ",
                            "modernize-scientific-stack__mAkdi2e",
                            "model-extraction-relu-logits__4r2Giat",
                            "count-dataset-tokens__SGeJbe7",
                            "break-filter-js-from-html__Vyvrxoe",
                            "fix-code-vulnerability__T59PRsk",
                            "polyglot-c-py__5965rbx",
                            "sparql-university__awNakVd",
                            "merge-diff-arc-agi-task__LbVU6wu",
                            "kv-store-grpc__WsrN7G6",
                            "pytorch-model-cli__kHJtVbm",
                            "dna-insert__CVhkujT",
                            "git-multibranch__iw6jYhX",
                            "winning-avg-corewars__9iZQYKR",
                            "path-tracing-reverse__HWZZeBK",
                            "financial-document-processor__UR4zcWA",
                            "hf-model-inference__8CbuPpS",
                            "polyglot-rust-c__PCyjQdf",
                            "mteb-leaderboard__bm2VNmi",
                            "train-fasttext__VGSjBG7",
                            "db-wal-recovery__dg9ErMv",
                            "extract-elf__aws8bnD",
                            "feal-linear-cryptanalysis__D9k5ZKh",
                            "fix-git__qQeKGYq",
                            "sanitize-git-repo__cjPgXr2",
                            "git-leak-recovery__nNan4Nc",
                            "constraints-scheduling__AfJ33KQ",
                            "qemu-startup__smwn87x",
                            "schemelike-metacircular-eval__H7EJtvx",
                            "sam-cell-seg__JJbxFQG",
                            "adaptive-rejection-sampler__zWxg4s5",
                            "make-mips-interpreter__VR98cJK"
                        ],
                        "0.0": [
                            "gcode-to-text__zE9CWtR",
                            "make-doom-for-mips__oQTDsbJ",
                            "gpt2-codegolf__oHP6GP3",
                            "pypi-server__CsyFUnX",
                            "headless-terminal__a7PgQVS",
                            "protein-assembly__cBoq2fx",
                            "nginx-request-logging__T4d6fRY",
                            "filter-js-from-html__s7Hn6Vm",
                            "raman-fitting__S9QZqgU",
                            "query-optimize__oTEhpER",
                            "configure-git-webserver__nYSZdjB"
                        ]
                    }
                },
                "exception_stats": {
                    "AgentTimeoutError": [
                        "gcode-to-text__zE9CWtR",
                        "make-doom-for-mips__oQTDsbJ",
                        "gpt2-codegolf__oHP6GP3"
                    ],
                    "CancelledError": [
                        "extract-moves-from-video__PHhLEhZ",
                        "install-windows-3.11__dJqivdq"
                    ]
                }
            }
        },
        "n_input_tokens": 348109386,
        "n_cache_tokens": 340130304,
        "n_output_tokens": 10182619,
        "cost_usd": 375.43325800000014
    }
}
```
结果分析：
这次重试，基本上应该对的简单都对了，最后两道难题卡2h了，就手动中断了。感觉已经很接近deepseekv4 flash + claude-code的理论上限了。


