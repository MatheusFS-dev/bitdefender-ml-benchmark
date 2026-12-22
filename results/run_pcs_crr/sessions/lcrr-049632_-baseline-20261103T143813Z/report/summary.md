# Benchmark session report

A single session cannot establish Bitdefender overhead. Protection evidence may be incomplete. 

Manifest: 23747197b5b976beb6a6cc1376a2754f8a9a171a968fab54e854fc9db54279b8
Protection state: unknown
Trials recorded: 45
Planned trials: 141. Unfinished trials: 96.

## Environment

```json
{
  "condition": "baseline",
  "hardware": {
    "cpu": "Intel(R) Xeon(R) Silver 4316 CPU @ 2.30GHz",
    "logical_cpus": 40,
    "physical_cores": 20,
    "effective_cpus": 40,
    "memory_bytes": 65927753728,
    "storage_total_bytes": 556307947520,
    "gpus": [
      "GPU-3779a262-b84b-c91d-88a4-8865b7aa244b, NVIDIA GeForce RTX 4070, 595.99.02, 12282, 200.00"
    ]
  },
  "software": {
    "system": "Linux",
    "distribution": "Ubuntu 26.04.1 LTS",
    "kernel": "7.0.0-42-generic",
    "architecture": "x86_64",
    "python": "3.13.0 | packaged by conda-forge | (main, Nov 27 2024, 19:18:50) [GCC 13.3.0]",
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
      "ondemand"
    ],
    "lock_hashes": {
      "uv.lock": "8915ec9b3ea0f5bdbddf4bcb799bf030a610819381f91ad049dd3a7b1262c2e5",
      "environments/pytorch/uv.lock": "f2fd9edd79f0e44a0a99f1b4aaeab3f9a2985b8f7a7bcd966ff49bc4207e28f2",
      "environments/tensorflow/uv.lock": "de698f6f2e7f8f348fcd29f2ab346aa5747df0673876382a1cbd10b0bb41e2f8"
    }
  },
  "protection": {
    "schema_version": 1,
    "captured_utc": "2026-11-03T14:38:21.586894+00:00",
    "claimed_condition": "baseline",
    "observed_state": "unknown",
    "product_status": {
      "product_version": null,
      "signatures_version": null,
      "antimalware_module": "unknown"
    },
    "status_error": "[Errno 2] No such file or directory: '/opt/bitdefender-security-tools/bin/bduitool'",
    "components": [],
    "source": "bduitool get ps and procfs",
    "visibility": "partial"
  }
}
```

