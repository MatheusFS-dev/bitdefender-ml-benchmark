# Benchmark session report

A single session cannot establish Bitdefender overhead. Protection evidence may be incomplete. 

Manifest: 78ae3663ba4c32490a523d52f951fb92f0862cd14652c6f44e748b5779ef6638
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
    "captured_utc": "2026-11-03T12:41:43.187886+00:00",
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
| tensorflow / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 6.0 |
| tensorflow / mlp / cpu / generated | elapsed | s | 3 | 0.3624821260000317 |
| tensorflow / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / mlp / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| tensorflow / mlp / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 172032 |
| tensorflow / mlp / cpu / generated | system_disk_write_count | operations | 3 | 11 |
| tensorflow / mlp / cpu / generated | system_disk_write_time | ms | 3 | 57 |
| tensorflow / mlp / cpu / generated | throughput | samples/s | 3 | 17656.042990653394 |
| tensorflow / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 607576064 |
| pytorch / transformer / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 30.6 |
| pytorch / transformer / cpu / generated | elapsed | s | 3 | 2.964528820999476 |
| pytorch / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 100810752 |
| pytorch / transformer / cpu / generated | system_disk_read_count | operations | 3 | 20142 |
| pytorch / transformer / cpu / generated | system_disk_read_time | ms | 3 | 1571 |
| pytorch / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 4562944 |
| pytorch / transformer / cpu / generated | system_disk_write_count | operations | 3 | 134 |
| pytorch / transformer / cpu / generated | system_disk_write_time | ms | 3 | 56 |
| pytorch / transformer / cpu / generated | throughput | samples/s | 3 | 2158.8590924348887 |
| pytorch / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 728858624 |
| pytorch / cnn / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 18.42 |
| pytorch / cnn / cpu / generated | elapsed | s | 3 | 1.164946154000063 |
| pytorch / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 696320 |
| pytorch / cnn / cpu / generated | system_disk_read_count | operations | 3 | 52 |
| pytorch / cnn / cpu / generated | system_disk_read_time | ms | 3 | 73 |
| pytorch / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 356352 |
| pytorch / cnn / cpu / generated | system_disk_write_count | operations | 3 | 12 |
| pytorch / cnn / cpu / generated | system_disk_write_time | ms | 3 | 53 |
| pytorch / cnn / cpu / generated | throughput | samples/s | 3 | 5493.816154527305 |
| pytorch / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 736075776 |
| pytorch / mlp / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / mlp / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 10.75 |
| pytorch / mlp / cpu / generated | elapsed | s | 3 | 0.24755623999953968 |
| pytorch / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 569344 |
| pytorch / mlp / cpu / generated | system_disk_read_count | operations | 3 | 32 |
| pytorch / mlp / cpu / generated | system_disk_read_time | ms | 3 | 12 |
| pytorch / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 17780736 |
| pytorch / mlp / cpu / generated | system_disk_write_count | operations | 3 | 211 |
| pytorch / mlp / cpu / generated | system_disk_write_time | ms | 3 | 79 |
| pytorch / mlp / cpu / generated | throughput | samples/s | 3 | 25852.711286986345 |
| pytorch / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 762482688 |
| tensorflow / transformer / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 7.125 |
| tensorflow / transformer / cpu / generated | elapsed | s | 3 | 0.7420499199997721 |
| tensorflow / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| tensorflow / transformer / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| tensorflow / transformer / cpu / generated | system_disk_read_time | ms | 3 | 9 |
| tensorflow / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 114688 |
| tensorflow / transformer / cpu / generated | system_disk_write_count | operations | 3 | 6 |
| tensorflow / transformer / cpu / generated | system_disk_write_time | ms | 3 | 38 |
| tensorflow / transformer / cpu / generated | throughput | samples/s | 3 | 8624.756674054983 |
| tensorflow / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 637259776 |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 40.14666666666667 |
| pytorch / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 12.8747961629997 |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 32768 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 8 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 42 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 11186176 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 190 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 1011 |
| pytorch / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 7953.523978444239 |
| pytorch / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 6.857665538787842 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 6.9939680099487305 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1090.038188519798 |
| pytorch / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 1088327680 |
| pytorch / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 16.66 |
| pytorch / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 0.46115144100076577 |
| pytorch / cnn / cpu / cifar10 | elapsed | s | 3 | 1.3008145499989041 |
| pytorch / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 20480 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 3 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 25 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 1875968 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 134 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 288 |
| pytorch / cnn / cpu / cifar10 | throughput | samples/s | 3 | 4919.994168273557 |
| pytorch / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| pytorch / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1070809088 |
| tensorflow / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 7.883333333333333 |
| tensorflow / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 1.552187616998708 |
| tensorflow / cnn / cpu / cifar10 | elapsed | s | 3 | 0.6886942809996981 |
| tensorflow / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 12288 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 3 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 17 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 98304 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 10 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 66 |
| tensorflow / cnn / cpu / cifar10 | throughput | samples/s | 3 | 9292.947794934289 |
| tensorflow / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.34375 |
| tensorflow / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 2135150592 |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | cpu_utilization_mean | % | 3 | 37.60769230769231 |
| pytorch / resnet18 / cpu / cifar10 | dataset_load_time | s | 3 | 0.4491283730003488 |
| pytorch / resnet18 / cpu / cifar10 | elapsed | s | 3 | 9.560103417999926 |
| pytorch / resnet18 / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 32768 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_count | operations | 3 | 7 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_time | ms | 3 | 60 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 8654848 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_count | operations | 3 | 132 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_time | ms | 3 | 555 |
| pytorch / resnet18 / cpu / cifar10 | throughput | samples/s | 3 | 669.4488249938772 |
| pytorch / resnet18 / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.40625 |
| pytorch / resnet18 / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1118470144 |
| pytorch / matmul / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / matmul / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 16.166666666666668 |
| pytorch / matmul / cpu / generated | elapsed | s | 3 | 0.5164342129992292 |
| pytorch / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 13590528 |
| pytorch / matmul / cpu / generated | system_disk_read_count | operations | 3 | 2861 |
| pytorch / matmul / cpu / generated | system_disk_read_time | ms | 3 | 409 |
| pytorch / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 4939776 |
| pytorch / matmul / cpu / generated | system_disk_write_count | operations | 3 | 55 |
| pytorch / matmul / cpu / generated | system_disk_write_time | ms | 3 | 60 |
| pytorch / matmul / cpu / generated | throughput | GFLOP/s | 3 | 831.6581643684422 |
| pytorch / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 561864704 |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 52.95 |
| tensorflow / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 8.088260443999388 |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 24576 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 6 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 43 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 880640 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 23 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 118 |
| tensorflow / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 12660.324269845896 |
| tensorflow / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 7.138667106628418 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 7.2456159591674805 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1401.9451710574128 |
| tensorflow / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 960024576 |
| tensorflow / cnn / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 9.719999999999999 |
| tensorflow / cnn / cpu / generated | elapsed | s | 3 | 1.5248953669997718 |
| tensorflow / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| tensorflow / cnn / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| tensorflow / cnn / cpu / generated | system_disk_read_time | ms | 3 | 17 |
| tensorflow / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 12288 |
| tensorflow / cnn / cpu / generated | system_disk_write_count | operations | 3 | 2 |
| tensorflow / cnn / cpu / generated | system_disk_write_time | ms | 3 | 17 |
| tensorflow / cnn / cpu / generated | throughput | samples/s | 3 | 4197.009275850832 |
| tensorflow / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 671907840 |
| tensorflow / matmul / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / matmul / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 9.025 |
| tensorflow / matmul / cpu / generated | elapsed | s | 3 | 0.42756850499972643 |
| tensorflow / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / matmul / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| tensorflow / matmul / cpu / generated | system_disk_read_time | ms | 3 | 8 |
| tensorflow / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 176128 |
| tensorflow / matmul / cpu / generated | system_disk_write_count | operations | 3 | 8 |
| tensorflow / matmul / cpu / generated | system_disk_write_time | ms | 3 | 40 |
| tensorflow / matmul / cpu / generated | throughput | GFLOP/s | 3 | 1004.5097442344936 |
| tensorflow / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 612794368 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 5.6 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.32370931900004507 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.4100143930008926 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 0.07535246500083304 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 2.118316435999077 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 1 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 0 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 73728 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 3 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 24 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 488079360 |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 7.1 |
| pytorch / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.03518348500074353 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.5820391920005932 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.2022999490000075 |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 3.605020280001554 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 851968 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 33 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 14 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 178851840 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 1482 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 823 |
| pytorch / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 761876480 |
