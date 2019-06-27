Welcome to the OpenCL_wavefront wiki!

# Result

[msec]

## Sync on Host
| CPU/GPU | OS | OCL(driver) | initial | after refactoring | use enqueueNDRangeKernel() | bug fix: only one horizontal workgroup | shorten the number of vertical workgroups |
|---------|--|-|-|-|-|-|-|
| NVIDIA GeForce GTX 1060 6GB | Win 10 | 1.2(388.13) | 5.55858 | 6.22121 | N/A | N/A | 0.805087 |
| Intel Iris Graphics 5100 (Haswell Gen7.5) | macOS | 1.2(Nov  9 2017 18:56:36) | 132.65 | N/A | N/A | N/A | 2.10498 |
| Gen8 | macOS | 1.2() | N/A | N/A | N/A | N/A | 2.6??? |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0(22.20.16.4836) | 44.5259 | 49.9032 | 44.6679 | 1.94808 | 1.72283 |
| Intel Core i5-6500 (Skylake) | Win 10 | 2.0(7.0.0.2567) | 49.4896 | 48.8869 | N/A | N/A | 2.54822 |

## Sync on Dev
