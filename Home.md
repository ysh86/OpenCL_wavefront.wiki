Welcome to the OpenCL_wavefront wiki!

# Result

[msec]

## Sync on Host
| CPU/GPU | OS | OCL (driver) | initial | after refactoring | use enqueueNDRangeKernel() | bug fix: only one horizontal workgroup | [shorten the number of vertical workgroups](https://github.com/ysh86/OpenCL_wavefront/releases/tag/v0.0.1) |
|---------|--|-|-|-|-|-|-|
| NVIDIA GeForce GTX 1060 6GB | Win 10 | 1.2 (388.13) | 5.55858 | 6.22121 | N/A | N/A | 0.805087 |
| Intel Iris Graphics 6100 (Broadwell Gen8) | macOS | 1.2 (Nov 13 2017 23:30:00) | 101.40 | N/A | N/A | N/A | 2.57419 |
| Intel Iris Graphics 5100 (Haswell Gen7.5) | macOS | 1.2 (Nov  9 2017 18:56:36) | 132.65 | N/A | N/A | N/A | 2.10498 |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (22.20.16.4836) | 44.5259 | 49.9032 | 44.6679 | 1.94808 | 1.72283 |
| Intel Core i5-6500 (Skylake) | Win 10 | 2.0 (7.0.0.2567) | 49.4896 | 48.8869 | N/A | N/A | 2.54822 |

## Sync on Dev

### OpenCL 1.2
| CPU/GPU | OS | OCL (driver) | [Sync on Host](https://github.com/ysh86/OpenCL_wavefront/releases/tag/v0.0.1) | ([no Sync](https://github.com/ysh86/OpenCL_wavefront/releases/tag/v0.1.0)) | [raster scan](https://github.com/ysh86/OpenCL_wavefront/releases/tag/v0.1.0) (no fence) | [diagonal](https://github.com/ysh86/OpenCL_wavefront/releases/tag/v0.2.0) (no fence) |
|---------|--|-|-|-|-|-|
| NVIDIA GeForce RTX 2060 Super | Win 10 | 1.2 (456.55) | - | - | - | 0.222566 (0.219447)  |
| NVIDIA GeForce GTX 1060 6GB | Win 10 | 1.2 (388.13) | 0.805087 | 0.062368 | 1.5012 | 0.263713 (0.250944) |
| AMD Radeon RX 550 640SP     | Win 10 | 2.0 (2841.19)| 0.896576 | N/A      | N/A    | 0.688567 (0.645728) |
| Intel Iris Plus Graphics 645 (Coffee Lake Gen9) | macOS | 1.2 (Jul 6 2020 11:56:19) | - | - | - | 0.924316 (0.922376) |
| Intel Iris Graphics 6100 (Broadwell Gen8) | macOS | 1.2 (Nov 13 2017 23:30:00) | 2.57419 | 0.564988 | 10.8554 (8.48727) | 1.52295 (1.06553) |
| Intel Iris Graphics 5100 (Haswell Gen7.5) | macOS | 1.2 (Nov  9 2017 18:56:36) | 2.10498 | 0.742715 | (failed) | (failed) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 3.0 (NEO 27.20.100.8935) | - | - | - | 1.50254 (-) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.1 (NEO 27.20.100.7989) | - | - | - | 1.33255 (1.12195) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (NEO 25.20.100.6373) | 0.918221??? | 0.31925 | 7.70785 (6.51216) | 1.34826 (1.13885) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (22.20.16.4836) | 1.72283 | 0.405238 | 8.11405 | 1.43025 (1.25452) |
| Intel Core i5-6500 (Skylake) | Win 10 | 2.0 (7.0.0.2567) | 2.54822 | 0.51309 | (failed) | (failed) |

### OpenCL 2.x
| CPU/GPU | OS | OCL (driver) | diagonal (no fence) |
|---------|----|--------------|---------------------|
| AMD Radeon RX 550 640SP              | Win 10 | 2.0 (2841.19) | 0.330398 (no diff???) |
| Intel UHD Graphics 610 (Comet Lake Gen9) | Win 11 | 3.0 (NEO 30.0.100.9922) | 2.58448 (-) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 3.0 (NEO 27.20.100.8935) | 1.27467 (-) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.1 (NEO 27.20.100.7989) | (failed) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (NEO 25.20.100.6373) | 1.32079 (1.11204) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (22.20.16.4836) | 1.38985 (1.20975) |
| Intel Core i5-6500 (Skylake) | Win 10 | 2.0 (7.6.0.716) | (failed) |
