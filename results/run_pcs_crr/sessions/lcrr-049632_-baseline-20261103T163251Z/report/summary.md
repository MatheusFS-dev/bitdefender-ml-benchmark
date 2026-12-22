# Benchmark session report

A single session cannot establish Bitdefender overhead. Protection evidence may be incomplete. 

Manifest: 23747197b5b976beb6a6cc1376a2754f8a9a171a968fab54e854fc9db54279b8
Protection state: unknown
Trials recorded: 168
Planned trials: 141. Unfinished trials: 0.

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
    "captured_utc": "2026-11-03T16:33:00.448135+00:00",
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
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | cpu_utilization_mean | % | 3 | 5.125 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | elapsed | s | 3 | 0.3522624500001257 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 78.43203659011499 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/samples | 3 | 0.012255005717205468 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_sampled | J | 3 | 78.43203659011499 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_memory_peak | MiB | 3 | 1108.0 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_power_mean | W | 3 | 23.982499999999998 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_utilization_mean | % | 3 | 2.6 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | peak_allocated_memory | bytes | 3 | 33156608 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | peak_reserved_memory | bytes | 3 | 46137344 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_bytes | bytes | 3 | 12288 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_count | operations | 3 | 3 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_time | ms | 3 | 18 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_bytes | bytes | 3 | 7282688 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_count | operations | 3 | 152 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_time | ms | 3 | 169 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | throughput | samples/s | 3 | 18168.271980160578 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | worker_rss_peak | bytes | 3 | 1402286080 |
| tensorflow / mlp / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / mlp / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 6.325 |
| tensorflow / mlp / cpu / generated | elapsed | s | 3 | 0.5420473230005882 |
| tensorflow / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| tensorflow / mlp / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| tensorflow / mlp / cpu / generated | system_disk_read_time | ms | 3 | 9 |
| tensorflow / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 1126400 |
| tensorflow / mlp / cpu / generated | system_disk_write_count | operations | 3 | 51 |
| tensorflow / mlp / cpu / generated | system_disk_write_time | ms | 3 | 122 |
| tensorflow / mlp / cpu / generated | throughput | samples/s | 3 | 11807.08718303744 |
| tensorflow / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 618676224 |
| pytorch / transformer / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 26.88 |
| pytorch / transformer / cpu / generated | elapsed | s | 3 | 2.6992667939994135 |
| pytorch / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| pytorch / transformer / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| pytorch / transformer / cpu / generated | system_disk_read_time | ms | 3 | 17 |
| pytorch / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 958464 |
| pytorch / transformer / cpu / generated | system_disk_write_count | operations | 3 | 26 |
| pytorch / transformer / cpu / generated | system_disk_write_time | ms | 3 | 139 |
| pytorch / transformer / cpu / generated | throughput | samples/s | 3 | 2371.0142377283623 |
| pytorch / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 729714688 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | cpu_utilization_mean | % | 3 | 7.3 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | elapsed | s | 3 | 0.47748974400019506 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 145.38316286702002 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/samples | 3 | 0.02271611919797188 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_sampled | J | 3 | 145.38316286702002 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_memory_peak | MiB | 3 | 10348.0 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_power_mean | W | 3 | 25.446666666666665 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_utilization_mean | % | 3 | 10.166666666666666 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_bytes | bytes | 3 | 16384 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_count | operations | 3 | 4 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_time | ms | 3 | 18 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_bytes | bytes | 3 | 1220608 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_count | operations | 3 | 49 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_time | ms | 3 | 121 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | throughput | samples/s | 3 | 13403.429247262295 |
| tensorflow / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | worker_rss_peak | bytes | 3 | 1474338816 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 7.55 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.18713467799898353 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.56775412999923 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.4516367690011975 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 67.44097491327 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_board_energy_per_work | J/work unit | 3 | 2.1075304660396874 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_board_energy_sampled | J | 3 | 67.44097491327 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_memory_peak | MiB | 3 | 1063.0 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_power_mean | W | 3 | 19.9625 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_utilization_mean | % | 3 | 4.25 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | process_wall_time | s | 3 | 3.8719186450034613 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 442368 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 10 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 27 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 2072576 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 52 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 85 |
| pytorch / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 1167712256 |
| pytorch / cnn / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 16.55 |
| pytorch / cnn / cpu / generated | elapsed | s | 3 | 0.96664258200326 |
| pytorch / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| pytorch / cnn / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| pytorch / cnn / cpu / generated | system_disk_read_time | ms | 3 | 8 |
| pytorch / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 507904 |
| pytorch / cnn / cpu / generated | system_disk_write_count | operations | 3 | 10 |
| pytorch / cnn / cpu / generated | system_disk_write_time | ms | 3 | 66 |
| pytorch / cnn / cpu / generated | throughput | samples/s | 3 | 6620.854614884342 |
| pytorch / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 775012352 |
| pytorch / mlp / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / mlp / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / mlp / cpu / generated | cpu_utilization_mean | % | 3 | 7.5 |
| pytorch / mlp / cpu / generated | elapsed | s | 3 | 0.1633464759979688 |
| pytorch / mlp / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / mlp / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / mlp / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / mlp / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / mlp / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| pytorch / mlp / cpu / generated | system_disk_read_time | ms | 3 | 9 |
| pytorch / mlp / cpu / generated | system_disk_write_bytes | bytes | 3 | 4096 |
| pytorch / mlp / cpu / generated | system_disk_write_count | operations | 3 | 1 |
| pytorch / mlp / cpu / generated | system_disk_write_time | ms | 3 | 8 |
| pytorch / mlp / cpu / generated | throughput | samples/s | 3 | 39180.52079727501 |
| pytorch / mlp / cpu / generated | worker_rss_peak | bytes | 3 | 709107712 |
| filesystem / scalar_logs / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / scalar_logs / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / scalar_logs / cpu / unknown | cpu_utilization_mean | % | 3 | 0.8 |
| filesystem / scalar_logs / cpu / unknown | elapsed | s | 3 | 0.03431907400226919 |
| filesystem / scalar_logs / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / scalar_logs / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / scalar_logs / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_bytes | bytes | 0 | None |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_count | operations | 0 | None |
| filesystem / scalar_logs / cpu / unknown | system_disk_read_time | ms | 0 | None |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_bytes | bytes | 0 | None |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_count | operations | 0 | None |
| filesystem / scalar_logs / cpu / unknown | system_disk_write_time | ms | 0 | None |
| filesystem / scalar_logs / cpu / unknown | throughput | operations/s | 3 | 291383.1532674453 |
| filesystem / scalar_logs / cpu / unknown | worker_rss_peak | bytes | 3 | 15151104 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | cpu_utilization_mean | % | 3 | 7.675 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | elapsed | s | 3 | 0.022557465999852866 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 72.65881019951 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/FLOP | 3 | 1.6917197545876262e-10 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_sampled | J | 3 | 72.65881019951 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_memory_peak | MiB | 3 | 10350.0 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_power_mean | W | 3 | 22.47 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_utilization_mean | % | 3 | 9.0 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_count | operations | 3 | 2 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_time | ms | 3 | 9 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_bytes | bytes | 3 | 155648 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_count | operations | 3 | 16 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_time | ms | 3 | 34 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | throughput | GFLOP/s | 3 | 19040.114239906266 |
| tensorflow / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | worker_rss_peak | bytes | 3 | 840753152 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12723443 |
| pytorch / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 5.25 |
| pytorch / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.008451646001049085 |
| pytorch / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.02023636200101464 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 53248 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 13 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 18 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 618496 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 18 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 74 |
| pytorch / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 761810944 |
| sklearn / forest / cpu / generated | accuracy | fraction | 3 | 0.9315 |
| sklearn / forest / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| sklearn / forest / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| sklearn / forest / cpu / generated | cpu_utilization_mean | % | 3 | 6.66 |
| sklearn / forest / cpu / generated | elapsed | s | 3 | 4.030713157000719 |
| sklearn / forest / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / forest / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / forest / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / forest / cpu / generated | prediction_time | s | 3 | 0.025443244998314185 |
| sklearn / forest / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| sklearn / forest / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| sklearn / forest / cpu / generated | system_disk_read_time | ms | 3 | 17 |
| sklearn / forest / cpu / generated | system_disk_write_bytes | bytes | 3 | 434176 |
| sklearn / forest / cpu / generated | system_disk_write_count | operations | 3 | 66 |
| sklearn / forest / cpu / generated | system_disk_write_time | ms | 3 | 131 |
| sklearn / forest / cpu / generated | worker_rss_peak | bytes | 3 | 159170560 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | cpu_utilization_mean | % | 3 | 7.257142857142857 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | elapsed | s | 3 | 0.8552031500003068 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 188.29181762875 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/samples | 3 | 0.029420596504492188 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_sampled | J | 3 | 188.29181762875 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_memory_peak | MiB | 3 | 10350.0 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_power_mean | W | 3 | 27.3 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_utilization_mean | % | 3 | 9.857142857142858 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_bytes | bytes | 3 | 20480 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_count | operations | 3 | 5 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_time | ms | 3 | 35 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_bytes | bytes | 3 | 1318912 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_count | operations | 3 | 38 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_time | ms | 3 | 185 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | throughput | samples/s | 3 | 7483.601995616719 |
| tensorflow / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | worker_rss_peak | bytes | 3 | 1502269440 |
| filesystem / metadata_remove / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / metadata_remove / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / metadata_remove / cpu / unknown | cpu_utilization_mean | % | 3 | 0.3 |
| filesystem / metadata_remove / cpu / unknown | elapsed | s | 3 | 0.01841950900052325 |
| filesystem / metadata_remove / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / metadata_remove / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / metadata_remove / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_bytes | bytes | 1 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_count | operations | 1 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_read_time | ms | 1 | 0 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_bytes | bytes | 1 | 638976 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_count | operations | 1 | 6 |
| filesystem / metadata_remove / cpu / unknown | system_disk_write_time | ms | 1 | 51 |
| filesystem / metadata_remove / cpu / unknown | throughput | operations/s | 3 | 111186.4599616538 |
| filesystem / metadata_remove / cpu / unknown | worker_rss_peak | bytes | 3 | 14962688 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | bitdefender_cpu_time | s | 0 | None |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | cpu_utilization_mean | % | 3 | 6.914285714285714 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 163.81379747225498 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_per_work | J/work unit | 3 | 163.81379747225498 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_sampled | J | 3 | 163.81379747225498 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_memory_peak | MiB | 3 | 10350.0 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_power_mean | W | 3 | 23.997142857142855 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_utilization_mean | % | 3 | 10.142857142857142 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | load_time | s | 3 | 0.03258306999850902 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | save_time | s | 3 | 0.13990846099841292 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_bytes | bytes | 3 | 32768 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_count | operations | 3 | 8 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_time | ms | 3 | 43 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_bytes | bytes | 3 | 765952 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_count | operations | 3 | 42 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_time | ms | 3 | 194 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | worker_rss_peak | bytes | 3 | 1466343424 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | cpu_utilization_mean | % | 3 | 4.9399999999999995 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | elapsed | s | 3 | 1.5802455689990893 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 154.39212374634 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_board_energy_per_work | J/tokens | 3 | 0.0015077355834603515 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_board_energy_sampled | J | 3 | 154.39212374634 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_memory_peak | MiB | 3 | 1464.0 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_power_mean | W | 3 | 35.114 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_utilization_mean | % | 3 | 12.2 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_read_bytes | bytes | 3 | 16384 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_read_count | operations | 3 | 4 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_read_time | ms | 3 | 26 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_write_bytes | bytes | 3 | 2416640 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_write_count | operations | 3 | 27 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_write_time | ms | 3 | 151 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | throughput | tokens/s | 3 | 64800.05513627801 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | training_loss | nats/token | 3 | 6.845623970031738 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | validation_batch_loss | nats/token | 3 | 7.004837989807129 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | validation_batch_perplexity | ratio | 3 | 1101.9515131706003 |
| pytorch / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | worker_rss_peak | bytes | 3 | 1403023360 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 5.375 |
| tensorflow / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.022038514998712344 |
| tensorflow / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.0878490770010103 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 8192 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 2 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 9 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 1110016 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 36 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 67 |
| tensorflow / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 630870016 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | cpu_utilization_mean | % | 3 | 6.566666666666666 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | elapsed | s | 3 | 0.21799234300124226 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 76.84265385384 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/samples | 3 | 0.0120066646646625 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_sampled | J | 3 | 76.84265385384 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_memory_peak | MiB | 3 | 1079.0 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_power_mean | W | 3 | 23.137500000000003 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_utilization_mean | % | 3 | 3.0 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | peak_allocated_memory | bytes | 3 | 19809792 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | peak_reserved_memory | bytes | 3 | 25165824 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_bytes | bytes | 3 | 12288 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_count | operations | 3 | 3 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_time | ms | 3 | 17 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_bytes | bytes | 3 | 1437696 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_count | operations | 3 | 41 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_time | ms | 3 | 90 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | throughput | samples/s | 3 | 29358.82936018321 |
| pytorch / mlp / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | worker_rss_peak | bytes | 3 | 1114689536 |
| filesystem / small_files / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / small_files / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / small_files / cpu / unknown | cpu_utilization_mean | % | 3 | 1.8 |
| filesystem / small_files / cpu / unknown | elapsed | s | 3 | 0.04066508300093119 |
| filesystem / small_files / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / small_files / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / small_files / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / small_files / cpu / unknown | system_disk_read_bytes | bytes | 2 | 4096.0 |
| filesystem / small_files / cpu / unknown | system_disk_read_count | operations | 2 | 1.0 |
| filesystem / small_files / cpu / unknown | system_disk_read_time | ms | 2 | 0.0 |
| filesystem / small_files / cpu / unknown | system_disk_write_bytes | bytes | 2 | 110592.0 |
| filesystem / small_files / cpu / unknown | system_disk_write_count | operations | 2 | 3.0 |
| filesystem / small_files / cpu / unknown | system_disk_write_time | ms | 2 | 8.0 |
| filesystem / small_files / cpu / unknown | throughput | operations/s | 3 | 50362.616988955924 |
| filesystem / small_files / cpu / unknown | worker_rss_peak | bytes | 3 | 12750848 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | bitdefender_cpu_time | s | 0 | None |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | checkpoint_size | bytes | 3 | 12723571 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | cpu_utilization_mean | % | 3 | 6.025 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 75.65061998353 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_per_work | J/work unit | 3 | 75.65061998353 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_sampled | J | 3 | 75.65061998353 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_memory_peak | MiB | 3 | 1176.0 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_power_mean | W | 3 | 19.0925 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_utilization_mean | % | 3 | 2.5 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | load_time | s | 3 | 0.007912493001640541 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | save_time | s | 3 | 0.02158125200003269 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_bytes | bytes | 3 | 53248 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_count | operations | 3 | 13 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_time | ms | 3 | 18 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_bytes | bytes | 3 | 1294336 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_count | operations | 3 | 22 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_time | ms | 3 | 143 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | worker_rss_peak | bytes | 3 | 1158074368 |
| tensorflow / transformer / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer / cpu / generated | cpu_utilization_mean | % | 3 | 6.75 |
| tensorflow / transformer / cpu / generated | elapsed | s | 3 | 0.7624267450009938 |
| tensorflow / transformer / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / transformer / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer / cpu / generated | system_disk_read_bytes | bytes | 3 | 8192 |
| tensorflow / transformer / cpu / generated | system_disk_read_count | operations | 3 | 2 |
| tensorflow / transformer / cpu / generated | system_disk_read_time | ms | 3 | 9 |
| tensorflow / transformer / cpu / generated | system_disk_write_bytes | bytes | 3 | 270336 |
| tensorflow / transformer / cpu / generated | system_disk_write_count | operations | 3 | 23 |
| tensorflow / transformer / cpu / generated | system_disk_write_time | ms | 3 | 71 |
| tensorflow / transformer / cpu / generated | throughput | samples/s | 3 | 8394.249076338026 |
| tensorflow / transformer / cpu / generated | worker_rss_peak | bytes | 3 | 641597440 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | cpu_utilization_mean | % | 3 | 4.085714285714285 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | dataset_load_time | s | 3 | 0.4686933540033351 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | elapsed | s | 3 | 2.813927616000001 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 352.96684218188994 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.0551510690909203 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_board_energy_sampled | J | 3 | 352.96684218188994 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_memory_peak | MiB | 3 | 1452.0 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_power_mean | W | 3 | 48.56428571428572 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_utilization_mean | % | 3 | 13.142857142857142 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | peak_allocated_memory | bytes | 3 | 245591040 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | peak_reserved_memory | bytes | 3 | 276824064 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_read_bytes | bytes | 3 | 20480 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_read_count | operations | 3 | 5 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_read_time | ms | 3 | 43 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_write_bytes | bytes | 3 | 1155072 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_write_count | operations | 3 | 51 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_write_time | ms | 3 | 282 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | throughput | samples/s | 3 | 2274.4010768470307 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | validation_batch_accuracy | fraction | 3 | 0.34375 |
| pytorch / resnet18 / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | worker_rss_peak | bytes | 3 | 1630556160 |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 41.846666666666664 |
| pytorch / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 13.818968689996836 |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 69632 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 16 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 51 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 5214208 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 321 |
| pytorch / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 1296 |
| pytorch / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 7410.104349836503 |
| pytorch / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 6.857665538787842 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 6.9939680099487305 |
| pytorch / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1090.038188519798 |
| pytorch / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 1073283072 |
| filesystem / checkpoint / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 0.8 |
| filesystem / checkpoint / cpu / unknown | elapsed | s | 3 | 0.05363704999763286 |
| filesystem / checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 1 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_read_count | operations | 1 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_read_time | ms | 1 | 0 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 1 | 2166784 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_count | operations | 1 | 33 |
| filesystem / checkpoint / cpu / unknown | system_disk_write_time | ms | 1 | 190 |
| filesystem / checkpoint / cpu / unknown | throughput | bytes/s | 3 | 2502332399.0771933 |
| filesystem / checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 13721600 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | cpu_utilization_mean | % | 3 | 6.62 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | elapsed | s | 3 | 1.5087244320020545 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 116.08190313259 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/samples | 3 | 0.018137797364467186 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_sampled | J | 3 | 116.08190313259 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_memory_peak | MiB | 3 | 1090.0 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_power_mean | W | 3 | 25.498 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_utilization_mean | % | 3 | 4.0 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | peak_allocated_memory | bytes | 3 | 27250688 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | peak_reserved_memory | bytes | 3 | 33554432 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_bytes | bytes | 3 | 12288 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_count | operations | 3 | 3 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_time | ms | 3 | 17 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_bytes | bytes | 3 | 4509696 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_count | operations | 3 | 89 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_time | ms | 3 | 280 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | throughput | samples/s | 3 | 4241.994007817118 |
| pytorch / transformer / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | worker_rss_peak | bytes | 3 | 1243684864 |
| pytorch / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 16.42 |
| pytorch / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 0.44261087400082033 |
| pytorch / cnn / cpu / cifar10 | elapsed | s | 3 | 1.2427895340006216 |
| pytorch / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 8192 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 2 |
| pytorch / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 17 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 417792 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 41 |
| pytorch / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 73 |
| pytorch / cnn / cpu / cifar10 | throughput | samples/s | 3 | 5149.705420674068 |
| pytorch / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.375 |
| pytorch / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1070874624 |
| tensorflow / cnn / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / cpu / cifar10 | cpu_utilization_mean | % | 3 | 9.0 |
| tensorflow / cnn / cpu / cifar10 | dataset_load_time | s | 3 | 1.5214232030011772 |
| tensorflow / cnn / cpu / cifar10 | elapsed | s | 3 | 0.7009788139985176 |
| tensorflow / cnn / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 8192 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_count | operations | 3 | 2 |
| tensorflow / cnn / cpu / cifar10 | system_disk_read_time | ms | 3 | 17 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 208896 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_count | operations | 3 | 11 |
| tensorflow / cnn / cpu / cifar10 | system_disk_write_time | ms | 3 | 54 |
| tensorflow / cnn / cpu / cifar10 | throughput | samples/s | 3 | 9130.090485179106 |
| tensorflow / cnn / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.4375 |
| tensorflow / cnn / cpu / cifar10 | worker_rss_peak | bytes | 3 | 2129428480 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | cpu_utilization_mean | % | 3 | 6.89 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | elapsed | s | 3 | 1.0821112260018708 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 384.09714024097 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_board_energy_per_work | J/tokens | 3 | 0.003750948635165723 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_board_energy_sampled | J | 3 | 384.09714024097 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_memory_peak | MiB | 3 | 10349.0 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_power_mean | W | 3 | 37.081 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | gpu_utilization_mean | % | 3 | 12.0 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_read_bytes | bytes | 3 | 28672 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_read_count | operations | 3 | 7 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_read_time | ms | 3 | 52 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_write_bytes | bytes | 3 | 503808 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_write_count | operations | 3 | 40 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | system_disk_write_time | ms | 3 | 101 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | throughput | tokens/s | 3 | 94629.82874537054 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | training_loss | nats/token | 3 | 7.140887260437012 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | validation_batch_loss | nats/token | 3 | 7.24802827835083 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | validation_batch_perplexity | ratio | 3 | 1405.3311927280563 |
| tensorflow / transformer_lm / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / wikitext2 | worker_rss_peak | bytes | 3 | 1655595008 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | cpu_utilization_mean | % | 3 | 6.977777777777778 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | dataset_load_time | s | 3 | 2.0977671170003305 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | elapsed | s | 3 | 0.8263938460004283 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 278.67505845904003 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.043542977884225 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_board_energy_sampled | J | 3 | 278.67505845904003 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_memory_peak | MiB | 3 | 10359.0 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_power_mean | W | 3 | 29.726666666666667 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_utilization_mean | % | 3 | 9.777777777777779 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_read_bytes | bytes | 3 | 24576 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_read_count | operations | 3 | 6 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_read_time | ms | 3 | 51 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_write_bytes | bytes | 3 | 1290240 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_write_count | operations | 3 | 24 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_write_time | ms | 3 | 146 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | throughput | samples/s | 3 | 7744.491359627917 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | validation_batch_accuracy | fraction | 3 | 0.3125 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | worker_rss_peak | bytes | 3 | 3298873344 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | cpu_utilization_mean | % | 3 | 4.48 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | dataset_load_time | s | 3 | 0.4432200119990739 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | elapsed | s | 3 | 1.143287718998181 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 117.92812171611001 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_board_energy_per_work | J/samples | 3 | 0.01842626901814219 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_board_energy_sampled | J | 3 | 117.92812171611001 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_memory_peak | MiB | 3 | 1124.0 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_power_mean | W | 3 | 25.683333333333334 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | gpu_utilization_mean | % | 3 | 1.8 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | peak_allocated_memory | bytes | 3 | 33550336 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | peak_reserved_memory | bytes | 3 | 46137344 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_read_bytes | bytes | 3 | 16384 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_read_count | operations | 3 | 4 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_read_time | ms | 3 | 26 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_write_bytes | bytes | 3 | 1110016 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_write_count | operations | 3 | 31 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | system_disk_write_time | ms | 3 | 31 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | throughput | samples/s | 3 | 5597.890971494099 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | validation_batch_accuracy | fraction | 3 | 0.46875 |
| pytorch / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / cifar10 | worker_rss_peak | bytes | 3 | 1608245248 |
| sklearn / hist_gradient / cpu / generated | accuracy | fraction | 3 | 0.9535 |
| sklearn / hist_gradient / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| sklearn / hist_gradient / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| sklearn / hist_gradient / cpu / generated | cpu_utilization_mean | % | 3 | 15.6 |
| sklearn / hist_gradient / cpu / generated | elapsed | s | 3 | 0.45013263000146253 |
| sklearn / hist_gradient / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / hist_gradient / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / hist_gradient / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / hist_gradient / cpu / generated | prediction_time | s | 3 | 0.0031092549979803152 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| sklearn / hist_gradient / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_bytes | bytes | 3 | 57344 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_count | operations | 3 | 5 |
| sklearn / hist_gradient / cpu / generated | system_disk_write_time | ms | 3 | 16 |
| sklearn / hist_gradient / cpu / generated | worker_rss_peak | bytes | 3 | 165285888 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | cpu_utilization_mean | % | 3 | 6.9 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | elapsed | s | 3 | 0.025898530999256764 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 16.6486797121 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/FLOP | 3 | 3.876322813355364e-11 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_sampled | J | 3 | 16.6486797121 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_memory_peak | MiB | 3 | 872.0 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_power_mean | W | 3 | 14.540000000000001 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_count | operations | 3 | 1 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_bytes | bytes | 3 | 2125824 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_count | operations | 3 | 35 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_time | ms | 3 | 75 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | throughput | GFLOP/s | 3 | 16583.82591708872 |
| pytorch / matmul / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | worker_rss_peak | bytes | 3 | 535060480 |
| filesystem / sequential / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / sequential / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / sequential / cpu / unknown | cpu_utilization_mean | % | 3 | 0.9 |
| filesystem / sequential / cpu / unknown | elapsed | s | 3 | 0.03185623100216617 |
| filesystem / sequential / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / sequential / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / sequential / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / sequential / cpu / unknown | system_disk_read_bytes | bytes | 0 | None |
| filesystem / sequential / cpu / unknown | system_disk_read_count | operations | 0 | None |
| filesystem / sequential / cpu / unknown | system_disk_read_time | ms | 0 | None |
| filesystem / sequential / cpu / unknown | system_disk_write_bytes | bytes | 0 | None |
| filesystem / sequential / cpu / unknown | system_disk_write_count | operations | 0 | None |
| filesystem / sequential / cpu / unknown | system_disk_write_time | ms | 0 | None |
| filesystem / sequential / cpu / unknown | throughput | bytes/s | 3 | 4213233134.5435505 |
| filesystem / sequential / cpu / unknown | worker_rss_peak | bytes | 3 | 12070912 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | bitdefender_cpu_time | s | 0 | None |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | checkpoint_size | bytes | 3 | 12723571 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | cpu_utilization_mean | % | 3 | 4.9 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 56.97904496094 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_per_work | J/work unit | 3 | 56.97904496094 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_sampled | J | 3 | 56.97904496094 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_memory_peak | MiB | 3 | 1240.0 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_power_mean | W | 3 | 18.8525 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_utilization_mean | % | 3 | 0.0 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | load_time | s | 3 | 0.007366690999333514 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | save_time | s | 3 | 0.026602228001138428 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_bytes | bytes | 3 | 53248 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_count | operations | 3 | 13 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_time | ms | 3 | 18 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_bytes | bytes | 3 | 12849152 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_count | operations | 3 | 114 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_time | ms | 3 | 124 |
| pytorch / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | worker_rss_peak | bytes | 3 | 1157984256 |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_cpu_time | s | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | cpu_utilization_mean | % | 3 | 37.1 |
| pytorch / resnet18 / cpu / cifar10 | dataset_load_time | s | 3 | 0.44444506100262515 |
| pytorch / resnet18 / cpu / cifar10 | elapsed | s | 3 | 9.481216727999708 |
| pytorch / resnet18 / cpu / cifar10 | gpu_memory_peak | MiB | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_power_mean | W | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | gpu_utilization_mean | % | 0 | None |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_bytes | bytes | 3 | 69632 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_count | operations | 3 | 17 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_read_time | ms | 3 | 44 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_bytes | bytes | 3 | 33730560 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_count | operations | 3 | 564 |
| pytorch / resnet18 / cpu / cifar10 | system_disk_write_time | ms | 3 | 409 |
| pytorch / resnet18 / cpu / cifar10 | throughput | samples/s | 3 | 675.0188486989933 |
| pytorch / resnet18 / cpu / cifar10 | validation_batch_accuracy | fraction | 3 | 0.40625 |
| pytorch / resnet18 / cpu / cifar10 | worker_rss_peak | bytes | 3 | 1118253056 |
| filesystem / random_read / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| filesystem / random_read / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| filesystem / random_read / cpu / unknown | cpu_utilization_mean | % | 3 | 1.5 |
| filesystem / random_read / cpu / unknown | elapsed | s | 3 | 0.01909995800087927 |
| filesystem / random_read / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| filesystem / random_read / cpu / unknown | gpu_power_mean | W | 0 | None |
| filesystem / random_read / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| filesystem / random_read / cpu / unknown | system_disk_read_bytes | bytes | 2 | 2048.0 |
| filesystem / random_read / cpu / unknown | system_disk_read_count | operations | 2 | 0.5 |
| filesystem / random_read / cpu / unknown | system_disk_read_time | ms | 2 | 0.0 |
| filesystem / random_read / cpu / unknown | system_disk_write_bytes | bytes | 2 | 59392.0 |
| filesystem / random_read / cpu / unknown | system_disk_write_count | operations | 2 | 8.0 |
| filesystem / random_read / cpu / unknown | system_disk_write_time | ms | 2 | 20.5 |
| filesystem / random_read / cpu / unknown | throughput | operations/s | 3 | 523561.36068674334 |
| filesystem / random_read / cpu / unknown | worker_rss_peak | bytes | 3 | 12279808 |
| pytorch / matmul / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| pytorch / matmul / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 9.55 |
| pytorch / matmul / cpu / generated | elapsed | s | 3 | 0.32490482499997597 |
| pytorch / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| pytorch / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| pytorch / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| pytorch / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_read_count | operations | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| pytorch / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 4096 |
| pytorch / matmul / cpu / generated | system_disk_write_count | operations | 3 | 1 |
| pytorch / matmul / cpu / generated | system_disk_write_time | ms | 3 | 8 |
| pytorch / matmul / cpu / generated | throughput | GFLOP/s | 3 | 1321.9155166440871 |
| pytorch / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 537501696 |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_cpu_time | s | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | cpu_utilization_mean | % | 3 | 55.1 |
| tensorflow / transformer_lm / cpu / wikitext2 | elapsed | s | 3 | 8.354637845997786 |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_memory_peak | MiB | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_power_mean | W | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | gpu_utilization_mean | % | 0 | None |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_bytes | bytes | 3 | 24576 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_count | operations | 3 | 6 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_read_time | ms | 3 | 42 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_bytes | bytes | 3 | 3084288 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_count | operations | 3 | 142 |
| tensorflow / transformer_lm / cpu / wikitext2 | system_disk_write_time | ms | 3 | 802 |
| tensorflow / transformer_lm / cpu / wikitext2 | throughput | tokens/s | 3 | 12256.665326200082 |
| tensorflow / transformer_lm / cpu / wikitext2 | training_loss | nats/token | 3 | 7.137006759643555 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_loss | nats/token | 3 | 7.2455034255981445 |
| tensorflow / transformer_lm / cpu / wikitext2 | validation_batch_perplexity | ratio | 3 | 1401.7874140399472 |
| tensorflow / transformer_lm / cpu / wikitext2 | worker_rss_peak | bytes | 3 | 950063104 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 4.74 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | first_training_step_time | s | 3 | 1.4342204259992286 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.7151771609969728 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 1.3861591109998699 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 112.54867287734 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_board_energy_per_work | J/work unit | 3 | 3.517146027416875 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_board_energy_sampled | J | 3 | 112.54867287734 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_memory_peak | MiB | 3 | 10350.0 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_power_mean | W | 3 | 23.205 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | gpu_utilization_mean | % | 3 | 0.2 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | process_wall_time | s | 3 | 5.15252031899945 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 16384 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 4 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 26 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 843776 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 18 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 122 |
| tensorflow / startup / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 1464340480 |
| sklearn / logistic / cpu / generated | accuracy | fraction | 3 | 0.8285 |
| sklearn / logistic / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| sklearn / logistic / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| sklearn / logistic / cpu / generated | cpu_utilization_mean | % | 3 | 13.05 |
| sklearn / logistic / cpu / generated | elapsed | s | 3 | 0.19494467500044266 |
| sklearn / logistic / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| sklearn / logistic / cpu / generated | gpu_power_mean | W | 0 | None |
| sklearn / logistic / cpu / generated | gpu_utilization_mean | % | 0 | None |
| sklearn / logistic / cpu / generated | prediction_time | s | 3 | 0.001491787003033096 |
| sklearn / logistic / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| sklearn / logistic / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| sklearn / logistic / cpu / generated | system_disk_read_time | ms | 3 | 0 |
| sklearn / logistic / cpu / generated | system_disk_write_bytes | bytes | 3 | 4096 |
| sklearn / logistic / cpu / generated | system_disk_write_count | operations | 3 | 1 |
| sklearn / logistic / cpu / generated | system_disk_write_time | ms | 3 | 9 |
| sklearn / logistic / cpu / generated | worker_rss_peak | bytes | 3 | 147992576 |
| tensorflow / cnn / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / cpu / generated | cpu_utilization_mean | % | 3 | 9.62 |
| tensorflow / cnn / cpu / generated | elapsed | s | 3 | 1.5161381180005264 |
| tensorflow / cnn / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / cnn / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / cnn / cpu / generated | system_disk_read_bytes | bytes | 3 | 16384 |
| tensorflow / cnn / cpu / generated | system_disk_read_count | operations | 3 | 4 |
| tensorflow / cnn / cpu / generated | system_disk_read_time | ms | 3 | 33 |
| tensorflow / cnn / cpu / generated | system_disk_write_bytes | bytes | 3 | 868352 |
| tensorflow / cnn / cpu / generated | system_disk_write_count | operations | 3 | 19 |
| tensorflow / cnn / cpu / generated | system_disk_write_time | ms | 3 | 67 |
| tensorflow / cnn / cpu / generated | throughput | samples/s | 3 | 4221.251298951761 |
| tensorflow / cnn / cpu / generated | worker_rss_peak | bytes | 3 | 672133120 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | cpu_utilization_mean | % | 3 | 7.071428571428571 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | elapsed | s | 3 | 0.685680634000164 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 191.096261631445 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/samples | 3 | 0.02985879087991328 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_per_work | J/work unit | 0 | None |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_board_energy_sampled | J | 3 | 191.096261631445 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_memory_peak | MiB | 3 | 10358.0 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_power_mean | W | 3 | 27.717142857142857 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | gpu_utilization_mean | % | 3 | 10.0 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_bytes | bytes | 3 | 20480 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_count | operations | 3 | 5 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_read_time | ms | 3 | 34 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_bytes | bytes | 3 | 1462272 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_count | operations | 3 | 25 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | system_disk_write_time | ms | 3 | 161 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | throughput | samples/s | 3 | 9333.791393032794 |
| tensorflow / cnn / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / generated | worker_rss_peak | bytes | 3 | 1804599296 |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12723443 |
| pytorch / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 5.325 |
| pytorch / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| pytorch / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.008558015997550683 |
| pytorch / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.022391419999621576 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 53248 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 13 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 18 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 12767232 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 109 |
| pytorch / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 56 |
| pytorch / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 761438208 |
| tensorflow / matmul / cpu / generated | bitdefender_cpu_time | s | 0 | None |
| tensorflow / matmul / cpu / generated | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / matmul / cpu / generated | cpu_utilization_mean | % | 3 | 7.6000000000000005 |
| tensorflow / matmul / cpu / generated | elapsed | s | 3 | 0.5547673979999672 |
| tensorflow / matmul / cpu / generated | gpu_memory_peak | MiB | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_power_mean | W | 0 | None |
| tensorflow / matmul / cpu / generated | gpu_utilization_mean | % | 0 | None |
| tensorflow / matmul / cpu / generated | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / matmul / cpu / generated | system_disk_read_count | operations | 3 | 1 |
| tensorflow / matmul / cpu / generated | system_disk_read_time | ms | 3 | 9 |
| tensorflow / matmul / cpu / generated | system_disk_write_bytes | bytes | 3 | 233472 |
| tensorflow / matmul / cpu / generated | system_disk_write_count | operations | 3 | 7 |
| tensorflow / matmul / cpu / generated | system_disk_write_time | ms | 3 | 40 |
| tensorflow / matmul / cpu / generated | throughput | GFLOP/s | 3 | 774.1924474084278 |
| tensorflow / matmul / cpu / generated | worker_rss_peak | bytes | 3 | 597643264 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 7.566666666666667 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.46397763500135625 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.9261273899974185 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 0.0886505920025229 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| tensorflow / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 2.9509024129984027 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 1 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 0 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 1671168 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 28 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 135 |
| tensorflow / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 586809344 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | bitdefender_cpu_time | s | 0 | None |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | cpu_utilization_mean | % | 3 | 6.885714285714286 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_GPU-3779a262-b84b-c91d-88a4-8865b7aa244b | J | 3 | 156.04710131486002 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_per_work | J/work unit | 3 | 156.04710131486002 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_board_energy_sampled | J | 3 | 156.04710131486002 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_memory_peak | MiB | 3 | 10350.0 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_power_mean | W | 3 | 23.205714285714286 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | gpu_utilization_mean | % | 3 | 9.142857142857142 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | load_time | s | 3 | 0.03391157599980943 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | save_time | s | 3 | 0.14138517399987904 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_bytes | bytes | 3 | 32768 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_count | operations | 3 | 8 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_read_time | ms | 3 | 43 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_bytes | bytes | 3 | 13250560 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_count | operations | 3 | 125 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | system_disk_write_time | ms | 3 | 89 |
| tensorflow / model_checkpoint / GPU-3779a262-b84b-c91d-88a4-8865b7aa244b / unknown | worker_rss_peak | bytes | 3 | 1466462208 |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_cpu_time | s | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | bitdefender_rss_peak | bytes | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | checkpoint_size | bytes | 3 | 12721633 |
| tensorflow / model_checkpoint / cpu / unknown | cpu_utilization_mean | % | 3 | 6.625 |
| tensorflow / model_checkpoint / cpu / unknown | gpu_memory_peak | MiB | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_power_mean | W | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | gpu_utilization_mean | % | 0 | None |
| tensorflow / model_checkpoint / cpu / unknown | load_time | s | 3 | 0.01980915799867944 |
| tensorflow / model_checkpoint / cpu / unknown | save_time | s | 3 | 0.06704981200164184 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_bytes | bytes | 3 | 4096 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_count | operations | 3 | 1 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_read_time | ms | 3 | 8 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_bytes | bytes | 3 | 2732032 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_count | operations | 3 | 58 |
| tensorflow / model_checkpoint / cpu / unknown | system_disk_write_time | ms | 3 | 187 |
| tensorflow / model_checkpoint / cpu / unknown | worker_rss_peak | bytes | 3 | 603189248 |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_cpu_time | s | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | bitdefender_rss_peak | bytes | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | cpu_utilization_mean | % | 3 | 5.966666666666667 |
| pytorch / startup / cpu / unknown / diagnostic: startup | first_training_step_time | s | 3 | 0.02346181000029901 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_import_time | s | 3 | 1.3794123109983047 |
| pytorch / startup / cpu / unknown / diagnostic: startup | framework_initialization_time | s | 3 | 0.7450534609997703 |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_memory_peak | MiB | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_power_mean | W | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | gpu_utilization_mean | % | 0 | None |
| pytorch / startup / cpu / unknown / diagnostic: startup | process_wall_time | s | 3 | 2.624313791999157 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_bytes | bytes | 3 | 4096 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_count | operations | 3 | 1 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_read_time | ms | 3 | 8 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_bytes | bytes | 3 | 4096 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_count | operations | 3 | 1 |
| pytorch / startup / cpu / unknown / diagnostic: startup | system_disk_write_time | ms | 3 | 9 |
| pytorch / startup / cpu / unknown / diagnostic: startup | worker_rss_peak | bytes | 3 | 686637056 |

