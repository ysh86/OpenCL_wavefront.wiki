Welcome to the OpenCL_wavefront wiki!

# Result

[msec]

## Sync on Host
| CPU/GPU | OS | OCL (driver) | initial | after refactoring | use enqueueNDRangeKernel() | bug fix: only one horizontal workgroup | [shorten the number of vertical workgroups](https://github.com/ysh86/OpenCL_wavefront/releases/tag/v0.0.1) |
|---------|--|-|-|-|-|-|-|
| NVIDIA GeForce GTX 1060 6GB | Win 10 | 1.2 (388.13) | 5.55858 | 6.22121 | N/A | N/A | 0.805087 |
| Intel Iris Graphics 5100 (Haswell Gen7.5) | macOS | 1.2 (Nov  9 2017 18:56:36) | 132.65 | N/A | N/A | N/A | 2.10498 |
| Intel Iris Graphics 6100 (Broadwell Gen8) | macOS | 1.2 (Nov 13 2017 23:30:00) | 101.40 | N/A | N/A | N/A | 2.57419 |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (22.20.16.4836) | 44.5259 | 49.9032 | 44.6679 | 1.94808 | 1.72283 |
| Intel Core i5-6500 (Skylake) | Win 10 | 2.0 (7.0.0.2567) | 49.4896 | 48.8869 | N/A | N/A | 2.54822 |

## Sync on Dev

### OpenCL 1.2
| CPU/GPU | OS | OCL (driver) | [Sync on Host](https://github.com/ysh86/OpenCL_wavefront/releases/tag/v0.0.1) | ([no Sync](https://github.com/ysh86/OpenCL_wavefront/releases/tag/v0.1.0)) | [raster scan](https://github.com/ysh86/OpenCL_wavefront/releases/tag/v0.1.0) (no fence) | [diagonal](https://github.com/ysh86/OpenCL_wavefront/releases/tag/v0.2.0) (no fence) |
|---------|--|-|-|-|-|-|
| NVIDIA GeForce GTX 1060 6GB | Win 10 | 1.2 (388.13) | 0.805087 | 0.062368 | 1.5012 | 0.263713 (0.250944) |
| AMD Radeon RX 550 640SP     | Win 10 | 2.0 (2841.19)| 0.896576 | N/A      | N/A    | 0.688567 (0.645728) |
| Intel Iris Graphics 5100 (Haswell Gen7.5) | macOS | 1.2 (Nov  9 2017 18:56:36) | 2.10498 | 0.742715 | (failed) | (failed) |
| Intel Iris Graphics 6100 (Broadwell Gen8) | macOS | 1.2 (Nov 13 2017 23:30:00) | 2.57419 | 0.564988 | 10.8554 (8.48727) | 1.52295 (1.06553) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (22.20.16.4836) | 1.72283 | 0.405238 | 8.11405 | 1.43025 (1.25452) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (NEO 25.20.100.6373) | 0.918221??? | 0.31925 | 7.70785 (6.51216) | 1.34826 (1.13885) |
| Intel Core i5-6500 (Skylake) | Win 10 | 2.0 (7.0.0.2567) | 2.54822 | 0.51309 | (failed) | (failed) |

### OpenCL 2.x
| CPU/GPU | OS | OCL (driver) | diagonal (no fence) |
|---------|----|--------------|---------------------|
| AMD Radeon RX 550 640SP              | Win 10 | 2.0 (2841.19) | 0.330398 (no diff???) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (22.20.16.4836) | 1.38985 (1.20975) |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (NEO 25.20.100.6373) | 1.32079 (1.11204) |
| Intel Core i5-6500 (Skylake) | Win 10 | 2.0 (7.6.0.716) | (failed) |


# GPU specs

| GPU | GFLOPS (boost) | VRAM GB/s | Shared GB/s | [flops/fetch] | memo |
|-----|----------------|-----------|-------------|---------------|------|
| NVIDIA GeForce RTX 2060 Super             | 6397 (7181) | 448 | -    | 57   | |
| NVIDIA GeForce GTX 1060 6GB               | 3983 (4534) | 192 | 1992 | 83   | |
| NVIDIA GeForce GT 1030                    | 972 (1166)  | 48  | -    | 81   | |
| AMD Radeon RX 550 640SP                   | 1408 (1523) | 96  | -    | 59   | |
| Intel Iris Graphics 5100 (Haswell Gen7.5) | 704         | 25.6| -    | 110  | |
| Intel Iris Graphics 6100 (Broadwell Gen8) | 844.8       | 25.6| -    | 132  | |
| Intel HD Graphics 530 (Skylake Gen9)      | 403.2       | 25.6| -    | 64.0 | DDR4 34.1[GB/s] |
| Intel Core i5-6500 (Skylake) | 409.6 (460.8) | 25.6| -    | 63.0 | DDR4 34.1[GB/s] |

ELSA GeForce RTX 2060 Super S.A.C
------------------------------------
Turing CC7.5

### GFLOPS
* 2176[cores] * 1.470[GHz] * 2[flops/clock] = 6.397[TFLOPS]
* 2176[cores] * 1.650[GHz(Boost)] * 2[flops/clock] = 7.181[TFLOPS]
### memory
* Global 256[bit] * 7[GHz] * 2[DDR] = 448[GB/s]
### ratio = flops:bandwidth
* Global 6397[GFLOPS] : 448/4[Gfloat/s] = 57[flops/float fetch]

ZOTAC 1060 AMP
------------------------------------
Pascal CC6.1

### GFLOPS
* 1280[cores] * 1.556[GHz] * 2[flops/clock] = 3.983[TFLOPS]
* 1280[cores] * 1.771[GHz(Boost)] * 2[flops/clock] = 4.534[TFLOPS]
### memory
* Global 192[bit] * 4[GHz] * 2[DDR] = 192[GB/s]
* Shared 1.556[Gfloat/s] * 32[banks] * 10[SMs] * 4[bytes/float] = 1992[GB/s]
### ratio = flops:bandwidth
* Global 3983[GFLOPS] : 192/4[Gfloat/s] = 83[flops/float fetch]
* Shared 3983[GFLOPS] : 1992/4[Gfloat/s] = 8[flops/float fetch]

MSI GT 1030 (just 1/4)
----------------------------
Pascal CC6.1 (GP108-300)

### GFLOPS
* 384[cores] * 1.265[GHz] * 2[flops/clock] = 0.972[TFLOPS]
* 384[cores] * 1.518[GHz(Boost)] * 2[flops/clock] = 1.166[TFLOPS]
### memory
* Global 64[bit] * 3.003[GHz] * 2[DDR] = 48[GB/s]
### ratio = flops:bandwidth
* Global 972[GFLOPS] : 48/4[Gfloat/s] = 81[flops/float fetch]

RD-RX550-E2GB/OC
----------------------------
Baffin LE (Polaris 12, GCN 1.3 4th gen)

### GFLOPS
* 640[cores] * 1.100[GHz] * 2[flops/clock] = 1.408[TFLOPS]
* 640[cores] * 1.190[GHz(Boost)] * 2[flops/clock] = 1.523[TFLOPS]
### memory
* Global 128[bit] * 3.000[GHz] * 2[DDR] = 96[GB/s]
### ratio = flops:bandwidth
* Global 1408[GFLOPS] : 96/4[Gfloat/s] = 59[flops/float fetch]

MacBook Pro (Retina, 13-inch, Late 2013)
-----------------------------------------------
* CPU: Haswell i5-4258U 2C4T @ 2.4GHz(2.9GHz), 25.6[GB/s]
* GPU: Iris Graphics 5100 gen7.5
    * 40[EU] * 2[FPU/EU] * 4[SIMD/FPU] * 2[OPs(MAD)/clock] * 1.10GHz = 704[GFLOPS]
    * 704[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 110 [flops/float]

MacBook Pro (Retina, 13-inch, Early 2015)
------------------------------------------------
* CPU: Broadwell i5-5287U 2C4T @ 2.9GHz(3.3GHz), 25.6[GB/s]
* GPU: Iris Graphics 6100 gen8
    * 48[EU] * 2[FPU/EU] * 4[SIMD/FPU] * 2[OPs(MAD)/clock] * 1.10 GHz = 844.8[GFLOPS]
    * 844.8[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 132 [flops/float]

Desktop (2017/1)
---------------------------------------------------
* CPU: Skylake i5-6500 4C4T @ 3.20GHz(3.60GHz), 25.6[GB/s](Max 34.1[GB/s])
    * 4[cores] * 2[ports] * (256 / 32)[AVX2] * 2[OPs(FMA)/clock] * 3.2 GHz = 409.6[GFLOPS]
    * 4[cores] * 2[ports] * (256 / 32)[AVX2] * 2[OPs(FMA)/clock] * 3.6 GHz = 460.8[GFLOPS]
    * 409.6[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 64.0[flops/float]
* GPU: HD Graphics 530 gen9 (SIMT scalar)
    * 24[EU] * 2[FPU/EU] * 4[SIMD/FPU] (=192) * 2[OPs(MAD)/clock] * 1.05 GHz = 403.2[GFLOPS]
    * 403.2[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 63.0[flops/float]

Desktop Sub (2013)
---------------------------------------------------
* CPU: Ivy Bridge i3-3225 2C4T @ 3.30GHz, i7-3770T 4C8T @ 2.50-3.70GHz, 25.6[GB/s]
    * 2[cores] * 2[ports] * (256 / 32)[AVX] * 1[OPs(Mul or Add)/clock] * 3.3 GHz = 105.6[GFLOPS]
    * 105.6[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 16.5[flops/float]
    * 4[cores] * 2[ports] * (256 / 32)[AVX] * 1[OPs(Mul or Add)/clock] * 2.5 GHz = 160.0[GFLOPS]
    * 4[cores] * 2[ports] * (256 / 32)[AVX] * 1[OPs(Mul or Add)/clock] * 3.09 GHz = 197.8[GFLOPS]
    * 4[cores] * 2[ports] * (256 / 32)[AVX] * 1[OPs(Mul or Add)/clock] * 3.7 GHz = 236.8[GFLOPS]
    * 236.8[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 37.0[flops/float]
* GPU: HD Graphics 4000 gen7 (vector)
    * 16[EU] * 2[FPU/EU] * 4[SIMD/FPU] (=128) * 2[OPs(MAD)/clock] * 1.05 GHz = 268.8[GFLOPS]
    * 268.8[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 42.0[flops/float]
    * 16[EU] * 2[FPU/EU] * 4[SIMD/FPU] (=128) * 2[OPs(MAD)/clock] * 1.15 GHz = 294.4[GFLOPS]
    * 294.4[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 46.0[flops/float]
* GPU: MSI GT 710 2GD3H LP, Kepler GK208 CC3.5 (about 1/12)
    * 192[cores] * 0.954[GHz] * 2[flops/clock] = 0.3663[TFLOPS]
    * Global 64[bit] * 0.800[GHz] * 2[DDR] = 12.8[GB/s]
    * 366.3[GFLOPS] / (12.8[GB/s] / sizeof(float)) = 114[flops/float]