| Case | Metric | Unit | Count | Median |
| --- | --- | --- | ---: | ---: |
| tensorflow / mlp / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / mlp / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 5.866666666666667 |
| tensorflow / mlp / cpu / generated | elapsed | s | 3 | 0.4518174880013248 |
| tensorflow / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / mlp / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| tensorflow / mlp / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 159744 |
| tensorflow / mlp / cpu / generated | system_disk_write_count | operations | 3 | 8 |
| tensorflow / mlp / cpu / generated | system_disk_write_time | ms | 3 | 41 |
| tensorflow / mlp / cpu / generated | throughput | samples/s | 3 | 14165.011691582053 |
| tensorflow / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 616927232 |
| pytorch / transformer / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 28.650000000000002 |
| pytorch / transformer / cpu / generated | elapsed | s | 3 | 2.811464877999242 |
| pytorch / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 1343488 |
| pytorch / transformer / cpu / generated | system_disk_read_count | operations | 3 | 58 |
| pytorch / transformer / cpu / generated | system_disk_read_time | ms | 3 | 28 |
| pytorch / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 2174976 |
| pytorch / transformer / cpu / generated | system_disk_write_count | operations | 3 | 25 |
| pytorch / transformer / cpu / generated | system_disk_write_time | ms | 3 | 128 |
| pytorch / transformer / cpu / generated | throughput | samples/s | 3 | 2276.3933670601327 |
| pytorch / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 781279232 |
| pytorch / cnn / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 16.175 |
| pytorch / cnn / cpu / generated | elapsed | s | 3 | 1.017670586999884 |
| pytorch / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| pytorch / cnn / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| pytorch / cnn / cpu / generated | system_disk_read_time | ms | 3 | 8 |
| pytorch / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 122880 |
| pytorch / cnn / cpu / generated | system_disk_write_count | operations | 3 | 8 |
| pytorch / cnn / cpu / generated | system_disk_write_time | ms | 3 | 57 |
| pytorch / cnn / cpu / generated | throughput | samples/s | 3 | 6288.871941231341 |
| pytorch / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 737214464 |
| pytorch / mlp / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / mlp / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 7.8 |
| pytorch / mlp / cpu / generated | elapsed | s | 3 | 0.15143028700003924 |
| pytorch / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / mlp / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| pytorch / mlp / cpu / generated | system_disk_read_time | ms | 3 | 9 |
| pytorch / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 6160384 |
| pytorch / mlp / cpu / generated | system_disk_write_count | operations | 3 | 70 |
| pytorch / mlp / cpu / generated | system_disk_write_time | ms | 3 | 194 |
| pytorch / mlp / cpu / generated | throughput | samples/s | 3 | 42263.67212787717 |
| pytorch / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 709189632 |
| tensorflow / transformer / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 8.016666666666666 |
| tensorflow / transformer / cpu / generated | elapsed | s | 3 | 0.7760884039998928 |
| tensorflow / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| tensorflow / transformer / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| tensorflow / transformer / cpu / generated | system_disk_read_time | ms | 3 | 9 |
| tensorflow / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 1015808 |
| tensorflow / transformer / cpu / generated | system_disk_write_count | operations | 3 | 32 |
| tensorflow / transformer / cpu / generated | system_disk_write_time | ms | 3 | 120 |
| tensorflow / transformer / cpu / generated | throughput | samples/s | 3 | 8246.483218941234 |
| tensorflow / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 640839680 |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 39.5 |
| pytorch / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 13.151595745001032 |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 32768 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 8 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 60 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 770048 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 45 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 148 |
| pytorch / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 7786.127401226015 |
| pytorch / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 6.857665538787842 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 6.9939680099487305 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1090.038188519798 |
| pytorch / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 1092960256 |
| pytorch / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 17.883333333333333 |
| pytorch / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 0.5702131720008765 |
| pytorch / cnn / cpu / cifar10 | elapsed | s | 3 | 1.3660949379991507 |
| pytorch / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 12288 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 3 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 10 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 4411392 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 205 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 202 |
| pytorch / cnn / cpu / cifar10 | throughput | samples/s | 3 | 4684.886695630212 |
| pytorch / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| pytorch / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1070039040 |
| tensorflow / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 7.5 |
| tensorflow / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 1.2250044560005335 |
| tensorflow / cnn / cpu / cifar10 | elapsed | s | 3 | 0.7476438890007557 |
| tensorflow / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 8192 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 2 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 8 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 729088 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 67 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 82 |
| tensorflow / cnn / cpu / cifar10 | throughput | samples/s | 3 | 8560.225120750678 |
| tensorflow / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| tensorflow / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 2201796608 |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | cpu_utilization_mean | % | 3 | 37.34166666666667 |
| pytorch / resnet18 / cpu / cifar10 | dataset_load_time | s | 3 | 0.4467935940010648 |
| pytorch / resnet18 / cpu / cifar10 | elapsed | s | 3 | 9.402152687000125 |
| pytorch / resnet18 / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 28672 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_count | operations | 3 | 7 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_time | ms | 3 | 51 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 3956736 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_count | operations | 3 | 155 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_time | ms | 3 | 422 |
| pytorch / resnet18 / cpu / cifar10 | throughput | samples/s | 3 | 680.6951783338886 |
| pytorch / resnet18 / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.40625 |
| pytorch / resnet18 / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1125474304 |
| pytorch / matmul / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / matmul / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 9.55 |
| pytorch / matmul / cpu / generated | elapsed | s | 3 | 0.3035992980003357 |
| pytorch / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 86016 |
| pytorch / matmul / cpu / generated | system_disk_write_count | operations | 3 | 3 |
| pytorch / matmul / cpu / generated | system_disk_write_time | ms | 3 | 24 |
| pytorch / matmul / cpu / generated | throughput | GFLOP/s | 3 | 1414.6828811162966 |
| pytorch / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 527941632 |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 53.06666666666667 |
| tensorflow / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 8.087985443002253 |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 24576 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 6 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 43 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 1605632 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 66 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 233 |
| tensorflow / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 12660.754735729248 |
| tensorflow / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 7.138792037963867 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 7.247739791870117 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1404.9258321513646 |
| tensorflow / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 979275776 |
| tensorflow / cnn / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 9.719999999999999 |
| tensorflow / cnn / cpu / generated | elapsed | s | 3 | 1.5261503640012961 |
| tensorflow / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| tensorflow / cnn / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| tensorflow / cnn / cpu / generated | system_disk_read_time | ms | 3 | 9 |
| tensorflow / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 417792 |
| tensorflow / cnn / cpu / generated | system_disk_write_count | operations | 3 | 8 |
| tensorflow / cnn / cpu / generated | system_disk_write_time | ms | 3 | 57 |
| tensorflow / cnn / cpu / generated | throughput | samples/s | 3 | 4193.5579553382495 |
| tensorflow / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 673021952 |
| tensorflow / matmul / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / matmul / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 9.175 |
| tensorflow / matmul / cpu / generated | elapsed | s | 3 | 0.534498066001106 |
| tensorflow / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / matmul / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| tensorflow / matmul / cpu / generated | system_disk_read_time | ms | 3 | 8 |
| tensorflow / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 8192 |
| tensorflow / matmul / cpu / generated | system_disk_write_count | operations | 3 | 2 |
| tensorflow / matmul / cpu / generated | system_disk_write_time | ms | 3 | 17 |
| tensorflow / matmul / cpu / generated | throughput | GFLOP/s | 3 | 803.5515129424458 |
| tensorflow / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 612306944 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 5.566666666666666 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.32648676300050283 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.4136044599999877 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 0.07388692600034119 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 2.1486572100002377 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 1 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 8 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 4096 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 1 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 8 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 590438400 |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 6.0 |
| pytorch / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.025213979999534786 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.195908347999648 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 0.7476155109998217 |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 2.449773845000891 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 1 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 9 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 94208 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 6 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 49 |
| pytorch / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 762064896 |