## Failures and contamination

- ce82a82140ced02e: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724171.047943  250481 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724171.113133  250481 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724172.227909  250481 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724172.507740  250481 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 78, in <module>
    print(json.dumps(measure(json.load(sys.stdin)),allow_nan=False))
                     ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 52, in measure
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- ce82a82140ced02e: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724176.329499  250537 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724176.394812  250537 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724177.492787  250537 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724177.778589  250537 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 78, in <module>
    print(json.dumps(measure(json.load(sys.stdin)),allow_nan=False))
                     ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 52, in measure
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- ce82a82140ced02e: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724181.615380  250595 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724181.682097  250595 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724182.867267  250595 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724183.159941  250595 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 78, in <module>
    print(json.dumps(measure(json.load(sys.stdin)),allow_nan=False))
                     ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/startup_worker.py", line 52, in measure
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 0ca9357975d76a3d: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724186.971505  250655 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724187.035556  250655 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724188.423478  250655 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724188.721578  250655 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 0ca9357975d76a3d: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724192.529540  250716 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724192.595918  250716 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724193.689263  250716 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724193.980746  250716 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 0ca9357975d76a3d: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724197.819586  250776 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724197.883965  250776 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724199.423809  250776 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724199.810801  250776 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- dfd57d2e46a245b4: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724203.797617  250851 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724203.861980  250851 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724205.406017  250851 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724205.831439  250851 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- dfd57d2e46a245b4: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724209.952544  250947 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724210.019466  250947 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724211.440166  250947 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724211.875194  250947 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- dfd57d2e46a245b4: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724215.997622  251007 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724216.062369  251007 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724217.252124  251007 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724217.545752  251007 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 3a0a538a161ef6a5: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724221.333625  251064 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724221.397060  251064 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724222.520567  251064 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724222.808850  251064 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 3a0a538a161ef6a5: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724226.587454  251122 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724226.630641  251122 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724227.639201  251122 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724227.941257  251122 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 3a0a538a161ef6a5: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724231.812212  251196 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724231.877009  251196 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724233.008445  251196 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724233.293691  251196 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 214f08c7b617513b: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724237.079892  251253 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724237.144290  251253 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724238.269381  251253 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724238.561652  251253 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 342, in train_tensorflow
    return train_tensorflow_matmul(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 654, in train_tensorflow_matmul
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 214f08c7b617513b: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724242.373100  251324 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724242.438422  251324 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724243.961652  251324 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724244.329821  251324 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 342, in train_tensorflow
    return train_tensorflow_matmul(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 654, in train_tensorflow_matmul
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 214f08c7b617513b: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724248.123626  251383 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724248.188095  251383 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724249.615300  251383 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724249.908470  251383 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 342, in train_tensorflow
    return train_tensorflow_matmul(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 654, in train_tensorflow_matmul
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- b9e680be5b2f640e: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724253.712105  251444 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724253.776155  251444 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724255.007952  251444 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724255.299997  251444 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- b9e680be5b2f640e: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724259.094034  251542 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724259.135025  251542 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724260.167106  251542 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724260.470431  251542 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- b9e680be5b2f640e: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724264.348362  251616 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724264.414058  251616 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724265.538500  251616 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724265.828417  251616 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 349, in train_tensorflow
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- b5c4bf4aad1d1623: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724269.580176  251673 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724269.622112  251673 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724270.613014  251673 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724271.041432  251673 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 345, in train_tensorflow
    return train_tensorflow_language(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 574, in train_tensorflow_language
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- b5c4bf4aad1d1623: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724274.876443  251742 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724274.941487  251742 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724276.152194  251742 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724276.574584  251742 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 345, in train_tensorflow
    return train_tensorflow_language(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 574, in train_tensorflow_language
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- b5c4bf4aad1d1623: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724280.418067  251801 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724280.482868  251801 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724281.516241  251801 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724281.938918  251801 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 345, in train_tensorflow
    return train_tensorflow_language(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 574, in train_tensorflow_language
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 4459438addeae8c6: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724539.203795  254845 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724539.268763  254845 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724540.720569  254845 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724541.964490  254845 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 4459438addeae8c6: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724545.966848  254914 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724546.031747  254914 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724547.591239  254914 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724549.260494  254914 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- 4459438addeae8c6: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724553.285351  254979 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724553.349597  254979 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724554.906816  254979 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724556.161641  254979 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- f4d23a10e0d42e77: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724560.124439  255045 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724560.190057  255045 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724561.736749  255045 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724563.089797  255045 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- f4d23a10e0d42e77: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724567.062190  255107 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724567.125828  255107 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724568.345832  255107 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724569.558056  255107 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
- f4d23a10e0d42e77: status=failed, error=WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724573.542699  255203 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1793724573.606457  255203 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1793724574.881791  255203 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
W0000 00:00:1793724576.012632  255203 gpu_device.cc:2365] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 970, in <module>
    result = train_case(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 957, in train_case
    result = train_tensorflow(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 339, in train_tensorflow
    return train_tensorflow_checkpoint(case)
  File "/run/media/inatel-crr/FCB0ACA7B0AC69BA/Bitdefender/bitdefender-ml-benchmark/src/bdbench/worker.py", line 785, in train_tensorflow_checkpoint
    raise RuntimeError('Selected CUDA device is unavailable to TensorFlow')
RuntimeError: Selected CUDA device is unavailable to TensorFlow
, contamination=[], warnings=[]
