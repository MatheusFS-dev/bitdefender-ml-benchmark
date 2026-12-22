# Benchmark session report

A single session cannot establish Bitdefender overhead. Protection evidence may be incomplete. 

Manifest: 1c0d868faffa731a50cd3b94e4ba912627b812f3fafe8ce3899398140f010eef
Protection state: unknown
Trials recorded: 141
Planned trials: 141. Unfinished trials: 0.

## Environment

```json
{
  "condition": "protected",
  "hardware": {
    "cpu": "Intel(R) Xeon(R) Gold 5220 CPU @ 2.20GHz",
    "logical_cpus": 36,
    "physical_cores": 18,
    "effective_cpus": 36,
    "memory_bytes": 67001524224,
    "storage_total_bytes": 452514340864,
    "gpus": [
      "GPU-37924fa4-4939-81fc-e58b-aafd6ad323f9, NVIDIA GeForce RTX 3060, 595.99.02, 12288, 170.00",
      "GPU-61d3b4c7-83fe-665f-6829-908f52ad434a, NVIDIA GeForce RTX 4070, 595.99.02, 12282, 200.00"
    ]
  },
  "software": {
    "system": "Linux",
    "distribution": "Ubuntu 24.04.5 LTS",
    "kernel": "7.0.0-42-generic",
    "architecture": "x86_64",
    "python": "3.12.3 (main, Aug 31 2026, 10:18:26) [GCC 13.3.0]",
    "framework_versions": {
      "pytorch": {
        "torch": "2.14.1",
        "torchvision": "0.29.1"
      },
      "tensorflow": {
        "tensorflow": "2.21.0"
      }
    },
    "cpu_governors": [
      "powersave"
    ],
    "lock_hashes": {
      "uv.lock": "8915ec9b3ea0f5bdbddf4bcb799bf030a610819381f91ad049dd3a7b1262c2e5",
      "environments/pytorch/uv.lock": "f2fd9edd79f0e44a0a99f1b4aaeab3f9a2985b8f7a7bcd966ff49bc4207e28f2",
      "environments/tensorflow/uv.lock": "de698f6f2e7f8f348fcd29f2ab346aa5747df0673876382a1cbd10b0bb41e2f8"
    }
  },
  "protection": {
    "schema_version": 1,
    "captured_utc": "2026-11-05T12:04:14.547483+00:00",
    "claimed_condition": "protected",
    "observed_state": "unknown",
    "product_status": {
      "product_version": null,
      "signatures_version": null,
      "antimalware_module": "unknown"
    },
    "status_error": "Command '['/opt/bitdefender-security-tools/bin/bduitool', 'get', 'ps']' returned non-zero exit status 1.",
    "components": [
      {
        "pid": 1828,
        "name": "bdsecd"
      },
      {
        "pid": 1831,
        "name": "epagngd"
      },
      {
        "pid": 1832,
        "name": "updated"
      },
      {
        "pid": 2805,
        "name": "bdsecd:networkmonitor"
      },
      {
        "pid": 3087,
        "name": "bdsecd:kpdd"
      },
      {
        "pid": 3527,
        "name": "bdsecd:fanotify"
      },
      {
        "pid": 275377,
        "name": "bdsecd:ctc"
      },
      {
        "pid": 870040,
        "name": "bdsecd:antimalware"
      }
    ],
    "source": "bduitool get ps and procfs",
    "visibility": "partial"
  }
}
```

