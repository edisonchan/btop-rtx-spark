# btop-rtx-spark

Fork of [aristocratos/btop](https://github.com/aristocratos/btop) v1.4.8 with GPU
monitoring enabled on NVIDIA GB10/GB20B-based unified-memory systems: DGX Spark and
RTX Spark N1X (e.g. ASUS ProArt GR1X). The upstream README is kept in
[UPSTREAM_README.md](UPSTREAM_README.md).

## Problem

Two separate issues keep btop from reporting the GPU on these machines:

1. The Makefile defaults `GPU_SUPPORT` to `false` on anything other than
   `linuxx86_64` / `macosarm64`, so on aarch64 the NVML collector is compiled out
   entirely.
2. On unified-memory GB10/GB20B parts, NVML reports device memory as
   `NVML_ERROR_NOT_SUPPORTED` (`nvidia-smi` shows `Memory-Usage: Not Supported`).
   Even with the NVML collector built, the GPU panel shows no MEM row.

## Changes

### `Makefile`

`GPU_SUPPORT` and `INTEL_GPU_SUPPORT` default to `true` on `linuxaarch64` (non-static
builds). `INTEL_GPU_SUPPORT` is required alongside `GPU_SUPPORT`: the shared igt
objects under `src/linux/intel_gpu_top/` provide symbols the generic GPU collection
framework references, and omitting them breaks the link. This mirrors what upstream
already does for `linuxx86_64`.

### `src/linux/btop_collect.cpp`

Adds a `Gpu::Uma` namespace used as fallback when NVML reports memory unsupported.
Accounting follows upstream [nvitop](https://github.com/XuehaiPan/nvitop) commit
`b486b8c` (fix #234, "correct shared-memory accounting on RTX Spark N1X and DGX
Spark"):

```
total = MemTotal
used  = MemTotal - MemAvailable
```

i.e. reclaimable page cache counts as available, matching what the GPU can actually
allocate against. The raw values other interfaces report are wrong for this purpose:
NVML v1 is dead on this chip, `nvmlDeviceGetMemoryInfo_v2` returns
`FUNCTION_NOT_FOUND` on driver 620.73.04, and `cuMemGetInfo` reports physical MemFree
as free memory, charging kernel page cache to the GPU — an idle machine with ~36 GiB
of clean page cache shows ~40 GiB of phantom "GPU memory" through that path.

The fallback only activates when NVML memory queries fail, so behaviour on discrete
GPUs is unchanged. No NVML v2, no persistent CUDA context (btop stays out of
`nvidia-smi` process listings), no new dependencies.

## Build

Tested on Ubuntu 26.04 (aarch64), driver 620.73.04:

```sh
make -j$(nproc)
sudo make install
```

`GPU_SUPPORT : true` should appear in the build banner. Press `5` in btop for the
GPU panel; the MEM row shows used/total consistent with nvitop.

## Known behaviour

- GPU utilization, temperature, clocks and power come from NVML and work normally.
- MEM total reflects the system-wide memory budget the CUDA driver exposes as the
  device budget on these parts (~57.4 GiB of 64 GB). It is a proxy for "memory the
  GPU could be given", not a per-allocation ledger; NVML per-process
  `usedGpuMemory` reports 0 on this driver.
- Data is read from `/proc/meminfo` per refresh; no privileges required.

## Upstream status

Upstream btop has no aarch64 GPU support and no unified-memory fallback as of
v1.4.8. Both changes here are self-contained and are plausible upstream candidates;
the accounting policy deliberately tracks nvitop, which is maintained by the same
author whose pynvml bindings NVIDIA links to for Spark porting guidance.

## License

This fork is distributed under the same terms as upstream btop.

- The btop sources and the changes in this fork: **Apache License 2.0**, see
  [LICENSE](LICENSE).
- Vendored [{fmt}](https://github.com/fmtlib/fmt) under `include/fmt/`: **MIT**, see
  [`include/fmt/LICENSE.rst`](include/fmt/LICENSE.rst).
- Vendored Intel GPU Top snippets under `src/linux/intel_gpu_top/` (from
  [igt-gpu-tools](https://gitlab.freedesktop.org/drm/igt-gpu-tools), pinned in
  [`source.txt`](src/linux/intel_gpu_top/source.txt)): **MIT**, per SPDX headers in
  the individual files.

The NVIDIA driver and NVML/CUDA libraries are not redistributed here; they are loaded
at runtime from the system and carry their own NVIDIA license. Building or running
this tool does not alter those terms.

## Acknowledgements

The unified-memory accounting follows
[nvitop](https://github.com/XuehaiPan/nvitop) by Xuehai Pan (Apache-2.0), specifically
commit `b486b8c`. The aarch64 `GPU_SUPPORT` gate was first worked out in the DGX Spark
community; this repo just packages it with a memory fallback that survives the
NVML/CUDA quirks of driver 620.73.04.
