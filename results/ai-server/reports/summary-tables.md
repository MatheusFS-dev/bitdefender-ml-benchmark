# AI Server Benchmark Summary Tables (Baseline Only)

- **Baseline session:** `69230cb31efc_-baseline-20261222T180804Z` (141/141 trials completed, 0 failures, 0 warnings, 0 contamination)
- **Protected session (with Bitdefender):** *(pending)*
- **Note:** All values show median ± sample SD across 3 repetitions within a single session. Protected and Delta columns are intentionally left empty until the with-Bitdefender run is collected.

## Table 1: Environment Comparison

| Property | Baseline (without Bitdefender) | Protected (with Bitdefender) |
| --- | --- | --- |
| Session ID | `69230cb31efc_-baseline-20261222T180804Z` | |
| CPU | Intel(R) Xeon(R) Silver 4316 CPU @ 2.30GHz (20 cores / 40 threads) | |
| Effective CPUs (cgroup/affinity) | 4 | |
| Memory | 188.1 GiB | |
| Storage partition size | 395.0 GiB | |
| GPU | GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6, NVIDIA GeForce RTX 4070, 595.99.02, 12282, 200.00 | |
| OS / Kernel | Ubuntu 24.04.4 LTS / 7.0.0-43-generic | |
| Python | 3.12.3 | |
| PyTorch / torchvision | 2.14.1 / 0.29.1 | |
| TensorFlow | 2.21.0 | |
| CPU governor | schedutil | |

## Table 2: CPU Training, Compute, and scikit-learn (Duration & Throughput)

| Task | Metric | Unit | Baseline (median ± SD) | Protected (median ± SD) | Delta (%) |
| --- | --- | --- | ---: | ---: | ---: |
| PyTorch MLP / synthetic (CPU) | `elapsed` | s | 0.2633 ± 0.0104 | | |
| PyTorch MLP / synthetic (CPU) | `throughput` | samples/s | 24302.61 ± 982.97 | | |
| PyTorch CNN / synthetic (CPU) | `elapsed` | s | 3.5405 ± 0.2884 | | |
| PyTorch CNN / synthetic (CPU) | `throughput` | samples/s | 1807.68 ± 166.20 | | |
| PyTorch Transformer / synthetic (CPU) | `elapsed` | s | 4.3929 ± 0.0407 | | |
| PyTorch Transformer / synthetic (CPU) | `throughput` | samples/s | 1456.91 ± 13.28 | | |
| PyTorch MatMul / synthetic (CPU) | `elapsed` | s | 1.5851 ± 0.0872 | | |
| PyTorch MatMul / synthetic (CPU) | `throughput` | GFLOP/s | 270.96 ± 16.43 | | |
| PyTorch CNN / CIFAR-10 (CPU) | `elapsed` | s | 3.8107 ± 0.3922 | | |
| PyTorch CNN / CIFAR-10 (CPU) | `throughput` | samples/s | 1679.48 ± 206.72 | | |
| PyTorch CNN / CIFAR-10 (CPU) | `dataset_load_time` | s | 0.6258 ± 0.0633 | | |
| PyTorch ResNet-18 / CIFAR-10 (CPU) | `elapsed` | s | 24.0143 ± 1.5922 | | |
| PyTorch ResNet-18 / CIFAR-10 (CPU) | `throughput` | samples/s | 266.51 ± 16.12 | | |
| PyTorch ResNet-18 / CIFAR-10 (CPU) | `dataset_load_time` | s | 0.5067 ± 0.0686 | | |
| PyTorch Transformer LM / WikiText-2 (CPU) | `elapsed` | s | 28.2546 ± 0.5644 | | |
| PyTorch Transformer LM / WikiText-2 (CPU) | `throughput` | tokens/s | 3624.19 ± 71.78 | | |
| TensorFlow MLP / synthetic (CPU) | `elapsed` | s | 0.2712 ± 0.0080 | | |
| TensorFlow MLP / synthetic (CPU) | `throughput` | samples/s | 23598.37 ± 666.76 | | |
| TensorFlow CNN / synthetic (CPU) | `elapsed` | s | 1.6382 ± 0.0338 | | |
| TensorFlow CNN / synthetic (CPU) | `throughput` | samples/s | 3906.61 ± 78.35 | | |
| TensorFlow Transformer / synthetic (CPU) | `elapsed` | s | 0.7210 ± 0.0133 | | |
| TensorFlow Transformer / synthetic (CPU) | `throughput` | samples/s | 8876.63 ± 159.45 | | |
| TensorFlow MatMul / synthetic (CPU) | `elapsed` | s | 1.8450 ± 0.0605 | | |
| TensorFlow MatMul / synthetic (CPU) | `throughput` | GFLOP/s | 232.79 ± 7.23 | | |
| TensorFlow CNN / CIFAR-10 (CPU) | `elapsed` | s | 1.6663 ± 0.0017 | | |
| TensorFlow CNN / CIFAR-10 (CPU) | `throughput` | samples/s | 3840.93 ± 3.83 | | |
| TensorFlow CNN / CIFAR-10 (CPU) | `dataset_load_time` | s | 1.5714 ± 0.0593 | | |
| TensorFlow Transformer LM / WikiText-2 (CPU) | `elapsed` | s | 22.0044 ± 0.4002 | | |
| TensorFlow Transformer LM / WikiText-2 (CPU) | `throughput` | tokens/s | 4653.61 ± 86.99 | | |
| Logistic Regression (CPU) | `elapsed` | s | 0.4109 ± 0.1234 | | |
| Logistic Regression (CPU) | `prediction_time` | s | 0.0019 ± 0.0012 | | |
| HistGradientBoosting (CPU) | `elapsed` | s | 1.2043 ± 0.1034 | | |
| HistGradientBoosting (CPU) | `prediction_time` | s | 0.0147 ± 0.0016 | | |
| Random Forest (CPU) | `elapsed` | s | 5.3189 ± 0.2279 | | |
| Random Forest (CPU) | `prediction_time` | s | 0.0284 ± 0.0005 | | |

