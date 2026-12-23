# Benchmark session report

A single session cannot establish Bitdefender overhead. Protection evidence may be incomplete. 

Manifest: 2d29bcbdeb2b73f4c7828c22ef662f5fe12b8d32946a738f5082f201dc1ebc6d
Protection state: unknown
Trials recorded: 141
Planned trials: 141. Unfinished trials: 0.

## Environment

```json
{
  "condition": "baseline",
  "hardware": {
    "cpu": "Intel(R) Xeon(R) Silver 4316 CPU @ 2.30GHz",
    "logical_cpus": 40,
    "physical_cores": 20,
    "effective_cpus": 4,
    "memory_bytes": 201928704000,
    "storage_total_bytes": 424158625792,
    "gpus": [
      "GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6, NVIDIA GeForce RTX 4070, 595.99.02, 12282, 200.00"
    ]
  },
  "software": {
    "system": "Linux",
    "distribution": "Ubuntu 24.04.4 LTS",
    "kernel": "7.0.0-43-generic",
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
      "schedutil"
    ],
    "lock_hashes": {
      "uv.lock": "8915ec9b3ea0f5bdbddf4bcb799bf030a610819381f91ad049dd3a7b1262c2e5",
      "environments/pytorch/uv.lock": "f2fd9edd79f0e44a0a99f1b4aaeab3f9a2985b8f7a7bcd966ff49bc4207e28f2",
      "environments/tensorflow/uv.lock": "de698f6f2e7f8f348fcd29f2ab346aa5747df0673876382a1cbd10b0bb41e2f8"
    }
  },
  "protection": {
    "schema_version": 1,
    "captured_utc": "2026-12-22T18:11:11.820837+00:00",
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
| tensorflow / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 12.32 |
| tensorflow / mlp / cpu / generated | elapsed | s | 3 | 0.2712051809994591 |
| tensorflow / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / mlp / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / mlp / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 135168 |
| tensorflow / mlp / cpu / generated | system_disk_write_count | operations | 3 | 9 |
| tensorflow / mlp / cpu / generated | system_disk_write_time | ms | 3 | 2 |
| tensorflow / mlp / cpu / generated | throughput | samples/s | 3 | 23598.369236215898 |
| tensorflow / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 703045632 |
| pytorch / transformer / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 15.5875 |
| pytorch / transformer / cpu / generated | elapsed | s | 3 | 4.3928691050005 |
| pytorch / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / transformer / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / transformer / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 339968 |
| pytorch / transformer / cpu / generated | system_disk_write_count | operations | 3 | 29 |
| pytorch / transformer / cpu / generated | system_disk_write_time | ms | 3 | 9 |
| pytorch / transformer / cpu / generated | throughput | samples/s | 3 | 1456.906601818556 |
| pytorch / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 849694720 |
| pytorch / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 14.781818181818181 |
| pytorch / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 0.6258498150000378 |
| pytorch / cnn / cpu / cifar10 | elapsed | s | 3 | 3.8107026659999974 |
| pytorch / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 0 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 0 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 815104 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 14 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 4 |
| pytorch / cnn / cpu / cifar10 | throughput | samples/s | 3 | 1679.4802851196798 |
| pytorch / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| pytorch / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1199874048 |
| pytorch / cnn / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 15.0625 |
| pytorch / cnn / cpu / generated | elapsed | s | 3 | 3.5404504299986 |
| pytorch / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / cnn / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / cnn / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 151552 |
| pytorch / cnn / cpu / generated | system_disk_write_count | operations | 3 | 9 |
| pytorch / cnn / cpu / generated | system_disk_write_time | ms | 3 | 2 |
| pytorch / cnn / cpu / generated | throughput | samples/s | 3 | 1807.6795951645424 |
| pytorch / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 938717184 |
| tensorflow / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 13.325 |
| tensorflow / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 1.5713992410001083 |
| tensorflow / cnn / cpu / cifar10 | elapsed | s | 3 | 1.66626240199912 |
| tensorflow / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 0 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 0 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 221184 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 11 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 3 |
| tensorflow / cnn / cpu / cifar10 | throughput | samples/s | 3 | 3840.9316517743646 |
| tensorflow / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.4375 |
| tensorflow / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 2738831360 |
| pytorch / mlp / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / mlp / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 12.44 |
| pytorch / mlp / cpu / generated | elapsed | s | 3 | 0.26334619999943243 |
| pytorch / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / mlp / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / mlp / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 9273344 |
| pytorch / mlp / cpu / generated | system_disk_write_count | operations | 3 | 38 |
| pytorch / mlp / cpu / generated | system_disk_write_time | ms | 3 | 87 |
| pytorch / mlp / cpu / generated | throughput | samples/s | 3 | 24302.61002442334 |
| pytorch / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 901971968 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | cpu_utilization_mean | % | 3 | 12.8625 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | elapsed | s | 3 | 0.649658222000653 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 215.80872489564 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_per_work | J/samples | 3 | 0.03372011326494375 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_sampled | J | 3 | 215.80872489564 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_memory_peak | MiB | 3 | 10361.0 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_power_mean | W | 3 | 28.3125 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_utilization_mean | % | 3 | 1.375 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_bytes | bytes | 3 | 380928 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_count | operations | 3 | 26 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_time | ms | 3 | 10 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | throughput | samples/s | 3 | 9851.333798702492 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | worker_rss_peak | bytes | 3 | 2104033280 |
| sklearn / forest / cpu / generated | accuracy | fraction | 3 | 0.9315 |
| sklearn / forest / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| sklearn / forest / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| sklearn / forest / cpu / generated | cpu_utilization_mean | % | 3 | 12.6375 |
| sklearn / forest / cpu / generated | elapsed | s | 3 | 5.31885420099934 |
| sklearn / forest / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / forest / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / forest / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / forest / cpu / generated | prediction_time | s | 3 | 0.028406822000761167 |
| sklearn / forest / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| sklearn / forest / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| sklearn / forest / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| sklearn / forest / cpu / generated | system_disk_write_bytes | bytes | 3 | 270336 |
| sklearn / forest / cpu / generated | system_disk_write_count | operations | 3 | 13 |
| sklearn / forest / cpu / generated | system_disk_write_time | ms | 3 | 6 |
| sklearn / forest / cpu / generated | worker_rss_peak | bytes | 3 | 166797312 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | bitdefender_cpu_time | s | 0 | None |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | checkpoint_size | bytes | 3 | 12723571 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | cpu_utilization_mean | % | 3 | 12.9 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 129.20678440216 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_per_work | J/work unit | 3 | 129.20678440216 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_sampled | J | 3 | 129.20678440216 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_memory_peak | MiB | 3 | 267.0 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_power_mean | W | 3 | 20.548571428571428 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | load_time | s | 3 | 0.009269180000046617 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | save_time | s | 3 | 0.017455773000619956 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_count | operations | 3 | 0 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_time | ms | 3 | 0 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_bytes | bytes | 3 | 118784 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_count | operations | 3 | 8 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_time | ms | 3 | 2 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | worker_rss_peak | bytes | 3 | 1393573888 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | cpu_utilization_mean | % | 3 | 12.3 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | elapsed | s | 3 | 0.026095597000676207 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 35.59368063552 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_per_work | J/FLOP | 3 | 8.287299572378398e-11 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_sampled | J | 3 | 35.59368063552 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_memory_peak | MiB | 3 | 215.0 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_power_mean | W | 3 | 16.400000000000002 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_utilization_mean | % | 3 | 0.6666666666666666 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_bytes | bytes | 3 | 114688 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_count | operations | 3 | 5 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_time | ms | 3 | 2 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | throughput | GFLOP/s | 3 | 16458.589914186312 |
| pytorch / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | worker_rss_peak | bytes | 3 | 967573504 |
| filesystem / checkpoint / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 11.966666666666667 |
| filesystem / checkpoint / cpu / unknown | elapsed | s | 3 | 0.442722636000326 |
| filesystem / checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 20480 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 4 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 1 |
| filesystem / checkpoint / cpu / unknown | throughput | bytes/s | 3 | 303164367.67850554 |
| filesystem / checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 15507456 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 13.033333333333333 |
| tensorflow / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.026000989999374724 |
| tensorflow / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.11260563100040599 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 274432 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 30 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 9 |
| tensorflow / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 678121472 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | cpu_utilization_mean | % | 3 | 13.114285714285714 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | elapsed | s | 3 | 0.6078324760001124 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 176.17795534333004 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_per_work | J/samples | 3 | 0.02752780552239532 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_sampled | J | 3 | 176.17795534333004 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_power_mean | W | 3 | 27.36 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_utilization_mean | % | 3 | 0.8571428571428571 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_bytes | bytes | 3 | 212992 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_count | operations | 3 | 11 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_time | ms | 3 | 3 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | throughput | samples/s | 3 | 10529.216935093176 |
| tensorflow / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | worker_rss_peak | bytes | 3 | 1712082944 |
| filesystem / sequential / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / sequential / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / sequential / cpu / unknown | cpu_utilization_mean | % | 3 | 11.8 |
| filesystem / sequential / cpu / unknown | elapsed | s | 3 | 0.2788192200005142 |
| filesystem / sequential / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / sequential / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / sequential / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / sequential / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / sequential / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / sequential / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / sequential / cpu / unknown | system_disk_write_bytes | bytes | 3 | 4096 |
| filesystem / sequential / cpu / unknown | system_disk_write_count | operations | 3 | 1 |
| filesystem / sequential / cpu / unknown | system_disk_write_time | ms | 3 | 0 |
| filesystem / sequential / cpu / unknown | throughput | bytes/s | 3 | 481379038.3595237 |
| filesystem / sequential / cpu / unknown | worker_rss_peak | bytes | 3 | 15998976 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | cpu_utilization_mean | % | 3 | 12.42 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | elapsed | s | 3 | 0.531374506001157 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 84.81545774905 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_per_work | J/samples | 3 | 0.013252415273289062 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_sampled | J | 3 | 84.81545774905 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_memory_peak | MiB | 3 | 253.0 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_power_mean | W | 3 | 20.49 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_utilization_mean | % | 3 | 2.8 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | peak_allocated_memory | bytes | 3 | 33156608 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | peak_reserved_memory | bytes | 3 | 46137344 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_bytes | bytes | 3 | 114688 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_count | operations | 3 | 6 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_time | ms | 3 | 1 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | throughput | samples/s | 3 | 12044.236085323342 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | worker_rss_peak | bytes | 3 | 1693794304 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 13.014285714285714 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | first_training_step_time | s | 3 | 1.523847045000366 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | framework_import_time | s | 3 | 2.845932549000281 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.6740716719996271 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 174.42418206182998 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_board_energy_per_work | J/work unit | 3 | 5.450755689432187 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_board_energy_sampled | J | 3 | 174.42418206182998 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_power_mean | W | 3 | 26.99 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | process_wall_time | s | 3 | 6.795482130999517 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 0 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 0 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 126976 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 10 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 4 |
| tensorflow / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 1685970944 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | cpu_utilization_mean | % | 3 | 12.379999999999999 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | elapsed | s | 3 | 0.35784324999985984 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 88.58681917875501 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_per_work | J/samples | 3 | 0.01384169049668047 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_sampled | J | 3 | 88.58681917875501 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_memory_peak | MiB | 3 | 229.0 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_power_mean | W | 3 | 21.322 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_utilization_mean | % | 3 | 0.4 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | peak_allocated_memory | bytes | 3 | 19809792 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | peak_reserved_memory | bytes | 3 | 25165824 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_bytes | bytes | 3 | 319488 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_count | operations | 3 | 9 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_time | ms | 3 | 5 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | throughput | samples/s | 3 | 17884.925871879677 |
| pytorch / mlp / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | worker_rss_peak | bytes | 3 | 1408720896 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | cpu_utilization_mean | % | 3 | 12.585714285714285 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | dataset_load_time | s | 3 | 0.6600371109998378 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | elapsed | s | 3 | 1.1636906229996384 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 182.468194165195 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.028510655338311718 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_board_energy_sampled | J | 3 | 182.468194165195 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_memory_peak | MiB | 3 | 253.0 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_power_mean | W | 3 | 27.481428571428573 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_utilization_mean | % | 3 | 1.0 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | peak_allocated_memory | bytes | 3 | 33550336 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | peak_reserved_memory | bytes | 3 | 46137344 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_read_count | operations | 3 | 0 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_read_time | ms | 3 | 0 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_write_bytes | bytes | 3 | 114688 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_write_count | operations | 3 | 8 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_write_time | ms | 3 | 2 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | throughput | samples/s | 3 | 5499.743551686236 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | validation_batch_accuracy | fraction | 3 | 0.46875 |
| pytorch / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | worker_rss_peak | bytes | 3 | 1901109248 |
| filesystem / metadata_remove / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / metadata_remove / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / metadata_remove / cpu / unknown | cpu_utilization_mean | % | 3 | 12.166666666666666 |
| filesystem / metadata_remove / cpu / unknown | elapsed | s | 3 | 0.07103264100078377 |
| filesystem / metadata_remove / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / metadata_remove / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / metadata_remove / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_bytes | bytes | 3 | 151552 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_count | operations | 3 | 12 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_time | ms | 3 | 3 |
| filesystem / metadata_remove / cpu / unknown | throughput | operations/s | 3 | 28831.81550264198 |
| filesystem / metadata_remove / cpu / unknown | worker_rss_peak | bytes | 3 | 16478208 |
| filesystem / random_read / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / random_read / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / random_read / cpu / unknown | cpu_utilization_mean | % | 3 | 11.833333333333334 |
| filesystem / random_read / cpu / unknown | elapsed | s | 3 | 0.29480390199933026 |
| filesystem / random_read / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / random_read / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / random_read / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / random_read / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / random_read / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / random_read / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / random_read / cpu / unknown | system_disk_write_bytes | bytes | 3 | 8192 |
| filesystem / random_read / cpu / unknown | system_disk_write_count | operations | 3 | 2 |
| filesystem / random_read / cpu / unknown | system_disk_write_time | ms | 3 | 0 |
| filesystem / random_read / cpu / unknown | throughput | operations/s | 3 | 33920.853598548085 |
| filesystem / random_read / cpu / unknown | worker_rss_peak | bytes | 3 | 15613952 |
| tensorflow / transformer / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 12.633333333333333 |
| tensorflow / transformer / cpu / generated | elapsed | s | 3 | 0.7209943839989137 |
| tensorflow / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / transformer / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / transformer / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 716800 |
| tensorflow / transformer / cpu / generated | system_disk_write_count | operations | 3 | 15 |
| tensorflow / transformer / cpu / generated | system_disk_write_time | ms | 3 | 12 |
| tensorflow / transformer / cpu / generated | throughput | samples/s | 3 | 8876.629474564177 |
| tensorflow / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 725413888 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | bitdefender_cpu_time | s | 0 | None |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | checkpoint_size | bytes | 3 | 12723571 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | cpu_utilization_mean | % | 3 | 12.557142857142857 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 131.643379349805 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_per_work | J/work unit | 3 | 131.643379349805 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_sampled | J | 3 | 131.643379349805 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_memory_peak | MiB | 3 | 267.0 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_power_mean | W | 3 | 20.911428571428573 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | load_time | s | 3 | 0.011235342999498243 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | save_time | s | 3 | 0.04558960699978343 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_count | operations | 3 | 0 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_time | ms | 3 | 0 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_bytes | bytes | 3 | 13094912 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_count | operations | 3 | 22 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_time | ms | 3 | 81 |
| pytorch / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | worker_rss_peak | bytes | 3 | 1393659904 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | cpu_utilization_mean | % | 3 | 12.371428571428572 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | elapsed | s | 3 | 2.356646112000817 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 169.56514055917 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_per_work | J/samples | 3 | 0.026494553212370313 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_sampled | J | 3 | 169.56514055917 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_memory_peak | MiB | 3 | 237.0 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_power_mean | W | 3 | 25.557142857142857 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_utilization_mean | % | 3 | 1.7142857142857142 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | peak_allocated_memory | bytes | 3 | 27250688 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | peak_reserved_memory | bytes | 3 | 33554432 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_bytes | bytes | 3 | 135168 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_count | operations | 3 | 11 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_time | ms | 3 | 4 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | throughput | samples/s | 3 | 2715.7238277775755 |
| pytorch / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | worker_rss_peak | bytes | 3 | 1488904192 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | cpu_utilization_mean | % | 3 | 12.5 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | elapsed | s | 3 | 0.02259802799926547 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 70.087233192815 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_per_work | J/FLOP | 3 | 1.6318455616201973e-10 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_sampled | J | 3 | 70.087233192815 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_memory_peak | MiB | 3 | 10341.0 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_power_mean | W | 3 | 21.997500000000002 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_bytes | bytes | 3 | 131072 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_count | operations | 3 | 5 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_time | ms | 3 | 1 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | throughput | GFLOP/s | 3 | 19005.93846569092 |
| tensorflow / matmul / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | worker_rss_peak | bytes | 3 | 1525063680 |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 16.962962962962962 |
| tensorflow / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 22.004415601999426 |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 0 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 0 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 1605632 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 87 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 36 |
| tensorflow / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 4653.611432002559 |
| tensorflow / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 7.139464855194092 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 7.24676513671875 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1403.557181041543 |
| tensorflow / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 983896064 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12723443 |
| pytorch / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 12.642857142857142 |
| pytorch / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.014469929999904707 |
| pytorch / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.0582956970010855 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 13316096 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 36 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 139 |
| pytorch / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 900849664 |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | cpu_utilization_mean | % | 3 | 17.458620689655174 |
| pytorch / resnet18 / cpu / cifar10 | dataset_load_time | s | 3 | 0.506659333999778 |
| pytorch / resnet18 / cpu / cifar10 | elapsed | s | 3 | 24.01428849200056 |
| pytorch / resnet18 / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_count | operations | 3 | 0 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_time | ms | 3 | 0 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 2187264 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_count | operations | 3 | 97 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_time | ms | 3 | 37 |
| pytorch / resnet18 / cpu / cifar10 | throughput | samples/s | 3 | 266.5080001071826 |
| pytorch / resnet18 / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.34375 |
| pytorch / resnet18 / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1257529344 |
| filesystem / small_files / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / small_files / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / small_files / cpu / unknown | cpu_utilization_mean | % | 3 | 13.3 |
| filesystem / small_files / cpu / unknown | elapsed | s | 3 | 0.9762990409999475 |
| filesystem / small_files / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / small_files / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / small_files / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / small_files / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / small_files / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / small_files / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / small_files / cpu / unknown | system_disk_write_bytes | bytes | 3 | 106496 |
| filesystem / small_files / cpu / unknown | system_disk_write_count | operations | 3 | 4 |
| filesystem / small_files / cpu / unknown | system_disk_write_time | ms | 3 | 2 |
| filesystem / small_files / cpu / unknown | throughput | operations/s | 3 | 2097.7179265713426 |
| filesystem / small_files / cpu / unknown | worker_rss_peak | bytes | 3 | 17158144 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | cpu_utilization_mean | % | 3 | 13.445454545454545 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | elapsed | s | 3 | 1.1013922940001066 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 416.7042917849251 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_board_energy_per_work | J/tokens | 3 | 0.004069377849462159 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_board_energy_sampled | J | 3 | 416.7042917849251 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_power_mean | W | 3 | 38.231 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_utilization_mean | % | 3 | 4.454545454545454 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_read_count | operations | 3 | 0 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_read_time | ms | 3 | 0 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_write_bytes | bytes | 3 | 421888 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_write_count | operations | 3 | 57 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_write_time | ms | 3 | 16 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | throughput | tokens/s | 3 | 92973.23084411383 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | training_loss | nats/token | 3 | 7.13829231262207 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | validation_batch_loss | nats/token | 3 | 7.245976448059082 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | validation_batch_perplexity | ratio | 3 | 1402.4506478221188 |
| tensorflow / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | worker_rss_peak | bytes | 3 | 1910251520 |
| sklearn / hist_gradient / cpu / generated | accuracy | fraction | 3 | 0.9535 |
| sklearn / hist_gradient / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| sklearn / hist_gradient / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| sklearn / hist_gradient / cpu / generated | cpu_utilization_mean | % | 3 | 14.575 |
| sklearn / hist_gradient / cpu / generated | elapsed | s | 3 | 1.2042518939997535 |
| sklearn / hist_gradient / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / hist_gradient / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / hist_gradient / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / hist_gradient / cpu / generated | prediction_time | s | 3 | 0.014682018998428248 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_bytes | bytes | 3 | 8867840 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_count | operations | 3 | 40 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_time | ms | 3 | 99 |
| sklearn / hist_gradient / cpu / generated | worker_rss_peak | bytes | 3 | 167616512 |
| pytorch / matmul / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / matmul / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 14.375 |
| pytorch / matmul / cpu / generated | elapsed | s | 3 | 1.5850935150010628 |
| pytorch / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 155648 |
| pytorch / matmul / cpu / generated | system_disk_write_count | operations | 3 | 6 |
| pytorch / matmul / cpu / generated | system_disk_write_time | ms | 3 | 2 |
| pytorch / matmul / cpu / generated | throughput | GFLOP/s | 3 | 270.95986800483 |
| pytorch / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 659329024 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | cpu_utilization_mean | % | 3 | 12.65 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | dataset_load_time | s | 3 | 0.6474995899989153 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | elapsed | s | 3 | 4.120407123000405 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 351.944224290525 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.054991285045394536 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_board_energy_sampled | J | 3 | 351.944224290525 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_memory_peak | MiB | 3 | 475.0 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_power_mean | W | 3 | 34.595 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_utilization_mean | % | 3 | 11.3 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | peak_allocated_memory | bytes | 3 | 245591040 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | peak_reserved_memory | bytes | 3 | 276824064 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_read_count | operations | 3 | 0 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_read_time | ms | 3 | 0 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_write_bytes | bytes | 3 | 339968 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_write_count | operations | 3 | 36 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_write_time | ms | 3 | 9 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | throughput | samples/s | 3 | 1553.2445724294441 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | validation_batch_accuracy | fraction | 3 | 0.40625 |
| pytorch / resnet18 / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | worker_rss_peak | bytes | 3 | 1892356096 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | bitdefender_cpu_time | s | 0 | None |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | cpu_utilization_mean | % | 3 | 13.025 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 156.646375641295 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_per_work | J/work unit | 3 | 156.646375641295 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_sampled | J | 3 | 156.646375641295 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_power_mean | W | 3 | 21.68125 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | load_time | s | 3 | 0.034035459999358864 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | save_time | s | 3 | 0.104215083998497 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_count | operations | 3 | 0 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_time | ms | 3 | 0 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_bytes | bytes | 3 | 335872 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_count | operations | 3 | 24 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_time | ms | 3 | 15 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | worker_rss_peak | bytes | 3 | 1709379584 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | cpu_utilization_mean | % | 3 | 12.925 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | elapsed | s | 3 | 0.898796499999662 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 213.769668395 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_per_work | J/samples | 3 | 0.03340151068671875 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_board_energy_sampled | J | 3 | 213.769668395 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_power_mean | W | 3 | 28.17875 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | gpu_utilization_mean | % | 3 | 0.125 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_bytes | bytes | 3 | 532480 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_count | operations | 3 | 25 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | system_disk_write_time | ms | 3 | 9 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | throughput | samples/s | 3 | 7120.632979770623 |
| tensorflow / transformer / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / generated | worker_rss_peak | bytes | 3 | 1750986752 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 12.16 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.22753011900022102 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.8887947469993378 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.7543930180017924 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 81.39254197338501 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_board_energy_per_work | J/work unit | 3 | 2.5435169366682815 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_board_energy_sampled | J | 3 | 81.39254197338501 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_memory_peak | MiB | 3 | 229.0 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_power_mean | W | 3 | 19.16 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | gpu_utilization_mean | % | 3 | 0.2 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | process_wall_time | s | 3 | 4.692640690000189 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 0 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 0 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 131072 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 6 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 2 |
| pytorch / startup / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 976498688 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | bitdefender_cpu_time | s | 0 | None |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | cpu_utilization_mean | % | 3 | 13.15 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 166.35573307090002 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_per_work | J/work unit | 3 | 166.35573307090002 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_board_energy_sampled | J | 3 | 166.35573307090002 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_memory_peak | MiB | 3 | 10353.0 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_power_mean | W | 3 | 22.572499999999998 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | load_time | s | 3 | 0.03227115700065042 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | save_time | s | 3 | 0.1507604229991557 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_count | operations | 3 | 0 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_read_time | ms | 3 | 0 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_bytes | bytes | 3 | 307200 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_count | operations | 3 | 14 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | system_disk_write_time | ms | 3 | 5 |
| tensorflow / model_checkpoint / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / unknown | worker_rss_peak | bytes | 3 | 1722699776 |
| sklearn / logistic / cpu / generated | accuracy | fraction | 3 | 0.8285 |
| sklearn / logistic / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| sklearn / logistic / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| sklearn / logistic / cpu / generated | cpu_utilization_mean | % | 3 | 13.700000000000001 |
| sklearn / logistic / cpu / generated | elapsed | s | 3 | 0.41087970700027654 |
| sklearn / logistic / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / logistic / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / logistic / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / logistic / cpu / generated | prediction_time | s | 3 | 0.0019419469990680227 |
| sklearn / logistic / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| sklearn / logistic / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| sklearn / logistic / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| sklearn / logistic / cpu / generated | system_disk_write_bytes | bytes | 3 | 282624 |
| sklearn / logistic / cpu / generated | system_disk_write_count | operations | 3 | 4 |
| sklearn / logistic / cpu / generated | system_disk_write_time | ms | 3 | 5 |
| sklearn / logistic / cpu / generated | worker_rss_peak | bytes | 3 | 150847488 |
| tensorflow / cnn / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 13.466666666666667 |
| tensorflow / cnn / cpu / generated | elapsed | s | 3 | 1.6382488039998861 |
| tensorflow / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / cnn / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / cnn / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 139264 |
| tensorflow / cnn / cpu / generated | system_disk_write_count | operations | 3 | 8 |
| tensorflow / cnn / cpu / generated | system_disk_write_time | ms | 3 | 4 |
| tensorflow / cnn / cpu / generated | throughput | samples/s | 3 | 3906.6105126242137 |
| tensorflow / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 727134208 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12723443 |
| pytorch / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 12.82857142857143 |
| pytorch / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.01219626599959156 |
| pytorch / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.018304830000488437 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 180224 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 9 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 2 |
| pytorch / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 901402624 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | cpu_utilization_mean | % | 3 | 13.11111111111111 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | dataset_load_time | s | 3 | 1.786294891999205 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | elapsed | s | 3 | 0.835476362000918 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 275.093629655495 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.0429833796336711 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_board_energy_sampled | J | 3 | 275.093629655495 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_memory_peak | MiB | 3 | 10361.0 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_power_mean | W | 3 | 29.955 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | gpu_utilization_mean | % | 3 | 1.7777777777777777 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_read_count | operations | 3 | 0 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_read_time | ms | 3 | 0 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_write_bytes | bytes | 3 | 376832 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_write_count | operations | 3 | 17 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | system_disk_write_time | ms | 3 | 12 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | throughput | samples/s | 3 | 7660.300507691644 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | validation_batch_accuracy | fraction | 3 | 0.40625 |
| tensorflow / cnn / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / cifar10 | worker_rss_peak | bytes | 3 | 3680628736 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | cpu_utilization_mean | % | 3 | 12.5 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | elapsed | s | 3 | 2.4072335199998633 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_board_energy_GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 | J | 3 | 227.503951127795 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_board_energy_per_work | J/tokens | 3 | 0.0022217182727323733 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_board_energy_sampled | J | 3 | 227.503951127795 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_memory_peak | MiB | 3 | 571.0 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_power_mean | W | 3 | 34.27571428571429 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | gpu_utilization_mean | % | 3 | 6.285714285714286 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_read_count | operations | 3 | 0 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_read_time | ms | 3 | 0 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_write_bytes | bytes | 3 | 593920 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_write_count | operations | 3 | 32 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | system_disk_write_time | ms | 3 | 10 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | throughput | tokens/s | 3 | 42538.45717469314 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | training_loss | nats/token | 3 | 6.845623970031738 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | validation_batch_loss | nats/token | 3 | 7.004837989807129 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | validation_batch_perplexity | ratio | 3 | 1101.9515131706003 |
| pytorch / transformer_lm / GPU-d406f6c3-49fb-e1f6-965f-71566cd879c6 / wikitext2 | worker_rss_peak | bytes | 3 | 1654267904 |
| tensorflow / matmul / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / matmul / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 13.866666666666667 |
| tensorflow / matmul / cpu / generated | elapsed | s | 3 | 1.8449717180010339 |
| tensorflow / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / matmul / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| tensorflow / matmul / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| tensorflow / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 118784 |
| tensorflow / matmul / cpu / generated | system_disk_write_count | operations | 3 | 7 |
| tensorflow / matmul / cpu / generated | system_disk_write_time | ms | 3 | 2 |
| tensorflow / matmul / cpu / generated | throughput | GFLOP/s | 3 | 232.79312382378717 |
| tensorflow / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 699375616 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 12.475 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.5032004950007831 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 2.792227017998812 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 0.08133044100031839 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 3.8619611079993774 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 0 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 0 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 126976 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 6 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 2 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 679501824 |
| filesystem / scalar_logs / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / scalar_logs / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / scalar_logs / cpu / unknown | cpu_utilization_mean | % | 3 | 11.966666666666667 |
| filesystem / scalar_logs / cpu / unknown | elapsed | s | 3 | 0.04794203399978869 |
| filesystem / scalar_logs / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / scalar_logs / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / scalar_logs / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_bytes | bytes | 3 | 8192 |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_count | operations | 3 | 2 |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_time | ms | 3 | 0 |
| filesystem / scalar_logs / cpu / unknown | throughput | operations/s | 3 | 208585.2260678818 |
| filesystem / scalar_logs / cpu / unknown | worker_rss_peak | bytes | 3 | 15650816 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 12.85 |
| tensorflow / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.023948164000103134 |
| tensorflow / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.0738565669998934 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 0 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 106496 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 7 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 3 |
| tensorflow / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 692682752 |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 11.92 |
| pytorch / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.03647148500022013 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 2.016936471000008 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.861904739000238 |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 4.542854530000113 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 0 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 0 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 9519104 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 36 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 117 |
| pytorch / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 903221248 |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 17.74516129032258 |
| pytorch / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 28.254581555000186 |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 0 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 0 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 1474560 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 111 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 32 |
| pytorch / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 3624.190993615277 |
| pytorch / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 6.857757091522217 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 6.994003772735596 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1090.0771720202843 |
| pytorch / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 1222258688 |
