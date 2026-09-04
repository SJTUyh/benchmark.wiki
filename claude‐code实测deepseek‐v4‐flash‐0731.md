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