## Table 3: GPU Training & Compute — RTX 4070 (Duration & Throughput)

| Task | Metric | Unit | Baseline (median ± SD) | Protected (median ± SD) | Delta (%) |
| --- | --- | --- | ---: | ---: | ---: |
| PyTorch MLP / synthetic (GPU) | `elapsed` | s | 0.3578 ± 0.0781 | | |
| PyTorch MLP / synthetic (GPU) | `throughput` | samples/s | 17884.93 ± 5967.94 | | |
| PyTorch CNN / synthetic (GPU) | `elapsed` | s | 0.5314 ± 0.0156 | | |
| PyTorch CNN / synthetic (GPU) | `throughput` | samples/s | 12044.24 ± 360.64 | | |
| PyTorch Transformer / synthetic (GPU) | `elapsed` | s | 2.3566 ± 0.1298 | | |
| PyTorch Transformer / synthetic (GPU) | `throughput` | samples/s | 2715.72 ± 148.72 | | |
| PyTorch MatMul / synthetic (GPU) | `elapsed` | s | 0.0261 ± 0.0000 | | |
| PyTorch MatMul / synthetic (GPU) | `throughput` | GFLOP/s | 16458.59 ± 2.11 | | |
| PyTorch CNN / CIFAR-10 (GPU) | `elapsed` | s | 1.1637 ± 0.0386 | | |
| PyTorch CNN / CIFAR-10 (GPU) | `throughput` | samples/s | 5499.74 ± 192.85 | | |
| PyTorch CNN / CIFAR-10 (GPU) | `dataset_load_time` | s | 0.6600 ± 0.0199 | | |
| PyTorch ResNet-18 / CIFAR-10 (GPU) | `elapsed` | s | 4.1204 ± 0.2209 | | |
| PyTorch ResNet-18 / CIFAR-10 (GPU) | `throughput` | samples/s | 1553.24 ± 85.06 | | |
| PyTorch ResNet-18 / CIFAR-10 (GPU) | `dataset_load_time` | s | 0.6475 ± 0.0235 | | |
| PyTorch Transformer LM / WikiText-2 (GPU) | `elapsed` | s | 2.4072 ± 0.0359 | | |
| PyTorch Transformer LM / WikiText-2 (GPU) | `throughput` | tokens/s | 42538.46 ± 627.64 | | |
| TensorFlow MLP / synthetic (GPU) | `elapsed` | s | 0.6078 ± 0.0097 | | |
| TensorFlow MLP / synthetic (GPU) | `throughput` | samples/s | 10529.22 ± 172.92 | | |
| TensorFlow CNN / synthetic (GPU) | `elapsed` | s | 0.6497 ± 0.0595 | | |
| TensorFlow CNN / synthetic (GPU) | `throughput` | samples/s | 9851.33 ± 861.13 | | |
| TensorFlow Transformer / synthetic (GPU) | `elapsed` | s | 0.8988 ± 0.0154 | | |
| TensorFlow Transformer / synthetic (GPU) | `throughput` | samples/s | 7120.63 ± 123.94 | | |
| TensorFlow MatMul / synthetic (GPU) | `elapsed` | s | 0.0226 ± 0.0005 | | |
| TensorFlow MatMul / synthetic (GPU) | `throughput` | GFLOP/s | 19005.94 ± 476.38 | | |
| TensorFlow CNN / CIFAR-10 (GPU) | `elapsed` | s | 0.8355 ± 0.1606 | | |
| TensorFlow CNN / CIFAR-10 (GPU) | `throughput` | samples/s | 7660.30 ± 2040.79 | | |
| TensorFlow CNN / CIFAR-10 (GPU) | `dataset_load_time` | s | 1.7863 ± 0.0586 | | |
| TensorFlow Transformer LM / WikiText-2 (GPU) | `elapsed` | s | 1.1014 ± 0.1139 | | |
| TensorFlow Transformer LM / WikiText-2 (GPU) | `throughput` | tokens/s | 92973.23 ± 10966.92 | | |

