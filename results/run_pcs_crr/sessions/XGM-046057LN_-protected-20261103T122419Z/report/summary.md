# Benchmark session report

A single session cannot establish Bitdefender overhead. Protection evidence may be incomplete. 

Manifest: ab35ef89a4c0b7378d9d64f58ae8cb7d34216c9a4ceac7075de341797fa2ef41
Protection state: unknown
Trials recorded: 174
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
    "memory_bytes": 67001516032,
    "storage_total_bytes": 471417618432,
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
    "captured_utc": "2026-11-03T12:24:41.610100+00:00",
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
        "pid": 1849,
        "name": "bdsecd"
      },
      {
        "pid": 1850,
        "name": "epagngd"
      },
      {
        "pid": 1851,
        "name": "updated"
      },
      {
        "pid": 2948,
        "name": "bdsecd:networkmonitor"
      },
      {
        "pid": 3450,
        "name": "bdsecd:ctc"
      },
      {
        "pid": 3513,
        "name": "bdsecd:fanotify"
      },
      {
        "pid": 14707,
        "name": "bdsecd:kpdd"
      },
      {
        "pid": 1106746,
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
| pytorch / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 3 | 9.599999999999426 |
| pytorch / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 3 | 2227466240 |
| pytorch / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 27.84285714285714 |
| pytorch / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 0.5159572290140204 |
| pytorch / cnn / cpu / cifar10 | elapsed | s | 3 | 1.935990469995886 |
| pytorch / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 2150400 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 405 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 33 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 3387392 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 129 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 82 |
| pytorch / cnn / cpu / cifar10 | throughput | samples/s | 3 | 3305.8013968496443 |
| pytorch / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| pytorch / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1075367936 |
| tensorflow / mlp / cpu / generated | bitdefender_cpu_time | s | 3 | 3.480000000000043 |
| tensorflow / mlp / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2254856192 |
| tensorflow / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 9.533333333333333 |
| tensorflow / mlp / cpu / generated | elapsed | s | 3 | 0.27798767102649435 |
| tensorflow / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 28672 |
| tensorflow / mlp / cpu / generated | system_disk_read_count | operations | 3 | 7 |
| tensorflow / mlp / cpu / generated | system_disk_read_time | ms | 3 | 1 |
| tensorflow / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 270336 |
| tensorflow / mlp / cpu / generated | system_disk_write_count | operations | 3 | 5 |
| tensorflow / mlp / cpu / generated | system_disk_write_time | ms | 3 | 4 |
| tensorflow / mlp / cpu / generated | throughput | samples/s | 3 | 23022.603759251004 |
| tensorflow / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 619470848 |
| filesystem / sequential / cpu / unknown | bitdefender_cpu_time | s | 3 | 0.6900000000005164 |
| filesystem / sequential / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 2291118080 |
| filesystem / sequential / cpu / unknown | cpu_utilization_mean | % | 3 | 3.5 |
| filesystem / sequential / cpu / unknown | elapsed | s | 3 | 0.029476543015334755 |
| filesystem / sequential / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / sequential / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / sequential / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / sequential / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / sequential / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / sequential / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / sequential / cpu / unknown | system_disk_write_bytes | bytes | 3 | 159744 |
| filesystem / sequential / cpu / unknown | system_disk_write_count | operations | 3 | 2 |
| filesystem / sequential / cpu / unknown | system_disk_write_time | ms | 3 | 0 |
| filesystem / sequential / cpu / unknown | throughput | bytes/s | 3 | 4553374116.163321 |
| filesystem / sequential / cpu / unknown | worker_rss_peak | bytes | 3 | 15831040 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_cpu_time | s | 3 | 5.840000000004757 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_rss_peak | bytes | 3 | 2293702656 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | checkpoint_size | bytes | 3 | 12723571 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | cpu_utilization_mean | % | 3 | 8.54 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 93.41330164856501 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_per_work | J/work unit | 3 | 93.41330164856501 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_sampled | J | 3 | 93.41330164856501 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_memory_peak | MiB | 3 | 268.0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_power_mean | W | 3 | 21.378 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | load_time | s | 3 | 0.009706146956887096 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | save_time | s | 3 | 0.03971765300957486 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_bytes | bytes | 3 | 69632 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_count | operations | 3 | 6 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_time | ms | 3 | 1 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_bytes | bytes | 3 | 13967360 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_count | operations | 3 | 24 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_time | ms | 3 | 129 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | worker_rss_peak | bytes | 3 | 856494080 |
| pytorch / transformer / cpu / generated | bitdefender_cpu_time | s | 3 | 11.169999999999227 |
| pytorch / transformer / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2221154304 |
| pytorch / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 34.075 |
| pytorch / transformer / cpu / generated | elapsed | s | 3 | 4.386832817981485 |
| pytorch / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 57344 |
| pytorch / transformer / cpu / generated | system_disk_read_count | operations | 3 | 7 |
| pytorch / transformer / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 3035136 |
| pytorch / transformer / cpu / generated | system_disk_write_count | operations | 3 | 103 |
| pytorch / transformer / cpu / generated | system_disk_write_time | ms | 3 | 41 |
| pytorch / transformer / cpu / generated | throughput | samples/s | 3 | 1458.9113069836187 |
| pytorch / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 786681856 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 4.539999999999331 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 2286002176 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 8.45 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.23557323100976646 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 86.277639290715 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.01348088113917422 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 86.277639290715 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 254.0 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 26.3525 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 4.5 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_allocated_memory | bytes | 3 | 33156608 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_reserved_memory | bytes | 3 | 46137344 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 1 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 1036288 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 37 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 11 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 27167.772724289996 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1490731008 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_cpu_time | s | 3 | 7.220000000001235 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_rss_peak | bytes | 3 | 2288771072 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | cpu_utilization_mean | % | 3 | 7.0285714285714285 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | dataset_load_time | s | 3 | 0.5013803450274281 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | elapsed | s | 3 | 2.0615578530123457 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 345.352506947515 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.05396132921054922 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_sampled | J | 3 | 345.352506947515 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_memory_peak | MiB | 3 | 476.0 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_power_mean | W | 3 | 48.0 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_utilization_mean | % | 3 | 16.571428571428573 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | peak_allocated_memory | bytes | 3 | 245591040 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | peak_reserved_memory | bytes | 3 | 276824064 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_count | operations | 3 | 0 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_time | ms | 3 | 0 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_bytes | bytes | 3 | 5091328 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_count | operations | 3 | 112 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_time | ms | 3 | 116 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | throughput | samples/s | 3 | 3104.4484105300894 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | validation_batch_accuracy | fraction | 3 | 0.4375 |
| pytorch / resnet18 / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | worker_rss_peak | bytes | 3 | 1677406208 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 3 | 5.069999999994728 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 2477461504 |
| tensorflow / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 9.825000000000001 |
| tensorflow / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.015318911988288164 |
| tensorflow / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.07263487600721419 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 36864 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 4 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 1 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 987136 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 25 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 4 |
| tensorflow / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 616005632 |
| pytorch / cnn / cpu / generated | bitdefender_cpu_time | s | 3 | 6.830000000001121 |
| pytorch / cnn / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2120482816 |
| pytorch / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 23.56 |
| pytorch / cnn / cpu / generated | elapsed | s | 3 | 1.7059699579840526 |
| pytorch / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 90112 |
| pytorch / cnn / cpu / generated | system_disk_read_count | operations | 3 | 6 |
| pytorch / cnn / cpu / generated | system_disk_read_time | ms | 3 | 1 |
| pytorch / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 2711552 |
| pytorch / cnn / cpu / generated | system_disk_write_count | operations | 3 | 379 |
| pytorch / cnn / cpu / generated | system_disk_write_time | ms | 3 | 773 |
| pytorch / cnn / cpu / generated | throughput | samples/s | 3 | 3751.531479231258 |
| pytorch / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 782090240 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 4.380000000000841 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 2285670400 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 8.05 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.1554938509943895 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 79.25724472931 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.012383944488954688 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 79.25724472931 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 230.0 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 24.025000000000002 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 4.5 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_allocated_memory | bytes | 3 | 19809792 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_reserved_memory | bytes | 3 | 25165824 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 65536 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 5 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 1 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 1040384 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 20 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 4 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 41159.18384599609 |
| pytorch / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1269604352 |
| pytorch / mlp / cpu / generated | bitdefender_cpu_time | s | 3 | 4.719999999999619 |
| pytorch / mlp / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2118713344 |
| pytorch / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 13.925 |
| pytorch / mlp / cpu / generated | elapsed | s | 3 | 0.2625805260031484 |
| pytorch / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 77824 |
| pytorch / mlp / cpu / generated | system_disk_read_count | operations | 3 | 7 |
| pytorch / mlp / cpu / generated | system_disk_read_time | ms | 3 | 7 |
| pytorch / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 22339584 |
| pytorch / mlp / cpu / generated | system_disk_write_count | operations | 3 | 218 |
| pytorch / mlp / cpu / generated | system_disk_write_time | ms | 3 | 456 |
| pytorch / mlp / cpu / generated | throughput | samples/s | 3 | 24373.47543405889 |
| pytorch / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 767741952 |
| sklearn / forest / cpu / generated | accuracy | fraction | 3 | 0.9315 |
| sklearn / forest / cpu / generated | bitdefender_cpu_time | s | 3 | 4.820000000000668 |
| sklearn / forest / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2291130368 |
| sklearn / forest / cpu / generated | cpu_utilization_mean | % | 3 | 8.85 |
| sklearn / forest / cpu / generated | elapsed | s | 3 | 4.337662967969663 |
| sklearn / forest / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / forest / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / forest / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / forest / cpu / generated | prediction_time | s | 3 | 0.03007991099730134 |
| sklearn / forest / cpu / generated | system_disk_read_bytes | bytes | 3 | 69632 |
| sklearn / forest / cpu / generated | system_disk_read_count | operations | 3 | 4 |
| sklearn / forest / cpu / generated | system_disk_read_time | ms | 3 | 3 |
| sklearn / forest / cpu / generated | system_disk_write_bytes | bytes | 3 | 1314816 |
| sklearn / forest / cpu / generated | system_disk_write_count | operations | 3 | 70 |
| sklearn / forest / cpu / generated | system_disk_write_time | ms | 3 | 22 |
| sklearn / forest / cpu / generated | worker_rss_peak | bytes | 3 | 157622272 |
| filesystem / small_files / cpu / unknown | bitdefender_cpu_time | s | 3 | 0.7399999999977354 |
| filesystem / small_files / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 2291798016 |
| filesystem / small_files / cpu / unknown | cpu_utilization_mean | % | 3 | 5.25 |
| filesystem / small_files / cpu / unknown | elapsed | s | 3 | 0.11737215501489118 |
| filesystem / small_files / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / small_files / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / small_files / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / small_files / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / small_files / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / small_files / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / small_files / cpu / unknown | system_disk_write_bytes | bytes | 3 | 331776 |
| filesystem / small_files / cpu / unknown | system_disk_write_count | operations | 3 | 5 |
| filesystem / small_files / cpu / unknown | system_disk_write_time | ms | 3 | 1 |
| filesystem / small_files / cpu / unknown | throughput | operations/s | 3 | 17448.772238527676 |
| filesystem / small_files / cpu / unknown | worker_rss_peak | bytes | 3 | 15892480 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | bitdefender_cpu_time | s | 3 | 7.82000000000145 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 3 | 2463621120 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 10.14 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | first_training_step_time | s | 3 | 1.192657494044397 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.9879898300278 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.3219528780318797 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 122.33935332601501 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_per_work | J/work unit | 3 | 3.823104791437969 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_sampled | J | 3 | 122.33935332601501 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_memory_peak | MiB | 3 | 10354.0 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_power_mean | W | 3 | 27.094 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | process_wall_time | s | 3 | 5.218628094007727 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 348160 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 42 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 5 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 1794048 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 57 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 28 |
| tensorflow / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 1612886016 |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 3 | 24.470000000002415 |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 3 | 2285150208 |
| tensorflow / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 50.980000000000004 |
| tensorflow / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 6.323612988984678 |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 10833920 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 931 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 100 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 2621440 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 85 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 35 |
| tensorflow / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 16193.274347809414 |
| tensorflow / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 7.141368865966797 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 7.242525100708008 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1397.6186467472849 |
| tensorflow / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 971739136 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 4.559999999998823 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 2472095744 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 11.566666666666666 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.020367668999824673 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 55.362857083834996 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/FLOP | 3 | 1.2890169649346497e-10 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 55.362857083834996 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 164.0 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 24.356666666666666 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 1 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 1200128 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 142 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 118 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | GFLOP/s | 3 | 21087.181336445377 |
| tensorflow / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1392214016 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 3 | 4.820000000003148 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 2293219328 |
| pytorch / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12723443 |
| pytorch / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 8.04 |
| pytorch / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.011191116005647928 |
| pytorch / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.03571952902711928 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 13729792 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 32 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 113 |
| pytorch / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 777244672 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_cpu_time | s | 3 | 6.499999999997797 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_rss_peak | bytes | 3 | 2288648192 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | cpu_utilization_mean | % | 3 | 7.5 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | dataset_load_time | s | 3 | 0.476301652030088 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | elapsed | s | 3 | 0.8487833089893684 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 166.48656327727 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.026013525512073435 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_sampled | J | 3 | 166.48656327727 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_memory_peak | MiB | 3 | 254.0 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_power_mean | W | 3 | 28.373333333333335 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_utilization_mean | % | 3 | 2.0 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | peak_allocated_memory | bytes | 3 | 33550336 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | peak_reserved_memory | bytes | 3 | 46137344 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_count | operations | 3 | 1 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_time | ms | 3 | 0 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_bytes | bytes | 3 | 1724416 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_count | operations | 3 | 63 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_time | ms | 3 | 53 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | throughput | samples/s | 3 | 7540.204822854456 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | validation_batch_accuracy | fraction | 3 | 0.46875 |
| pytorch / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | worker_rss_peak | bytes | 3 | 1697148928 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_cpu_time | s | 3 | 9.120000000004616 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | bitdefender_rss_peak | bytes | 3 | 2474975232 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | cpu_utilization_mean | % | 3 | 8.714285714285715 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | dataset_load_time | s | 3 | 1.374540071003139 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | elapsed | s | 3 | 0.39476568199461326 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 235.80997269979 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.036845308234342185 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_board_energy_sampled | J | 3 | 235.80997269979 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_memory_peak | MiB | 3 | 10362.0 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_power_mean | W | 3 | 33.32 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | gpu_utilization_mean | % | 3 | 2.0 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_bytes | bytes | 3 | 696320 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_count | operations | 3 | 15 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_read_time | ms | 3 | 3 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_bytes | bytes | 3 | 2007040 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_count | operations | 3 | 49 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | system_disk_write_time | ms | 3 | 11 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | throughput | samples/s | 3 | 16212.148856666145 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | validation_batch_accuracy | fraction | 3 | 0.40625 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / cifar10 | worker_rss_peak | bytes | 3 | 3435241472 |
| filesystem / random_read / cpu / unknown | bitdefender_cpu_time | s | 3 | 0.8199999999988066 |
| filesystem / random_read / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 2291302400 |
| filesystem / random_read / cpu / unknown | cpu_utilization_mean | % | 3 | 3.45 |
| filesystem / random_read / cpu / unknown | elapsed | s | 3 | 0.03751252801157534 |
| filesystem / random_read / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / random_read / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / random_read / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / random_read / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / random_read / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / random_read / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / random_read / cpu / unknown | system_disk_write_bytes | bytes | 3 | 319488 |
| filesystem / random_read / cpu / unknown | system_disk_write_count | operations | 3 | 4 |
| filesystem / random_read / cpu / unknown | system_disk_write_time | ms | 3 | 0 |
| filesystem / random_read / cpu / unknown | throughput | operations/s | 3 | 266577.6083369874 |
| filesystem / random_read / cpu / unknown | worker_rss_peak | bytes | 3 | 15814656 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | bitdefender_cpu_time | s | 3 | 5.210000000001472 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | bitdefender_rss_peak | bytes | 3 | 2288787456 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | cpu_utilization_mean | % | 3 | 7.54 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | elapsed | s | 3 | 0.9334131709765643 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 178.649263230545 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_per_work | J/tokens | 3 | 0.001744621711235791 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_sampled | J | 3 | 178.649263230545 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_memory_peak | MiB | 3 | 572.0 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_power_mean | W | 3 | 41.254 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_utilization_mean | % | 3 | 5.6 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_count | operations | 3 | 0 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_time | ms | 3 | 0 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_bytes | bytes | 3 | 1044480 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_count | operations | 3 | 40 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_time | ms | 3 | 15 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | throughput | tokens/s | 3 | 109704.90152058398 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | training_loss | nats/token | 3 | 6.845623970031738 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | validation_batch_loss | nats/token | 3 | 7.004837989807129 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | validation_batch_perplexity | ratio | 3 | 1101.9515131706003 |
| pytorch / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | worker_rss_peak | bytes | 3 | 1490128896 |
| filesystem / scalar_logs / cpu / unknown | bitdefender_cpu_time | s | 3 | 0.7600000000050073 |
| filesystem / scalar_logs / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 2293055488 |
| filesystem / scalar_logs / cpu / unknown | cpu_utilization_mean | % | 3 | 3.8499999999999996 |
| filesystem / scalar_logs / cpu / unknown | elapsed | s | 3 | 0.032376073009800166 |
| filesystem / scalar_logs / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / scalar_logs / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / scalar_logs / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_bytes | bytes | 3 | 319488 |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_count | operations | 3 | 4 |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_time | ms | 3 | 1 |
| filesystem / scalar_logs / cpu / unknown | throughput | operations/s | 3 | 308870.07195014117 |
| filesystem / scalar_logs / cpu / unknown | worker_rss_peak | bytes | 3 | 15757312 |
| filesystem / metadata_remove / cpu / unknown | bitdefender_cpu_time | s | 3 | 0.7999999999972331 |
| filesystem / metadata_remove / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 2293047296 |
| filesystem / metadata_remove / cpu / unknown | cpu_utilization_mean | % | 3 | 5.25 |
| filesystem / metadata_remove / cpu / unknown | elapsed | s | 3 | 0.045680820010602474 |
| filesystem / metadata_remove / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / metadata_remove / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / metadata_remove / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_bytes | bytes | 3 | 450560 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_count | operations | 3 | 18 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_time | ms | 3 | 7 |
| filesystem / metadata_remove / cpu / unknown | throughput | operations/s | 3 | 44832.820416197894 |
| filesystem / metadata_remove / cpu / unknown | worker_rss_peak | bytes | 3 | 15921152 |
| tensorflow / transformer / cpu / generated | bitdefender_cpu_time | s | 3 | 5.089999999996991 |
| tensorflow / transformer / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2258345984 |
| tensorflow / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 10.875 |
| tensorflow / transformer / cpu / generated | elapsed | s | 3 | 0.589678657008335 |
| tensorflow / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 12288 |
| tensorflow / transformer / cpu / generated | system_disk_read_count | operations | 3 | 3 |
| tensorflow / transformer / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 708608 |
| tensorflow / transformer / cpu / generated | system_disk_write_count | operations | 3 | 23 |
| tensorflow / transformer / cpu / generated | system_disk_write_time | ms | 3 | 4 |
| tensorflow / transformer / cpu / generated | throughput | samples/s | 3 | 10853.368905141733 |
| tensorflow / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 667725824 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 3 | 4.770000000001353 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 2477432832 |
| tensorflow / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 9.5 |
| tensorflow / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.015012024028692394 |
| tensorflow / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.044233163993339986 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 1 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 618496 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 18 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 6 |
| tensorflow / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 615829504 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 4.48000000000323 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 2286223360 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 8.025 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.8708063539816067 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 83.18892911557 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.012998270174307814 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 83.18892911557 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 238.0 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 25.15 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 3.0 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_allocated_memory | bytes | 3 | 27250688 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | peak_reserved_memory | bytes | 3 | 33554432 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 1458176 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 19 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 4 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 7349.50999236184 |
| pytorch / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1331519488 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 1.389999999998281 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 2286346240 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 9.45 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.025995029020123184 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 25.292556194099998 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/FLOP | 3 | 5.888882138323969e-11 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 25.292556194099998 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 2.0 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 21.58 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 319488 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 5 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 1 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | GFLOP/s | 3 | 16522.26390159132 |
| pytorch / matmul / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 521019392 |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_cpu_time | s | 3 | 17.319999999997332 |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_rss_peak | bytes | 3 | 2233384960 |
| pytorch / resnet18 / cpu / cifar10 | cpu_utilization_mean | % | 3 | 39.55 |
| pytorch / resnet18 / cpu / cifar10 | dataset_load_time | s | 3 | 0.4902022189926356 |
| pytorch / resnet18 / cpu / cifar10 | elapsed | s | 3 | 10.598588946042582 |
| pytorch / resnet18 / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 548864 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_count | operations | 3 | 28 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_time | ms | 3 | 5 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 8056832 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_count | operations | 3 | 154 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_time | ms | 3 | 210 |
| pytorch / resnet18 / cpu / cifar10 | throughput | samples/s | 3 | 603.8539689181646 |
| pytorch / resnet18 / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.40625 |
| pytorch / resnet18 / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1130930176 |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 3 | 17.909999999999783 |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 3 | 2232696832 |
| pytorch / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 38.02777777777778 |
| pytorch / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 15.53675705799833 |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 331776 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 12 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 2 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 7692288 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 197 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 107 |
| pytorch / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 6590.821985420982 |
| pytorch / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 6.857693672180176 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 6.99393367767334 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1090.0007656709329 |
| pytorch / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 1072848896 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_cpu_time | s | 3 | 8.88000000000033 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_rss_peak | bytes | 3 | 2478084096 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | cpu_utilization_mean | % | 3 | 9.9 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 118.84546356179999 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_per_work | J/work unit | 3 | 118.84546356179999 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_sampled | J | 3 | 118.84546356179999 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_memory_peak | MiB | 3 | 10354.0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_power_mean | W | 3 | 24.708 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | load_time | s | 3 | 0.019659483979921788 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | save_time | s | 3 | 0.06739425397245213 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_bytes | bytes | 3 | 65536 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_count | operations | 3 | 8 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_time | ms | 3 | 1 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_bytes | bytes | 3 | 5349376 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_count | operations | 3 | 97 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_time | ms | 3 | 60 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | worker_rss_peak | bytes | 3 | 1603956736 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 7.300000000002598 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 2468347904 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 9.1 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.35673431801842526 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 123.98763778625501 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.019373068404102346 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 123.98763778625501 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 10362.0 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 27.84 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 0.6666666666666666 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 1638400 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 86 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 43 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 17940.52233480223 |
| tensorflow / cnn / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1941708800 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 3 | 5.050000000004744 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 2292633600 |
| pytorch / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12723443 |
| pytorch / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 8.0 |
| pytorch / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.010178338037803769 |
| pytorch / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.011067748011555523 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 1101824 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 69 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 32 |
| pytorch / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 781430784 |
| sklearn / hist_gradient / cpu / generated | accuracy | fraction | 3 | 0.9535 |
| sklearn / hist_gradient / cpu / generated | bitdefender_cpu_time | s | 3 | 1.4000000000012278 |
| sklearn / hist_gradient / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2290507776 |
| sklearn / hist_gradient / cpu / generated | cpu_utilization_mean | % | 3 | 19.450000000000003 |
| sklearn / hist_gradient / cpu / generated | elapsed | s | 3 | 0.5419302340014838 |
| sklearn / hist_gradient / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / hist_gradient / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / hist_gradient / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / hist_gradient / cpu / generated | prediction_time | s | 3 | 0.004758180002681911 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_bytes | bytes | 3 | 172032 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_count | operations | 3 | 3 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_time | ms | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | worker_rss_peak | bytes | 3 | 118243328 |
| tensorflow / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 3 | 5.909999999998764 |
| tensorflow / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 3 | 2259124224 |
| tensorflow / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 12.16 |
| tensorflow / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 1.2836216879659332 |
| tensorflow / cnn / cpu / cifar10 | elapsed | s | 3 | 0.7740255929529667 |
| tensorflow / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 139264 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 8 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 1 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 1228800 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 36 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 11 |
| tensorflow / cnn / cpu / cifar10 | throughput | samples/s | 3 | 8268.460446615869 |
| tensorflow / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| tensorflow / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 2598842368 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | bitdefender_cpu_time | s | 3 | 11.70999999999276 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | bitdefender_rss_peak | bytes | 3 | 2476306432 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | cpu_utilization_mean | % | 3 | 8.975 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | elapsed | s | 3 | 0.7342037740163505 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 320.19677987807995 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_per_work | J/tokens | 3 | 0.0031269216784968745 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_board_energy_sampled | J | 3 | 320.19677987807995 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_memory_peak | MiB | 3 | 10354.0 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_power_mean | W | 3 | 38.9775 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | gpu_utilization_mean | % | 3 | 10.75 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_bytes | bytes | 3 | 344064 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_count | operations | 3 | 42 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_read_time | ms | 3 | 4 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_bytes | bytes | 3 | 1859584 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_count | operations | 3 | 34 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | system_disk_write_time | ms | 3 | 8 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | throughput | tokens/s | 3 | 139470.81671868332 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | training_loss | nats/token | 3 | 7.138089656829834 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | validation_batch_loss | nats/token | 3 | 7.24895715713501 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | validation_batch_perplexity | ratio | 3 | 1406.6371815164641 |
| tensorflow / transformer_lm / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / wikitext2 | worker_rss_peak | bytes | 3 | 1780350976 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_cpu_time | s | 3 | 5.809999999999292 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_rss_peak | bytes | 3 | 2293559296 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | checkpoint_size | bytes | 3 | 12723571 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | cpu_utilization_mean | % | 3 | 8.76 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 94.79173243109 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_per_work | J/work unit | 3 | 94.79173243109 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_sampled | J | 3 | 94.79173243109 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_memory_peak | MiB | 3 | 268.0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_power_mean | W | 3 | 21.91 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | load_time | s | 3 | 0.00814918300602585 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | save_time | s | 3 | 0.013954053982160985 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_bytes | bytes | 3 | 77824 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_count | operations | 3 | 8 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_time | ms | 3 | 0 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_bytes | bytes | 3 | 1548288 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_count | operations | 3 | 24 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_time | ms | 3 | 8 |
| pytorch / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | worker_rss_peak | bytes | 3 | 856707072 |
| pytorch / matmul / cpu / generated | bitdefender_cpu_time | s | 3 | 2.5200000000050053 |
| pytorch / matmul / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2223525888 |
| pytorch / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 18.8 |
| pytorch / matmul / cpu / generated | elapsed | s | 3 | 0.6141017140471376 |
| pytorch / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 716800 |
| pytorch / matmul / cpu / generated | system_disk_write_count | operations | 3 | 14 |
| pytorch / matmul / cpu / generated | system_disk_write_time | ms | 3 | 4 |
| pytorch / matmul / cpu / generated | throughput | GFLOP/s | 3 | 699.3902146428993 |
| pytorch / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 594034688 |
| sklearn / logistic / cpu / generated | accuracy | fraction | 3 | 0.8285 |
| sklearn / logistic / cpu / generated | bitdefender_cpu_time | s | 3 | 1.9399999999993724 |
| sklearn / logistic / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2290634752 |
| sklearn / logistic / cpu / generated | cpu_utilization_mean | % | 3 | 20.85 |
| sklearn / logistic / cpu / generated | elapsed | s | 3 | 0.2943670990061946 |
| sklearn / logistic / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / logistic / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / logistic / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / logistic / cpu / generated | prediction_time | s | 3 | 0.0020742110209539533 |
| sklearn / logistic / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| sklearn / logistic / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| sklearn / logistic / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| sklearn / logistic / cpu / generated | system_disk_write_bytes | bytes | 3 | 286720 |
| sklearn / logistic / cpu / generated | system_disk_write_count | operations | 3 | 4 |
| sklearn / logistic / cpu / generated | system_disk_write_time | ms | 3 | 3 |
| sklearn / logistic / cpu / generated | worker_rss_peak | bytes | 3 | 114585600 |
| tensorflow / cnn / cpu / generated | bitdefender_cpu_time | s | 3 | 4.929999999996223 |
| tensorflow / cnn / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2256384000 |
| tensorflow / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 13.85 |
| tensorflow / cnn / cpu / generated | elapsed | s | 3 | 0.7194133030134253 |
| tensorflow / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 139264 |
| tensorflow / cnn / cpu / generated | system_disk_read_count | operations | 3 | 10 |
| tensorflow / cnn / cpu / generated | system_disk_read_time | ms | 3 | 1 |
| tensorflow / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 540672 |
| tensorflow / cnn / cpu / generated | system_disk_write_count | operations | 3 | 9 |
| tensorflow / cnn / cpu / generated | system_disk_write_time | ms | 3 | 3 |
| tensorflow / cnn / cpu / generated | throughput | samples/s | 3 | 8896.137968525398 |
| tensorflow / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 691335168 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_cpu_time | s | 3 | 7.939999999999749 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | bitdefender_rss_peak | bytes | 3 | 2479218688 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | cpu_utilization_mean | % | 3 | 8.6 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 143.981263389045 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_per_work | J/work unit | 3 | 143.981263389045 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_board_energy_sampled | J | 3 | 143.981263389045 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_memory_peak | MiB | 3 | 10354.0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_power_mean | W | 3 | 25.96666666666667 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | load_time | s | 3 | 0.019256583997048438 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | save_time | s | 3 | 0.10560803604312241 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_bytes | bytes | 3 | 135168 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_count | operations | 3 | 13 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_read_time | ms | 3 | 1 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_bytes | bytes | 3 | 14520320 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_count | operations | 3 | 40 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | system_disk_write_time | ms | 3 | 94 |
| tensorflow / model_checkpoint / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown | worker_rss_peak | bytes | 3 | 1602183168 |
| filesystem / checkpoint / cpu / unknown | bitdefender_cpu_time | s | 3 | 0.8699999999992656 |
| filesystem / checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 3 | 2293137408 |
| filesystem / checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 3.65 |
| filesystem / checkpoint / cpu / unknown | elapsed | s | 3 | 0.16136634000577033 |
| filesystem / checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 606208 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 10 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 1 |
| filesystem / checkpoint / cpu / unknown | throughput | bytes/s | 3 | 831757899.418184 |
| filesystem / checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 15851520 |
| tensorflow / matmul / cpu / generated | bitdefender_cpu_time | s | 3 | 4.23999999999889 |
| tensorflow / matmul / cpu / generated | bitdefender_rss_peak | bytes | 3 | 2258698240 |
| tensorflow / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 13.233333333333333 |
| tensorflow / matmul / cpu / generated | elapsed | s | 3 | 0.809032830002252 |
| tensorflow / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / matmul / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / matmul / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 495616 |
| tensorflow / matmul / cpu / generated | system_disk_write_count | operations | 3 | 9 |
| tensorflow / matmul / cpu / generated | system_disk_write_time | ms | 3 | 1 |
| tensorflow / matmul / cpu / generated | throughput | GFLOP/s | 3 | 530.8767625645111 |
| tensorflow / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 644321280 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 3 | 4.290000000000713 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 3 | 2254159872 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 10.233333333333334 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.4052256889990531 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.9313549479702488 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 0.10257892200024799 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 2.855590585968457 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 0 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 0 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 479232 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 6 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 1 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 619573248 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 8.490000000002453 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 2470596608 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 9.483333333333333 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.44752681598765776 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 168.088854669585 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.026263883542122658 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 168.088854669585 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 10354.0 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 29.535 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 4.0 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 163840 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 30 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 3 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 1941504 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 63 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 29 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 14300.8190154498 |
| tensorflow / transformer / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1588699136 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | bitdefender_cpu_time | s | 3 | 4.450000000002113 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 3 | 2285670400 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 8.174999999999999 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.1834109429619275 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.4206627479870804 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.3548999649938196 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 76.91691748725 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_per_work | J/work unit | 3 | 2.4036536714765626 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_board_energy_sampled | J | 3 | 76.91691748725 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_memory_peak | MiB | 3 | 230.0 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_power_mean | W | 3 | 23.2225 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | process_wall_time | s | 3 | 3.7128348400001414 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 32768 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 5 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 1 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 765952 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 13 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 5 |
| pytorch / startup / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 859443200 |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 3 | 4.6999999999947875 |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 3 | 2117595136 |
| pytorch / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 9.35 |
| pytorch / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.0492245809873566 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.4078860449953936 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.2106335220159963 |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 3.281915051979013 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 1 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 23 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 8585216 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 42 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 253 |
| pytorch / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 673423360 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_cpu_time | s | 3 | 8.500000000000867 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | bitdefender_rss_peak | bytes | 3 | 2466766848 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | cpu_utilization_mean | % | 3 | 9.54 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | elapsed | s | 3 | 0.21176575095159933 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_GPU-61d3b4c7-83fe-665f-6829-908f52ad434a | J | 3 | 123.79106016748 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/samples | 3 | 0.01934235315116875 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_board_energy_sampled | J | 3 | 123.79106016748 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_memory_peak | MiB | 3 | 10354.0 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_power_mean | W | 3 | 27.664 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | gpu_utilization_mean | % | 3 | 4.2 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_bytes | bytes | 3 | 2347008 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_count | operations | 3 | 58 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | system_disk_write_time | ms | 3 | 93 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | throughput | samples/s | 3 | 30222.073074804095 |
| tensorflow / mlp / GPU-61d3b4c7-83fe-665f-6829-908f52ad434a / generated | worker_rss_peak | bytes | 3 | 1610387456 |

## Failures and contamination

- 3812ce0c2a655b9c: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709308.206478 1132765 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709308.253645 1132765 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709309.626789 1132765 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709310.077274 1132765 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 78, in <module>
    print(json.dumps(measure(json.load(sys.stdin)),allow_nan=False))
                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 52, in measure
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 3812ce0c2a655b9c: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709313.972221 1132837 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709314.018042 1132837 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709315.494461 1132837 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709315.949925 1132837 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 78, in <module>
    print(json.dumps(measure(json.load(sys.stdin)),allow_nan=False))
                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 52, in measure
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 3812ce0c2a655b9c: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709319.865175 1132963 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709319.913586 1132963 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709321.375887 1132963 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709321.828787 1132963 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 78, in <module>
    print(json.dumps(measure(json.load(sys.stdin)),allow_nan=False))
                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 52, in measure
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- fcf84c62a2915c12: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709325.732751 1133038 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709325.781429 1133038 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709327.112623 1133038 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709327.569059 1133038 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- fcf84c62a2915c12: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709331.483467 1133104 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709331.531843 1133104 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709332.876386 1133104 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709333.349765 1133104 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- fcf84c62a2915c12: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709337.270385 1133179 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709337.319277 1133179 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709338.708618 1133179 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709339.170668 1133179 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- ae0ef7da11913fc8: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709343.082605 1133256 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709343.130009 1133256 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709344.508661 1133256 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709344.974420 1133256 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- ae0ef7da11913fc8: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709348.878790 1133361 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709348.926764 1133361 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709350.343532 1133361 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709350.805232 1133361 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- ae0ef7da11913fc8: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709354.702863 1133439 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709354.751160 1133439 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709356.125297 1133439 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709356.597850 1133439 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- f9cbea6a237c9f94: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709360.543230 1133511 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709360.592029 1133511 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709361.957509 1133511 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709362.417654 1133511 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- f9cbea6a237c9f94: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709366.345893 1133587 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709366.394284 1133587 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709367.761609 1133587 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709368.229353 1133587 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- f9cbea6a237c9f94: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709372.115587 1133659 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709372.164110 1133659 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709373.505811 1133659 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709373.964877 1133659 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 3b6bff691e66d82b: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709377.882150 1133746 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709377.930939 1133746 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709379.316635 1133746 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709379.788972 1133746 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 342, in train_tensorflow
    return train_tensorflow_matmul(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 654, in train_tensorflow_matmul
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 3b6bff691e66d82b: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709383.760198 1133834 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709383.807192 1133834 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709385.136406 1133834 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709385.608069 1133834 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 342, in train_tensorflow
    return train_tensorflow_matmul(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 654, in train_tensorflow_matmul
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 3b6bff691e66d82b: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709389.529688 1133912 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709389.577020 1133912 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709390.913357 1133912 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709391.377873 1133912 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 342, in train_tensorflow
    return train_tensorflow_matmul(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 654, in train_tensorflow_matmul
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 4d01688364d8fab9: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709395.293253 1133985 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709395.342852 1133985 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709396.717123 1133985 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709397.173055 1133985 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 4d01688364d8fab9: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709401.089161 1134058 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709401.138121 1134058 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709402.615084 1134058 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709403.080901 1134058 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 4d01688364d8fab9: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709407.018031 1134136 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709407.065305 1134136 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709408.451507 1134136 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709408.907851 1134136 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- c2edfa5e74ae4282: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709412.815814 1134233 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709412.862936 1134233 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709414.194957 1134233 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709414.859127 1134233 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 345, in train_tensorflow
    return train_tensorflow_language(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 574, in train_tensorflow_language
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- c2edfa5e74ae4282: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709418.808128 1134306 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709418.856188 1134306 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709420.231497 1134306 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709420.889152 1134306 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 345, in train_tensorflow
    return train_tensorflow_language(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 574, in train_tensorflow_language
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- c2edfa5e74ae4282: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709424.832166 1134379 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709424.881134 1134379 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709426.262481 1134379 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709426.923867 1134379 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 345, in train_tensorflow
    return train_tensorflow_language(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 574, in train_tensorflow_language
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 793d138b920924f8: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709614.062832 1136469 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709614.110455 1136469 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709615.558942 1136469 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
E0000 00:00:1793709616.982137 1136469 cuda_platform.cc:52] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: CUDA_ERROR_NO_DEVICE: no CUDA-capable device is detected
I0000 00:00:1793709616.982166 1136469 cuda_diagnostics.cc:160] env: CUDA_VISIBLE_DEVICES=""
I0000 00:00:1793709616.982179 1136469 cuda_diagnostics.cc:163] CUDA_VISIBLE_DEVICES is set to an empty string - this hides all GPUs from CUDA
I0000 00:00:1793709616.982192 1136469 cuda_diagnostics.cc:171] verbose logging is disabled. Rerun with verbose logging (usually --v=1 or --vmodule=cuda_diagnostics=1) to get more diagnostic output from this module
I0000 00:00:1793709616.982195 1136469 cuda_diagnostics.cc:176] retrieving CUDA diagnostic information for host: XGM-046057LN
I0000 00:00:1793709616.982227 1136469 cuda_diagnostics.cc:183] hostname: XGM-046057LN
I0000 00:00:1793709616.982289 1136469 cuda_diagnostics.cc:190] libcuda reported version is: 595.99.2
I0000 00:00:1793709616.982326 1136469 cuda_diagnostics.cc:194] kernel reported version is: 595.99.2
I0000 00:00:1793709616.982331 1136469 cuda_diagnostics.cc:284] kernel version seems to match DSO: 595.99.2
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 805, in train_tensorflow_checkpoint
    checkpoint.restore(name).assert_existing_objects_matched()
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/environments/tensorflow/.venv/lib/python3.12/site-packages/tensorflow/python/checkpoint/checkpoint.py", line 904, in assert_existing_objects_matched
    raise AssertionError(
AssertionError: Found 1 Python objects that were not bound to checkpointed values, likely due to changes in the Python program. Showing 1 of 1 unmatched objects: [<tf.Variable 'save_counter:0' shape=() dtype=int64, numpy=0>]
, contamination=[], warnings=[]
- 793d138b920924f8: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709621.022216 1136662 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709621.069095 1136662 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709622.452820 1136662 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
E0000 00:00:1793709623.905838 1136662 cuda_platform.cc:52] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: CUDA_ERROR_NO_DEVICE: no CUDA-capable device is detected
I0000 00:00:1793709623.905865 1136662 cuda_diagnostics.cc:160] env: CUDA_VISIBLE_DEVICES=""
I0000 00:00:1793709623.905874 1136662 cuda_diagnostics.cc:163] CUDA_VISIBLE_DEVICES is set to an empty string - this hides all GPUs from CUDA
I0000 00:00:1793709623.905884 1136662 cuda_diagnostics.cc:171] verbose logging is disabled. Rerun with verbose logging (usually --v=1 or --vmodule=cuda_diagnostics=1) to get more diagnostic output from this module
I0000 00:00:1793709623.905887 1136662 cuda_diagnostics.cc:176] retrieving CUDA diagnostic information for host: XGM-046057LN
I0000 00:00:1793709623.905915 1136662 cuda_diagnostics.cc:183] hostname: XGM-046057LN
I0000 00:00:1793709623.905969 1136662 cuda_diagnostics.cc:190] libcuda reported version is: 595.99.2
I0000 00:00:1793709623.906004 1136662 cuda_diagnostics.cc:194] kernel reported version is: 595.99.2
I0000 00:00:1793709623.906008 1136662 cuda_diagnostics.cc:284] kernel version seems to match DSO: 595.99.2
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 805, in train_tensorflow_checkpoint
    checkpoint.restore(name).assert_existing_objects_matched()
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/environments/tensorflow/.venv/lib/python3.12/site-packages/tensorflow/python/checkpoint/checkpoint.py", line 904, in assert_existing_objects_matched
    raise AssertionError(
AssertionError: Found 1 Python objects that were not bound to checkpointed values, likely due to changes in the Python program. Showing 1 of 1 unmatched objects: [<tf.Variable 'save_counter:0' shape=() dtype=int64, numpy=0>]
, contamination=[], warnings=[]
- 793d138b920924f8: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709627.956191 1136801 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709628.003059 1136801 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709629.343779 1136801 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
E0000 00:00:1793709630.825990 1136801 cuda_platform.cc:52] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: CUDA_ERROR_NO_DEVICE: no CUDA-capable device is detected
I0000 00:00:1793709630.826023 1136801 cuda_diagnostics.cc:160] env: CUDA_VISIBLE_DEVICES=""
I0000 00:00:1793709630.826033 1136801 cuda_diagnostics.cc:163] CUDA_VISIBLE_DEVICES is set to an empty string - this hides all GPUs from CUDA
I0000 00:00:1793709630.826060 1136801 cuda_diagnostics.cc:171] verbose logging is disabled. Rerun with verbose logging (usually --v=1 or --vmodule=cuda_diagnostics=1) to get more diagnostic output from this module
I0000 00:00:1793709630.826063 1136801 cuda_diagnostics.cc:176] retrieving CUDA diagnostic information for host: XGM-046057LN
I0000 00:00:1793709630.826094 1136801 cuda_diagnostics.cc:183] hostname: XGM-046057LN
I0000 00:00:1793709630.826151 1136801 cuda_diagnostics.cc:190] libcuda reported version is: 595.99.2
I0000 00:00:1793709630.826184 1136801 cuda_diagnostics.cc:194] kernel reported version is: 595.99.2
I0000 00:00:1793709630.826187 1136801 cuda_diagnostics.cc:284] kernel version seems to match DSO: 595.99.2
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 805, in train_tensorflow_checkpoint
    checkpoint.restore(name).assert_existing_objects_matched()
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/environments/tensorflow/.venv/lib/python3.12/site-packages/tensorflow/python/checkpoint/checkpoint.py", line 904, in assert_existing_objects_matched
    raise AssertionError(
AssertionError: Found 1 Python objects that were not bound to checkpointed values, likely due to changes in the Python program. Showing 1 of 1 unmatched objects: [<tf.Variable 'save_counter:0' shape=() dtype=int64, numpy=0>]
, contamination=[], warnings=[]
- 1641d581f9aa223e: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709634.841534 1136939 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709634.890295 1136939 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709636.252850 1136939 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
E0000 00:00:1793709637.688203 1136939 cuda_platform.cc:52] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: CUDA_ERROR_NO_DEVICE: no CUDA-capable device is detected
I0000 00:00:1793709637.688229 1136939 cuda_diagnostics.cc:160] env: CUDA_VISIBLE_DEVICES=""
I0000 00:00:1793709637.688239 1136939 cuda_diagnostics.cc:163] CUDA_VISIBLE_DEVICES is set to an empty string - this hides all GPUs from CUDA
I0000 00:00:1793709637.688250 1136939 cuda_diagnostics.cc:171] verbose logging is disabled. Rerun with verbose logging (usually --v=1 or --vmodule=cuda_diagnostics=1) to get more diagnostic output from this module
I0000 00:00:1793709637.688252 1136939 cuda_diagnostics.cc:176] retrieving CUDA diagnostic information for host: XGM-046057LN
I0000 00:00:1793709637.688276 1136939 cuda_diagnostics.cc:183] hostname: XGM-046057LN
I0000 00:00:1793709637.688332 1136939 cuda_diagnostics.cc:190] libcuda reported version is: 595.99.2
I0000 00:00:1793709637.688363 1136939 cuda_diagnostics.cc:194] kernel reported version is: 595.99.2
I0000 00:00:1793709637.688366 1136939 cuda_diagnostics.cc:284] kernel version seems to match DSO: 595.99.2
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 805, in train_tensorflow_checkpoint
    checkpoint.restore(name).assert_existing_objects_matched()
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/environments/tensorflow/.venv/lib/python3.12/site-packages/tensorflow/python/checkpoint/checkpoint.py", line 904, in assert_existing_objects_matched
    raise AssertionError(
AssertionError: Found 1 Python objects that were not bound to checkpointed values, likely due to changes in the Python program. Showing 1 of 1 unmatched objects: [<tf.Variable 'save_counter:0' shape=() dtype=int64, numpy=0>]
, contamination=[], warnings=[]
- 1641d581f9aa223e: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709641.779088 1137079 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709641.826310 1137079 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709643.160277 1137079 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
E0000 00:00:1793709644.600663 1137079 cuda_platform.cc:52] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: CUDA_ERROR_NO_DEVICE: no CUDA-capable device is detected
I0000 00:00:1793709644.600691 1137079 cuda_diagnostics.cc:160] env: CUDA_VISIBLE_DEVICES=""
I0000 00:00:1793709644.600701 1137079 cuda_diagnostics.cc:163] CUDA_VISIBLE_DEVICES is set to an empty string - this hides all GPUs from CUDA
I0000 00:00:1793709644.600712 1137079 cuda_diagnostics.cc:171] verbose logging is disabled. Rerun with verbose logging (usually --v=1 or --vmodule=cuda_diagnostics=1) to get more diagnostic output from this module
I0000 00:00:1793709644.600715 1137079 cuda_diagnostics.cc:176] retrieving CUDA diagnostic information for host: XGM-046057LN
I0000 00:00:1793709644.600741 1137079 cuda_diagnostics.cc:183] hostname: XGM-046057LN
I0000 00:00:1793709644.600802 1137079 cuda_diagnostics.cc:190] libcuda reported version is: 595.99.2
I0000 00:00:1793709644.600835 1137079 cuda_diagnostics.cc:194] kernel reported version is: 595.99.2
I0000 00:00:1793709644.600839 1137079 cuda_diagnostics.cc:284] kernel version seems to match DSO: 595.99.2
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 805, in train_tensorflow_checkpoint
    checkpoint.restore(name).assert_existing_objects_matched()
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/environments/tensorflow/.venv/lib/python3.12/site-packages/tensorflow/python/checkpoint/checkpoint.py", line 904, in assert_existing_objects_matched
    raise AssertionError(
AssertionError: Found 1 Python objects that were not bound to checkpointed values, likely due to changes in the Python program. Showing 1 of 1 unmatched objects: [<tf.Variable 'save_counter:0' shape=() dtype=int64, numpy=0>]
, contamination=[], warnings=[]
- 1641d581f9aa223e: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709648.674637 1137258 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709648.721290 1137258 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709650.118914 1137258 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
E0000 00:00:1793709651.624166 1137258 cuda_platform.cc:52] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: CUDA_ERROR_NO_DEVICE: no CUDA-capable device is detected
I0000 00:00:1793709651.624197 1137258 cuda_diagnostics.cc:160] env: CUDA_VISIBLE_DEVICES=""
I0000 00:00:1793709651.624208 1137258 cuda_diagnostics.cc:163] CUDA_VISIBLE_DEVICES is set to an empty string - this hides all GPUs from CUDA
I0000 00:00:1793709651.624221 1137258 cuda_diagnostics.cc:171] verbose logging is disabled. Rerun with verbose logging (usually --v=1 or --vmodule=cuda_diagnostics=1) to get more diagnostic output from this module
I0000 00:00:1793709651.624224 1137258 cuda_diagnostics.cc:176] retrieving CUDA diagnostic information for host: XGM-046057LN
I0000 00:00:1793709651.624257 1137258 cuda_diagnostics.cc:183] hostname: XGM-046057LN
I0000 00:00:1793709651.624324 1137258 cuda_diagnostics.cc:190] libcuda reported version is: 595.99.2
I0000 00:00:1793709651.624361 1137258 cuda_diagnostics.cc:194] kernel reported version is: 595.99.2
I0000 00:00:1793709651.624366 1137258 cuda_diagnostics.cc:284] kernel version seems to match DSO: 595.99.2
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 805, in train_tensorflow_checkpoint
    checkpoint.restore(name).assert_existing_objects_matched()
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/environments/tensorflow/.venv/lib/python3.12/site-packages/tensorflow/python/checkpoint/checkpoint.py", line 904, in assert_existing_objects_matched
    raise AssertionError(
AssertionError: Found 1 Python objects that were not bound to checkpointed values, likely due to changes in the Python program. Showing 1 of 1 unmatched objects: [<tf.Variable 'save_counter:0' shape=() dtype=int64, numpy=0>]
, contamination=[], warnings=[]
- a8815fbdf9b00350: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709705.365527 1138329 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709705.413175 1138329 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709706.814980 1138329 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709708.445845 1138329 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- a8815fbdf9b00350: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709712.389086 1138449 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709712.437866 1138449 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709713.802433 1138449 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709715.465855 1138449 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- a8815fbdf9b00350: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709719.427439 1138528 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709719.475091 1138528 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709720.829357 1138528 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709722.444438 1138528 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- e026b8c8ce2ad267: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709726.376174 1138607 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709726.422995 1138607 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709727.773800 1138607 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709729.355458 1138607 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- e026b8c8ce2ad267: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709733.279856 1138683 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709733.329433 1138683 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709734.715836 1138683 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709736.326095 1138683 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- e026b8c8ce2ad267: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709740.273589 1138778 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793709740.322287 1138778 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793709741.694863 1138778 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793709743.329540 1138778 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
             ^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
             ^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/media/matheus.f@local.inatel.br/ssd01/src/tests/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
