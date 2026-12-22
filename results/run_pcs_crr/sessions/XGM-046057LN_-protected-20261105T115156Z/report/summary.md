# Benchmark session report

A single session cannot establish Bitdefender overhead. Protection evidence may be incomplete. 

Manifest: 1c0d868faffa731a50cd3b94e4ba912627b812f3fafe8ce3899398140f010eef
Protection state: unknown
Trials recorded: 45
Planned trials: 141. Unfinished trials: 96.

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
    "captured_utc": "2026-11-05T11:52:34.386698+00:00",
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
| tensorflow / mlp / cpu / generated | bitdefender_cpu_time | s | 3 | 11.539999999993938 |
| tensorflow / mlp / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3378249728 |
| tensorflow / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 16.58 |
| tensorflow / mlp / cpu / generated | elapsed | s | 3 | 0.30712562301778235 |
| tensorflow / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 303104 |
| tensorflow / mlp / cpu / generated | system_disk_read_count | operations | 3 | 5 |
| tensorflow / mlp / cpu / generated | system_disk_read_time | ms | 3 | 29 |
| tensorflow / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 3092480 |
| tensorflow / mlp / cpu / generated | system_disk_write_count | operations | 3 | 58 |
| tensorflow / mlp / cpu / generated | system_disk_write_time | ms | 3 | 15 |
| tensorflow / mlp / cpu / generated | throughput | samples/s | 3 | 20838.378566771178 |
| tensorflow / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 582844416 |
| pytorch / transformer / cpu / generated | bitdefender_cpu_time | s | 3 | 28.95000000000016 |
| pytorch / transformer / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3378438144 |
| pytorch / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 48.74 |
| pytorch / transformer / cpu / generated | elapsed | s | 3 | 5.468932190997293 |
| pytorch / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 249856 |
| pytorch / transformer / cpu / generated | system_disk_read_count | operations | 3 | 16 |
| pytorch / transformer / cpu / generated | system_disk_read_time | ms | 3 | 20 |
| pytorch / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 5337088 |
| pytorch / transformer / cpu / generated | system_disk_write_count | operations | 3 | 324 |
| pytorch / transformer / cpu / generated | system_disk_write_time | ms | 3 | 117 |
| pytorch / transformer / cpu / generated | throughput | samples/s | 3 | 1170.246727603496 |
| pytorch / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 756322304 |
| pytorch / cnn / cpu / generated | bitdefender_cpu_time | s | 3 | 18.059999999997217 |
| pytorch / cnn / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3377553408 |
| pytorch / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 31.071428571428573 |
| pytorch / cnn / cpu / generated | elapsed | s | 3 | 1.8640262750268448 |
| pytorch / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| pytorch / cnn / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| pytorch / cnn / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 5562368 |
| pytorch / cnn / cpu / generated | system_disk_write_count | operations | 3 | 214 |
| pytorch / cnn / cpu / generated | system_disk_write_time | ms | 3 | 70 |
| pytorch / cnn / cpu / generated | throughput | samples/s | 3 | 3433.4279970961406 |
| pytorch / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 749391872 |
| pytorch / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 3 | 21.600000000002183 |
| pytorch / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 3 | 3377090560 |
| pytorch / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 28.225 |
| pytorch / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 0.6942844180157408 |
| pytorch / cnn / cpu / cifar10 | elapsed | s | 3 | 2.220677134988364 |
| pytorch / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 1671168 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 87 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 47 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 4714496 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 126 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 50 |
| pytorch / cnn / cpu / cifar10 | throughput | samples/s | 3 | 2882.003826293972 |
| pytorch / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| pytorch / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1049702400 |
| pytorch / mlp / cpu / generated | bitdefender_cpu_time | s | 3 | 12.439999999993347 |
| pytorch / mlp / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3377389568 |
| pytorch / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 20.14 |
| pytorch / mlp / cpu / generated | elapsed | s | 3 | 0.2703913779987488 |
| pytorch / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 163840 |
| pytorch / mlp / cpu / generated | system_disk_read_count | operations | 3 | 6 |
| pytorch / mlp / cpu / generated | system_disk_read_time | ms | 3 | 1 |
| pytorch / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 4120576 |
| pytorch / mlp / cpu / generated | system_disk_write_count | operations | 3 | 281 |
| pytorch / mlp / cpu / generated | system_disk_write_time | ms | 3 | 360 |
| pytorch / mlp / cpu / generated | throughput | samples/s | 3 | 23669.393777894853 |
| pytorch / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 736612352 |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 3 | 71.12999999999676 |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 3 | 3378094080 |
| pytorch / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 49.02173913043478 |
| pytorch / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 19.17149040097138 |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 6414336 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 263 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 439 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 13901824 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 645 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 337 |
| pytorch / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 5341.264443103058 |
| pytorch / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 6.857693672180176 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 6.99393367767334 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1090.0007656709329 |
| pytorch / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 1035579392 |
| tensorflow / transformer / cpu / generated | bitdefender_cpu_time | s | 3 | 13.379999999998233 |
| tensorflow / transformer / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3378343936 |
| tensorflow / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 16.28333333333333 |
| tensorflow / transformer / cpu / generated | elapsed | s | 3 | 0.6193608060129918 |
| tensorflow / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 1085440 |
| tensorflow / transformer / cpu / generated | system_disk_read_count | operations | 3 | 22 |
| tensorflow / transformer / cpu / generated | system_disk_read_time | ms | 3 | 13 |
| tensorflow / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 1249280 |
| tensorflow / transformer / cpu / generated | system_disk_write_count | operations | 3 | 33 |
| tensorflow / transformer / cpu / generated | system_disk_write_time | ms | 3 | 5 |
| tensorflow / transformer / cpu / generated | throughput | samples/s | 3 | 10333.233775638288 |
| tensorflow / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 604110848 |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 3 | 31.87000000000495 |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 3 | 3378524160 |
| tensorflow / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 50.075 |
| tensorflow / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 6.998402205994353 |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 802816 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 12 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 18 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 6574080 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 145 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 56 |
| tensorflow / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 14631.91125429904 |
| tensorflow / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 7.138035774230957 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 7.243905067443848 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1399.5486453498456 |
| tensorflow / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 896192512 |
| pytorch / matmul / cpu / generated | bitdefender_cpu_time | s | 3 | 8.979999999998313 |
| pytorch / matmul / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3378544640 |
| pytorch / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 33.55 |
| pytorch / matmul / cpu / generated | elapsed | s | 3 | 0.9318219959968701 |
| pytorch / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 155648 |
| pytorch / matmul / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| pytorch / matmul / cpu / generated | system_disk_read_time | ms | 3 | 1 |
| pytorch / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 1089536 |
| pytorch / matmul / cpu / generated | system_disk_write_count | operations | 3 | 27 |
| pytorch / matmul / cpu / generated | system_disk_write_time | ms | 3 | 6 |
| pytorch / matmul / cpu / generated | throughput | GFLOP/s | 3 | 460.92143289719326 |
| pytorch / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 568438784 |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_cpu_time | s | 3 | 58.31000000000438 |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_rss_peak | bytes | 3 | 3377737728 |
| pytorch / resnet18 / cpu / cifar10 | cpu_utilization_mean | % | 3 | 49.305263157894736 |
| pytorch / resnet18 / cpu / cifar10 | dataset_load_time | s | 3 | 0.6937956470064819 |
| pytorch / resnet18 / cpu / cifar10 | elapsed | s | 3 | 13.170749350974802 |
| pytorch / resnet18 / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 3096576 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_count | operations | 3 | 93 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_time | ms | 3 | 48 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 10907648 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_count | operations | 3 | 402 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_time | ms | 3 | 829 |
| pytorch / resnet18 / cpu / cifar10 | throughput | samples/s | 3 | 485.9252749750582 |
| pytorch / resnet18 / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.40625 |
| pytorch / resnet18 / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1114677248 |
| tensorflow / cnn / cpu / generated | bitdefender_cpu_time | s | 3 | 16.420000000001096 |
| tensorflow / cnn / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3378114560 |
| tensorflow / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 21.066666666666666 |
| tensorflow / cnn / cpu / generated | elapsed | s | 3 | 0.8154810019768775 |
| tensorflow / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 188416 |
| tensorflow / cnn / cpu / generated | system_disk_read_count | operations | 3 | 3 |
| tensorflow / cnn / cpu / generated | system_disk_read_time | ms | 3 | 9 |
| tensorflow / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 1675264 |
| tensorflow / cnn / cpu / generated | system_disk_write_count | operations | 3 | 41 |
| tensorflow / cnn / cpu / generated | system_disk_write_time | ms | 3 | 13 |
| tensorflow / cnn / cpu / generated | throughput | samples/s | 3 | 7848.128876681629 |
| tensorflow / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 623878144 |
| tensorflow / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 3 | 17.730000000002917 |
| tensorflow / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 3 | 3378606080 |
| tensorflow / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 20.1 |
| tensorflow / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 1.6682407920015976 |
| tensorflow / cnn / cpu / cifar10 | elapsed | s | 3 | 0.9090184270171449 |
| tensorflow / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 450560 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 9 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 15 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 1601536 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 45 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 7 |
| tensorflow / cnn / cpu / cifar10 | throughput | samples/s | 3 | 7040.561345935499 |
| tensorflow / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.34375 |
| tensorflow / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 2521214976 |
| tensorflow / matmul / cpu / generated | bitdefender_cpu_time | s | 3 | 12.540000000005023 |
| tensorflow / matmul / cpu / generated | bitdefender_rss_peak | bytes | 3 | 3378327552 |
| tensorflow / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 21.38 |
| tensorflow / matmul / cpu / generated | elapsed | s | 3 | 0.8401272329792846 |
| tensorflow / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 221184 |
| tensorflow / matmul / cpu / generated | system_disk_read_count | operations | 3 | 4 |
| tensorflow / matmul / cpu / generated | system_disk_read_time | ms | 3 | 38 |
| tensorflow / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 1425408 |
| tensorflow / matmul / cpu / generated | system_disk_write_count | operations | 3 | 64 |
| tensorflow / matmul / cpu / generated | system_disk_write_time | ms | 3 | 29 |
| tensorflow / matmul / cpu / generated | throughput | GFLOP/s | 3 | 511.22819584946166 |
| tensorflow / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 584814592 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 3 | 11.120000000004268 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 3 | 3378245632 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 16.240000000000002 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.6278126690012868 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 3.107961999019608 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 0.11827504099346697 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 4.427221839985577 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 155648 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 2 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 2 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 2760704 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 49 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 36 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 555044864 |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 3 | 11.420000000006212 |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 3 | 3377168384 |
| pytorch / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 17.88 |
| pytorch / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.04935801500687376 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 2.188468483975157 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.8939799609943293 |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 4.959033737017307 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 1884160 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 34 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 6 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 5308416 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 65 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 40 |
| pytorch / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 736280576 |