## Table 4: Filesystem Operations and Model Checkpoints

| Task | Metric | Unit | Baseline (median ± SD) | Protected (median ± SD) | Delta (%) |
| --- | --- | --- | ---: | ---: | ---: |
| Sequential I/O | `elapsed` | ms | 278.82 ± 19.02 | | |
| Sequential I/O | `throughput` | bytes/s | 481379038.36 ± 32133890.67 | | |
| Random Read (10k) | `elapsed` | ms | 294.80 ± 36.05 | | |
| Random Read (10k) | `throughput` | operations/s | 33920.85 ± 3665.65 | | |
| Small Files (1024) | `elapsed` | ms | 976.30 ± 78.87 | | |
| Small Files (1024) | `throughput` | operations/s | 2097.72 ± 196.73 | | |
| Metadata & Remove | `elapsed` | ms | 71.03 ± 10.19 | | |
| Metadata & Remove | `throughput` | operations/s | 28831.82 ± 5475.43 | | |
| Scalar Logs | `elapsed` | ms | 47.94 ± 16.62 | | |
| Scalar Logs | `throughput` | operations/s | 208585.23 ± 48289.12 | | |
| 64 MiB Control File | `elapsed` | ms | 442.72 ± 31.17 | | |
| 64 MiB Control File | `throughput` | bytes/s | 303164367.68 ± 20883755.41 | | |
| PyTorch Model Checkpoint (CPU, non-durable) | `save_time` | ms | 18.30 ± 5.71 | | |
| PyTorch Model Checkpoint (CPU, non-durable) | `load_time` | ms | 12.20 ± 0.12 | | |
| PyTorch Model Checkpoint (CPU, durable) | `save_time` | ms | 58.30 ± 11.08 | | |
| PyTorch Model Checkpoint (CPU, durable) | `load_time` | ms | 14.47 ± 1.09 | | |
| TensorFlow Model Checkpoint (CPU, non-durable) | `save_time` | ms | 73.86 ± 7.08 | | |
| TensorFlow Model Checkpoint (CPU, non-durable) | `load_time` | ms | 23.95 ± 6.30 | | |
| TensorFlow Model Checkpoint (CPU, durable) | `save_time` | ms | 112.61 ± 15.96 | | |
| TensorFlow Model Checkpoint (CPU, durable) | `load_time` | ms | 26.00 ± 4.30 | | |
| PyTorch Model Checkpoint (GPU, non-durable) | `save_time` | ms | 17.46 ± 0.19 | | |
| PyTorch Model Checkpoint (GPU, non-durable) | `load_time` | ms | 9.27 ± 0.82 | | |
| PyTorch Model Checkpoint (GPU, durable) | `save_time` | ms | 45.59 ± 13.44 | | |
| PyTorch Model Checkpoint (GPU, durable) | `load_time` | ms | 11.24 ± 2.26 | | |
| TensorFlow Model Checkpoint (GPU, non-durable) | `save_time` | ms | 104.22 ± 12.58 | | |
| TensorFlow Model Checkpoint (GPU, non-durable) | `load_time` | ms | 34.04 ± 2.89 | | |
| TensorFlow Model Checkpoint (GPU, durable) | `save_time` | ms | 150.76 ± 19.66 | | |
| TensorFlow Model Checkpoint (GPU, durable) | `load_time` | ms | 32.27 ± 4.95 | | |