| Case | Metric | Unit | Count | Median |
| --- | --- | --- | ---: | ---: |
| tensorflow / mlp / cpu / generated | bitdefender_cpu_time | s | 3 | 8.629999999998859 |
| tensorflow / mlp / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3384545280 |
| tensorflow / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 12.26 |
| tensorflow / mlp / cpu / generated | elapsed | s | 3 | 0.30533571299747564 |
| tensorflow / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / mlp / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| tensorflow / mlp / cpu / generated | system_disk_read_time | ms | 3 | 1 |
| tensorflow / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 5591040 |
| tensorflow / mlp / cpu / generated | system_disk_write_count | operations | 3 | 51 |
| tensorflow / mlp / cpu / generated | system_disk_write_time | ms | 3 | 75 |
| tensorflow / mlp / cpu / generated | throughput | samples/s | 3 | 20960.535330673592 |
| tensorflow / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 583655424 |
| pytorch / transformer / cpu / generated | bitdefender_cpu_time | s | 3 | 14.500000000001592 |
| pytorch / transformer / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3383267328 |
| pytorch / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 35.019999999999996 |
| pytorch / transformer / cpu / generated | elapsed | s | 3 | 4.86462492600549 |
| pytorch / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 32768 |
| pytorch / transformer / cpu / generated | system_disk_read_count | operations | 3 | 8 |
| pytorch / transformer / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 3268608 |
| pytorch / transformer / cpu / generated | system_disk_write_count | operations | 3 | 140 |
| pytorch / transformer / cpu / generated | system_disk_write_time | ms | 3 | 53 |
| pytorch / transformer / cpu / generated | throughput | samples/s | 3 | 1315.6204429629602 |
| pytorch / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 709533696 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 12.25999999999516 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 3457945600 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 14.616666666666667 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.35866978901322 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 149.56983881255502 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.02337028731446172 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 149.56983881255502 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 267.0 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 25.244999999999997 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 0.3333333333333333 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_allocated_memory | bytes | 3 | 33156608 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_reserved_memory | bytes | 3 | 46137344 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 1 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 10084352 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 303 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 134 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 17843.710833878195 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1451966464 |
| pytorch / cnn / cpu / generated | bitdefender_cpu_time | s | 3 | 12.320000000003176 |
| pytorch / cnn / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3383205888 |
| pytorch / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 26.42857142857143 |
| pytorch / cnn / cpu / generated | elapsed | s | 3 | 1.8065288510115352 |
| pytorch / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / cnn / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| pytorch / cnn / cpu / generated | system_disk_read_time | ms | 3 | 1 |
| pytorch / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 6959104 |
| pytorch / cnn / cpu / generated | system_disk_write_count | operations | 3 | 168 |
| pytorch / cnn / cpu / generated | system_disk_write_time | ms | 3 | 159 |
| pytorch / cnn / cpu / generated | throughput | samples/s | 3 | 3542.70566806416 |
| pytorch / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 713285632 |
| pytorch / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 3 | 12.100000000003888 |
| pytorch / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 3 | 3383316480 |
| pytorch / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 25.075 |
| pytorch / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 0.6968763810000382 |
| pytorch / cnn / cpu / cifar10 | elapsed | s | 3 | 2.1035868169856258 |
| pytorch / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 8192 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 2 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 0 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 5238784 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 272 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 94 |
| pytorch / cnn / cpu / cifar10 | throughput | samples/s | 3 | 3042.4225652692576 |
| pytorch / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| pytorch / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1050189824 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 10.419999999995536 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 3457245184 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 13.34 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.23139964198344387 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 108.57001230304002 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.016964064422350003 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 108.57001230304002 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 243.0 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 23.856 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 0.4 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_allocated_memory | bytes | 3 | 19809792 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_reserved_memory | bytes | 3 | 25165824 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 1925120 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 90 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 22 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 27657.77831435844 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1224486912 |
| pytorch / mlp / cpu / generated | bitdefender_cpu_time | s | 3 | 9.269999999998618 |
| pytorch / mlp / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3382558720 |
| pytorch / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 18.48 |
| pytorch / mlp / cpu / generated | elapsed | s | 3 | 0.2727678839873988 |
| pytorch / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 131072 |
| pytorch / mlp / cpu / generated | system_disk_read_count | operations | 3 | 11 |
| pytorch / mlp / cpu / generated | system_disk_read_time | ms | 3 | 2 |
| pytorch / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 8450048 |
| pytorch / mlp / cpu / generated | system_disk_write_count | operations | 3 | 148 |
| pytorch / mlp / cpu / generated | system_disk_write_time | ms | 3 | 176 |
| pytorch / mlp / cpu / generated | throughput | samples/s | 3 | 23463.172813613437 |
| pytorch / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 690647040 |
| sklearn / forest / cpu / generated | accuracy | fraction | 3 | 0.9315 |
| sklearn / forest / cpu / generated | bitdefender_cpu_time | s | 3 | 12.800000000004275 |
| sklearn / forest / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3464597504 |
| sklearn / forest / cpu / generated | cpu_utilization_mean | % | 3 | 14.266666666666666 |
| sklearn / forest / cpu / generated | elapsed | s | 3 | 7.0734046260186005 |
| sklearn / forest / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / forest / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / forest / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / forest / cpu / generated | prediction_time | s | 3 | 0.045935814996482804 |
| sklearn / forest / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| sklearn / forest / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| sklearn / forest / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| sklearn / forest / cpu / generated | system_disk_write_bytes | bytes | 3 | 44204032 |
| sklearn / forest / cpu / generated | system_disk_write_count | operations | 3 | 912 |
| sklearn / forest / cpu / generated | system_disk_write_time | ms | 3 | 341 |
| sklearn / forest / cpu / generated | worker_rss_peak | bytes | 3 | 170807296 |
| filesystem / small_files / cpu / unknown | bitdefender_cpu_time | s | 3 | 8.890000000000782 |
| filesystem / small_files / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 3464933376 |
| filesystem / small_files / cpu / unknown | cpu_utilization_mean | % | 3 | 20.0 |
| filesystem / small_files / cpu / unknown | elapsed | s | 3 | 0.4816184979863465 |
| filesystem / small_files / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / small_files / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / small_files / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / small_files / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / small_files / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / small_files / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / small_files / cpu / unknown | system_disk_write_bytes | bytes | 3 | 860160 |
| filesystem / small_files / cpu / unknown | system_disk_write_count | operations | 3 | 24 |
| filesystem / small_files / cpu / unknown | system_disk_write_time | ms | 3 | 28 |
| filesystem / small_files / cpu / unknown | throughput | operations/s | 3 | 4252.328364800596 |
| filesystem / small_files / cpu / unknown | worker_rss_peak | bytes | 3 | 16908288 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 3 | 13.870000000006655 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 3466510336 |
| pytorch / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12723443 |
| pytorch / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 14.528571428571428 |
| pytorch / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.013911134999943897 |
| pytorch / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.030732398998225108 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 16183296 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 162 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 229 |
| pytorch / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 673247232 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | bitdefender_cpu_time | s | 3 | 13.899999999997817 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 3 | 3461746688 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 14.457142857142857 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | first_training_step_time | s | 3 | 1.6875014550168999 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | framework_import_time | s | 3 | 3.0624370579898823 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.7700614240020514 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 193.73500286827 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_per_work | J/work unit | 3 | 6.054218839633437 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_sampled | J | 3 | 193.73500286827 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_power_mean | W | 3 | 27.26142857142857 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | process_wall_time | s | 3 | 7.329512916010572 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 409600 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 4 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 1 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 4313088 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 142 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 55 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 1619886080 |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 3 | 39.42999999999665 |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 3 | 3384078336 |
| pytorch / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 49.27916666666667 |
| pytorch / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 19.819351901009213 |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 245760 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 31 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 4 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 13332480 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 518 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 273 |
| pytorch / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 5166.667432489845 |
| pytorch / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 6.857693672180176 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 6.99393367767334 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1090.0007656709329 |
| pytorch / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 1011154944 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 8.440000000008808 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 3462864896 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 12.25 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.021589219017187133 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 72.50572471798 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/FLOP | 3 | 1.688155455467757e-10 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 72.50572471798 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 10343.0 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 21.78 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 1552384 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 27 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 4 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | GFLOP/s | 3 | 19894.0373553151 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1499295744 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_cpu_time | s | 3 | 15.300000000000523 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_rss_peak | bytes | 3 | 3460685824 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | cpu_utilization_mean | % | 3 | 17.4375 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | dataset_load_time | s | 3 | 0.7015099989948794 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | elapsed | s | 3 | 1.3341399019991513 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 243.23435165400002 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.0380053674459375 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_sampled | J | 3 | 243.23435165400002 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_memory_peak | MiB | 3 | 267.0 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_power_mean | W | 3 | 27.79 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_utilization_mean | % | 3 | 1.375 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | peak_allocated_memory | bytes | 3 | 33550336 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | peak_reserved_memory | bytes | 3 | 46137344 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_bytes | bytes | 3 | 1372160 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_count | operations | 3 | 58 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_time | ms | 3 | 67 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_bytes | bytes | 3 | 49233920 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_count | operations | 3 | 715 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_time | ms | 3 | 292 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | throughput | samples/s | 3 | 4797.098108234282 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | validation_batch_accuracy | fraction | 3 | 0.46875 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | worker_rss_peak | bytes | 3 | 1659555840 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_cpu_time | s | 3 | 11.650000000005264 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_rss_peak | bytes | 3 | 3467427840 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | checkpoint_size | bytes | 3 | 12723571 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | cpu_utilization_mean | % | 3 | 11.671428571428573 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 153.296265991695 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_per_work | J/work unit | 3 | 153.296265991695 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_sampled | J | 3 | 153.296265991695 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_memory_peak | MiB | 3 | 233.0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_power_mean | W | 3 | 22.451428571428572 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | load_time | s | 3 | 0.013462200004141778 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | save_time | s | 3 | 0.14768458899925463 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_count | operations | 3 | 0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_time | ms | 3 | 0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_bytes | bytes | 3 | 16908288 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_count | operations | 3 | 252 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_time | ms | 3 | 5543 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | worker_rss_peak | bytes | 3 | 969347072 |
| filesystem / scalar_logs / cpu / unknown | bitdefender_cpu_time | s | 3 | 1.900000000004411 |
| filesystem / scalar_logs / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 3465646080 |
| filesystem / scalar_logs / cpu / unknown | cpu_utilization_mean | % | 3 | 8.2 |
| filesystem / scalar_logs / cpu / unknown | elapsed | s | 3 | 0.04795818601269275 |
| filesystem / scalar_logs / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / scalar_logs / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / scalar_logs / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_bytes | bytes | 3 | 167936 |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_count | operations | 3 | 3 |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_time | ms | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | throughput | operations/s | 3 | 208514.97588656444 |
| filesystem / scalar_logs / cpu / unknown | worker_rss_peak | bytes | 3 | 15826944 |
| filesystem / metadata_remove / cpu / unknown | bitdefender_cpu_time | s | 3 | 2.1500000000003183 |
| filesystem / metadata_remove / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 3465531392 |
| filesystem / metadata_remove / cpu / unknown | cpu_utilization_mean | % | 3 | 14.25 |
| filesystem / metadata_remove / cpu / unknown | elapsed | s | 3 | 0.05363890397711657 |
| filesystem / metadata_remove / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / metadata_remove / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / metadata_remove / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_bytes | bytes | 3 | 581632 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_count | operations | 3 | 20 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_time | ms | 3 | 23 |
| filesystem / metadata_remove / cpu / unknown | throughput | operations/s | 3 | 38181.24249656029 |
| filesystem / metadata_remove / cpu / unknown | worker_rss_peak | bytes | 3 | 15794176 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 3 | 13.30999999999625 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 3466825728 |
| tensorflow / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 13.733333333333333 |
| tensorflow / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.025647094997111708 |
| tensorflow / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.06402283502393402 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 3973120 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 87 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 41 |
| tensorflow / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 604880896 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_cpu_time | s | 3 | 19.38000000000352 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_rss_peak | bytes | 3 | 3462934528 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | cpu_utilization_mean | % | 3 | 13.955555555555556 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | dataset_load_time | s | 3 | 1.834248575993115 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | elapsed | s | 3 | 0.5467248409986496 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 295.970114848855 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.0462453304451336 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_sampled | J | 3 | 295.970114848855 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_memory_peak | MiB | 3 | 10363.0 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_power_mean | W | 3 | 30.427777777777777 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_bytes | bytes | 3 | 987136 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_count | operations | 3 | 24 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_time | ms | 3 | 3 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_bytes | bytes | 3 | 35098624 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_count | operations | 3 | 395 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_time | ms | 3 | 28078 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | throughput | samples/s | 3 | 11706.071354485624 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | worker_rss_peak | bytes | 3 | 3558326272 |
| tensorflow / transformer / cpu / generated | bitdefender_cpu_time | s | 3 | 10.900000000001853 |
| tensorflow / transformer / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3385065472 |
| tensorflow / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 16.016666666666666 |
| tensorflow / transformer / cpu / generated | elapsed | s | 3 | 0.6273933580087032 |
| tensorflow / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 434176 |
| tensorflow / transformer / cpu / generated | system_disk_read_count | operations | 3 | 15 |
| tensorflow / transformer / cpu / generated | system_disk_read_time | ms | 3 | 2 |
| tensorflow / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 5394432 |
| tensorflow / transformer / cpu / generated | system_disk_write_count | operations | 3 | 167 |
| tensorflow / transformer / cpu / generated | system_disk_write_time | ms | 3 | 77 |
| tensorflow / transformer / cpu / generated | throughput | samples/s | 3 | 10200.936809903587 |
| tensorflow / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 606359552 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_cpu_time | s | 3 | 17.01999999999896 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_rss_peak | bytes | 3 | 3467534336 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | checkpoint_size | bytes | 3 | 12723571 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | cpu_utilization_mean | % | 3 | 18.95714285714286 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 146.04218968770002 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_per_work | J/work unit | 3 | 146.04218968770002 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_sampled | J | 3 | 146.04218968770002 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_memory_peak | MiB | 3 | 211.0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_power_mean | W | 3 | 21.022857142857145 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_utilization_mean | % | 3 | 0.42857142857142855 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | load_time | s | 3 | 0.011304532992653549 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | save_time | s | 3 | 0.019364582985872403 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_bytes | bytes | 3 | 8192 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_count | operations | 3 | 2 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_time | ms | 3 | 9 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_bytes | bytes | 3 | 63553536 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_count | operations | 3 | 545 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_time | ms | 3 | 2844 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | worker_rss_peak | bytes | 3 | 958865408 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 10.060000000000628 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 3457888256 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 10.75 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 1.2988755049882457 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 154.653740477685 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.024164646949638283 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 154.653740477685 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 251.0 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 26.235 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 1.8333333333333333 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_allocated_memory | bytes | 3 | 27250688 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_reserved_memory | bytes | 3 | 33554432 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 9486336 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 150 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 39 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 4927.33905245054 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1299656704 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 4.740000000005807 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 3459592192 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 24.099999999999998 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.02602091699372977 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 35.09537837256 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/FLOP | 3 | 8.17127953575924e-11 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 35.09537837256 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 18.0 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 15.25 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 1 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 6 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 13451264 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 184 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 20 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | GFLOP/s | 3 | 16505.82605153751 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 759304192 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_cpu_time | s | 3 | 15.720000000001562 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_rss_peak | bytes | 3 | 3467878400 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | cpu_utilization_mean | % | 3 | 15.45 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 188.96978142623502 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_per_work | J/work unit | 3 | 188.96978142623502 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_sampled | J | 3 | 188.96978142623502 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_power_mean | W | 3 | 23.90125 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | load_time | s | 3 | 0.029739287012489513 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | save_time | s | 3 | 0.09800477800308727 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_count | operations | 3 | 0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_time | ms | 3 | 0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_bytes | bytes | 3 | 4157440 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_count | operations | 3 | 143 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_time | ms | 3 | 47 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | worker_rss_peak | bytes | 3 | 1630887936 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_cpu_time | s | 3 | 16.199999999998226 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_rss_peak | bytes | 3 | 3460898816 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | cpu_utilization_mean | % | 3 | 16.669999999999998 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | dataset_load_time | s | 3 | 0.7225941919896286 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | elapsed | s | 3 | 3.322963101003552 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 386.19937951186 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.06034365304872812 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_sampled | J | 3 | 386.19937951186 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_memory_peak | MiB | 3 | 489.0 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_power_mean | W | 3 | 34.576 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_utilization_mean | % | 3 | 11.0 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | peak_allocated_memory | bytes | 3 | 245591040 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | peak_reserved_memory | bytes | 3 | 276824064 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_bytes | bytes | 3 | 28672 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_count | operations | 3 | 3 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_time | ms | 3 | 1 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_bytes | bytes | 3 | 31596544 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_count | operations | 3 | 519 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_time | ms | 3 | 96 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | throughput | samples/s | 3 | 1925.9918950250055 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | worker_rss_peak | bytes | 3 | 1640022016 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 14.180000000000518 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 3462623232 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 11.771428571428572 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.47507344000041485 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 191.63314504619999 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.02994267891346875 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 191.63314504619999 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 10361.0 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 27.502857142857142 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 0.5714285714285714 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 32768 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 1 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 16105472 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 394 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 534 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 13471.601359138098 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 2060005376 |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 3 | 36.900000000003054 |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 3 | 3388223488 |
| tensorflow / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 51.707692307692305 |
| tensorflow / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 7.2527091200172435 |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 217088 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 39 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 2 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 19464192 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 575 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 184 |
| tensorflow / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 14118.86211145285 |
| tensorflow / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 7.138393402099609 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 7.2471137046813965 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1404.0465013843395 |
| tensorflow / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 907763712 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 3 | 11.92999999999995 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 3466469376 |
| pytorch / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12723443 |
| pytorch / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 11.75 |
| pytorch / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.013892356015276164 |
| pytorch / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.015012394986115396 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 1 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 2846720 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 55 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 10 |
| pytorch / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 675577856 |
| sklearn / hist_gradient / cpu / generated | accuracy | fraction | 3 | 0.9535 |
| sklearn / hist_gradient / cpu / generated | bitdefender_cpu_time | s | 3 | 6.510000000002947 |
| sklearn / hist_gradient / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3463770112 |
| sklearn / hist_gradient / cpu / generated | cpu_utilization_mean | % | 3 | 26.599999999999998 |
| sklearn / hist_gradient / cpu / generated | elapsed | s | 3 | 0.6649812280084006 |
| sklearn / hist_gradient / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / hist_gradient / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / hist_gradient / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / hist_gradient / cpu / generated | prediction_time | s | 3 | 0.004962872975738719 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_bytes | bytes | 3 | 1327104 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_count | operations | 3 | 48 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_time | ms | 3 | 10 |
| sklearn / hist_gradient / cpu / generated | worker_rss_peak | bytes | 3 | 175013888 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | bitdefender_cpu_time | s | 3 | 12.199999999999136 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | bitdefender_rss_peak | bytes | 3 | 3460894720 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | cpu_utilization_mean | % | 3 | 21.685714285714283 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | elapsed | s | 3 | 1.5704921540163923 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 239.728660491925 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_per_work | J/tokens | 3 | 0.002341100200116455 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_sampled | J | 3 | 239.728660491925 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_memory_peak | MiB | 3 | 585.0 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_power_mean | W | 3 | 34.037142857142854 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_utilization_mean | % | 3 | 9.142857142857142 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_bytes | bytes | 3 | 49152 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_count | operations | 3 | 12 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_time | ms | 3 | 1 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_bytes | bytes | 3 | 3641344 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_count | operations | 3 | 123 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_time | ms | 3 | 48 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | throughput | tokens/s | 3 | 65202.49065754402 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | training_loss | nats/token | 3 | 6.845623970031738 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | validation_batch_loss | nats/token | 3 | 7.004837989807129 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | validation_batch_perplexity | ratio | 3 | 1101.9515131706003 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | worker_rss_peak | bytes | 3 | 1457790976 |
| pytorch / matmul / cpu / generated | bitdefender_cpu_time | s | 3 | 5.610000000002174 |
| pytorch / matmul / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3383463936 |
| pytorch / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 20.775 |
| pytorch / matmul / cpu / generated | elapsed | s | 3 | 0.7807756359979976 |
| pytorch / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 1159168 |
| pytorch / matmul / cpu / generated | system_disk_write_count | operations | 3 | 91 |
| pytorch / matmul / cpu / generated | system_disk_write_time | ms | 3 | 40 |
| pytorch / matmul / cpu / generated | throughput | GFLOP/s | 3 | 550.0898206832642 |
| pytorch / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 579969024 |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_cpu_time | s | 3 | 27.440000000000225 |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_rss_peak | bytes | 3 | 3383603200 |
| pytorch / resnet18 / cpu / cifar10 | cpu_utilization_mean | % | 3 | 41.01111111111111 |
| pytorch / resnet18 / cpu / cifar10 | dataset_load_time | s | 3 | 0.697587000002386 |
| pytorch / resnet18 / cpu / cifar10 | elapsed | s | 3 | 11.889088664000155 |
| pytorch / resnet18 / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 143360 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_count | operations | 3 | 35 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_time | ms | 3 | 6 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 8384512 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_count | operations | 3 | 208 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_time | ms | 3 | 65 |
| pytorch / resnet18 / cpu / cifar10 | throughput | samples/s | 3 | 538.3087115313582 |
| pytorch / resnet18 / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.40625 |
| pytorch / resnet18 / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1097904128 |
| filesystem / checkpoint / cpu / unknown | bitdefender_cpu_time | s | 3 | 2.0799999999984493 |
| filesystem / checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 3465691136 |
| filesystem / checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 7.65 |
| filesystem / checkpoint / cpu / unknown | elapsed | s | 3 | 0.32791674800682813 |
| filesystem / checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 802816 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 17 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 2 |
| filesystem / checkpoint / cpu / unknown | throughput | bytes/s | 3 | 409304278.6494248 |
| filesystem / checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 15781888 |
| sklearn / logistic / cpu / generated | accuracy | fraction | 3 | 0.8285 |
| sklearn / logistic / cpu / generated | bitdefender_cpu_time | s | 3 | 4.519999999993956 |
| sklearn / logistic / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3463753728 |
| sklearn / logistic / cpu / generated | cpu_utilization_mean | % | 3 | 26.066666666666666 |
| sklearn / logistic / cpu / generated | elapsed | s | 3 | 0.48951831899466924 |
| sklearn / logistic / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / logistic / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / logistic / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / logistic / cpu / generated | prediction_time | s | 3 | 0.005374170985305682 |
| sklearn / logistic / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| sklearn / logistic / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| sklearn / logistic / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| sklearn / logistic / cpu / generated | system_disk_write_bytes | bytes | 3 | 2088960 |
| sklearn / logistic / cpu / generated | system_disk_write_count | operations | 3 | 56 |
| sklearn / logistic / cpu / generated | system_disk_write_time | ms | 3 | 28 |
| sklearn / logistic / cpu / generated | worker_rss_peak | bytes | 3 | 157835264 |
| tensorflow / cnn / cpu / generated | bitdefender_cpu_time | s | 3 | 10.859999999999161 |
| tensorflow / cnn / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3384635392 |
| tensorflow / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 17.583333333333332 |
| tensorflow / cnn / cpu / generated | elapsed | s | 3 | 0.7958535729849245 |
| tensorflow / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 16384 |
| tensorflow / cnn / cpu / generated | system_disk_read_count | operations | 3 | 4 |
| tensorflow / cnn / cpu / generated | system_disk_read_time | ms | 3 | 14 |
| tensorflow / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 37920768 |
| tensorflow / cnn / cpu / generated | system_disk_write_count | operations | 3 | 352 |
| tensorflow / cnn / cpu / generated | system_disk_write_time | ms | 3 | 336 |
| tensorflow / cnn / cpu / generated | throughput | samples/s | 3 | 8041.680300556032 |
| tensorflow / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 626597888 |
| tensorflow / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 3 | 16.48000000000087 |
| tensorflow / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 3 | 3385622528 |
| tensorflow / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 17.5 |
| tensorflow / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 1.7157171869766898 |
| tensorflow / cnn / cpu / cifar10 | elapsed | s | 3 | 0.8998374160146341 |
| tensorflow / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 122880 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 8 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 0 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 2105344 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 179 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 103 |
| tensorflow / cnn / cpu / cifar10 | throughput | samples/s | 3 | 7112.395957422509 |
| tensorflow / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.4375 |
| tensorflow / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 2295070720 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_cpu_time | s | 3 | 14.909999999999343 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_rss_peak | bytes | 3 | 3468156928 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | cpu_utilization_mean | % | 3 | 17.5625 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 184.488011781775 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_per_work | J/work unit | 3 | 184.488011781775 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_sampled | J | 3 | 184.488011781775 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_power_mean | W | 3 | 22.46625 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | load_time | s | 3 | 0.02775618201121688 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | save_time | s | 3 | 0.11811065700021572 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_count | operations | 3 | 0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_time | ms | 3 | 0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_bytes | bytes | 3 | 15810560 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_count | operations | 3 | 151 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_time | ms | 3 | 235 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | worker_rss_peak | bytes | 3 | 1636929536 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | bitdefender_cpu_time | s | 3 | 25.720000000002756 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | bitdefender_rss_peak | bytes | 3 | 3463585792 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | cpu_utilization_mean | % | 3 | 16.09 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | elapsed | s | 3 | 0.7968408240121789 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 362.525481488075 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_per_work | J/tokens | 3 | 0.0035402879051569824 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_sampled | J | 3 | 362.525481488075 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_power_mean | W | 3 | 35.78 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_utilization_mean | % | 3 | 8.1 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_bytes | bytes | 3 | 2363392 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_count | operations | 3 | 100 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_time | ms | 3 | 13 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_bytes | bytes | 3 | 10571776 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_count | operations | 3 | 169 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_time | ms | 3 | 30 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | throughput | tokens/s | 3 | 128507.47215034119 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | training_loss | nats/token | 3 | 7.139590263366699 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | validation_batch_loss | nats/token | 3 | 7.243623733520508 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | validation_batch_perplexity | ratio | 3 | 1399.1549602196321 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | worker_rss_peak | bytes | 3 | 1823334400 |
| tensorflow / matmul / cpu / generated | bitdefender_cpu_time | s | 3 | 8.889999999997826 |
| tensorflow / matmul / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3385487360 |
| tensorflow / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 17.06 |
| tensorflow / matmul / cpu / generated | elapsed | s | 3 | 0.7598138810135424 |
| tensorflow / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / matmul / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / matmul / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 2174976 |
| tensorflow / matmul / cpu / generated | system_disk_write_count | operations | 3 | 103 |
| tensorflow / matmul / cpu / generated | system_disk_write_time | ms | 3 | 62 |
| tensorflow / matmul / cpu / generated | throughput | GFLOP/s | 3 | 565.2657056318571 |
| tensorflow / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 581488640 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 3 | 7.959999999997649 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 3 | 3384541184 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 14.65 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.6075706790143158 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 3.0811508129991125 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 0.14686730899848044 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 4.396186428988585 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 36864 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 6 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 1 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 1622016 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 45 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 8 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 556154880 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 3 | 10.969999999998322 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 3467399168 |
| tensorflow / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 11.55 |
| tensorflow / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.023068362002959475 |
| tensorflow / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.08676775399362668 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 45240320 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 373 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 2174 |
| tensorflow / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 604745728 |
| filesystem / random_read / cpu / unknown | bitdefender_cpu_time | s | 3 | 1.4699999999977535 |
| filesystem / random_read / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 3464691712 |
| filesystem / random_read / cpu / unknown | cpu_utilization_mean | % | 3 | 7.449999999999999 |
| filesystem / random_read / cpu / unknown | elapsed | s | 3 | 0.3091385040024761 |
| filesystem / random_read / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / random_read / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / random_read / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / random_read / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / random_read / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / random_read / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / random_read / cpu / unknown | system_disk_write_bytes | bytes | 3 | 479232 |
| filesystem / random_read / cpu / unknown | system_disk_write_count | operations | 3 | 7 |
| filesystem / random_read / cpu / unknown | system_disk_write_time | ms | 3 | 1 |
| filesystem / random_read / cpu / unknown | throughput | operations/s | 3 | 32347.960123142417 |
| filesystem / random_read / cpu / unknown | worker_rss_peak | bytes | 3 | 15798272 |
| filesystem / sequential / cpu / unknown | bitdefender_cpu_time | s | 3 | 1.4300000000012005 |
| filesystem / sequential / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 3464503296 |
| filesystem / sequential / cpu / unknown | cpu_utilization_mean | % | 3 | 6.6 |
| filesystem / sequential / cpu / unknown | elapsed | s | 3 | 0.2844836580043193 |
| filesystem / sequential / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / sequential / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / sequential / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / sequential / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / sequential / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / sequential / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / sequential / cpu / unknown | system_disk_write_bytes | bytes | 3 | 405504 |
| filesystem / sequential / cpu / unknown | system_disk_write_count | operations | 3 | 20 |
| filesystem / sequential / cpu / unknown | system_disk_write_time | ms | 3 | 5 |
| filesystem / sequential / cpu / unknown | throughput | bytes/s | 3 | 471794158.37644416 |
| filesystem / sequential / cpu / unknown | worker_rss_peak | bytes | 3 | 15765504 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 15.6199999999954 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 3462684672 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 11.1875 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.6520313060027547 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 233.79485600755 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.03653044625117969 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 233.79485600755 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 28.35625 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 14331904 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 152 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 217 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 9815.479626637683 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1671569408 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | bitdefender_cpu_time | s | 3 | 8.629999999994766 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 3 | 3423981568 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 12.0 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.2736712509940844 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | framework_import_time | s | 3 | 2.143041926989099 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 2.033902549010236 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 105.48196455555001 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_per_work | J/work unit | 3 | 3.2963113923609377 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_sampled | J | 3 | 105.48196455555001 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_memory_peak | MiB | 3 | 243.0 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_power_mean | W | 3 | 22.89 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | process_wall_time | s | 3 | 5.445189190999372 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 1228800 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 28 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 6 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 1814528 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 46 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 11 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 1224523776 |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 3 | 12.350000000003831 |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 3 | 3379638272 |
| pytorch / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 17.84 |
| pytorch / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.056361842987826094 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 2.2167276610271074 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.8405630310007837 |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 4.933455499005504 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 77824 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 7 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 1 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 2719744 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 121 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 15 |
| pytorch / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 737026048 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 13.669999999994388 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 3461648384 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 13.1 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.3000003210036084 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 190.58637578863002 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.02977912121697344 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 190.58637578863002 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 26.992857142857144 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 2.0 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 3715072 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 96 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 16 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 21333.310506434493 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1616617472 |