## Table 5: Framework Startup Breakdown

| Task | Metric | Unit | Baseline (median ± SD) | Protected (median ± SD) | Delta (%) |
| --- | --- | --- | ---: | ---: | ---: |
| PyTorch Startup (CPU) | `framework_import_time` | s | 2.0169 ± 5.3746 | | |
| PyTorch Startup (CPU) | `framework_initialization_time` | s | 1.8619 ± 7.0227 | | |
| PyTorch Startup (CPU) | `first_training_step_time` | s | 0.0365 ± 0.0031 | | |
| PyTorch Startup (CPU) | `process_wall_time` | s | 4.5429 ± 12.4471 | | |
| TensorFlow Startup (CPU) | `framework_import_time` | s | 2.7922 ± 0.3070 | | |
| TensorFlow Startup (CPU) | `framework_initialization_time` | s | 0.0813 ± 0.0015 | | |
| TensorFlow Startup (CPU) | `first_training_step_time` | s | 0.5032 ± 0.0302 | | |
| TensorFlow Startup (CPU) | `process_wall_time` | s | 3.8620 ± 0.2811 | | |
| PyTorch Startup (GPU) | `framework_import_time` | s | 1.8888 ± 0.2224 | | |
| PyTorch Startup (GPU) | `framework_initialization_time` | s | 1.7544 ± 0.1345 | | |
| PyTorch Startup (GPU) | `first_training_step_time` | s | 0.2275 ± 0.0247 | | |
| PyTorch Startup (GPU) | `process_wall_time` | s | 4.6926 ± 0.4174 | | |
| TensorFlow Startup (GPU) | `framework_import_time` | s | 2.8459 ± 0.0257 | | |
| TensorFlow Startup (GPU) | `framework_initialization_time` | s | 1.6741 ± 0.1452 | | |
| TensorFlow Startup (GPU) | `first_training_step_time` | s | 1.5238 ± 0.0779 | | |
| TensorFlow Startup (GPU) | `process_wall_time` | s | 6.7955 ± 0.1475 | | |

## Table 6: Session Telemetry & Bitdefender Agent Activity

| Metric | Unit | Baseline (without Bitdefender) | Protected (with Bitdefender) |
| --- | --- | ---: | ---: |
| Telemetry duration | min | 25.35 | |
| Telemetry samples (missed) | count | 1090 (0) | |
| Host CPU utilization (median / max) | % | 13.30 / 100.00 | |
| GPU utilization (median / max) | % | 0.00 / 47.00 | |
| GPU board power (median / max) | W | 26.29 / 104.65 | |
| Bitdefender process samples observed | count | 0 | |
