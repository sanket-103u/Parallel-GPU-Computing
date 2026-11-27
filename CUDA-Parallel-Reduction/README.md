# Parallel Reduction in CUDA

## 1. Project Overview

This project implements Parallel Reduction using CUDA to calculate the sum of 2²⁴ (16,777,216) floating-point numbers using GPU parallel processing.

The experiment compares three implementations:

- CPU Reference Implementation
- Naive CUDA Reduction Kernel
- Optimised CUDA Reduction Kernel

The main objective is to understand how parallel processing, shared memory, sequential addressing and warp shuffle improve GPU performance.

## 2. Team Members

| Sl. No. | Name |
|---|---|
| 1 | Bhoomi Bankapur |
| 2 | Sneha Shettar |
| 3 | Sanket Ullagaddi |

## 3. Hardware and Software Requirements

**Hardware:**
- GPU: NVIDIA GeForce RTX 5060 Ti
- SMs: 36
- Global Memory: 15.93 GiB
- Compute Capability: 12.0

**Software:**
- NVIDIA CUDA Toolkit
- NVIDIA GPU Driver
- C++ / CUDA Compiler (NVCC)
- Windows or Linux

## 4. Experiment Methodology

### A. CPU Reference
Calculates the sum of all input elements sequentially on the CPU.

### B. Naive CUDA Kernel
- Uses shared memory.
- Uses interleaved addressing.
- Uses `__syncthreads()` for synchronisation.
- Each block calculates a partial sum.

### C. Optimised CUDA Kernel
Three optimisations are implemented:

1. First addition during loading.
2. Sequential addressing to reduce divergence and bank conflicts.
3. Warp shuffle using `__shfl_down_sync()` to reduce shared memory usage and synchronisation.

Multiple GPU passes combine the partial sums to produce the final result.

## 5. Commands to Execute

### Step 1: Check NVIDIA GPU

```bash
nvidia-smi
```

### Step 2: Check CUDA Compiler

```bash
nvcc --version
```

### Step 3: Compile the CUDA Program

```bash
nvcc -O3 parallel_reduction.cu -o parallel_reduction
```

### Step 4: Execute the Program

**Windows:**
```bash
.\parallel_reduction.exe
```

**Linux:**
```bash
./parallel_reduction
```

Note: The source filename and compile command should match the actual CUDA source code in this repository.

## 6. Experimental Results

Input Size: 16,777,216 floating-point numbers (64 MiB).

| Method | Execution Time | Bandwidth | Speedup |
|---|---:|---:|---:|
| CPU Reference | 7.741 ms | 8.67 GB/s | 1.00x |
| Naive GPU | 0.3603 ms | 186.25 GB/s | 21.48x |
| Optimised GPU | 0.1723 ms | 389.49 GB/s | 44.93x |

### Block Size Experiment

| Block Size | Naive Time (ms) | Optimised Time (ms) |
|---|---:|---:|
| 128 | 0.3479 | 0.1724 |
| 256 | 0.3810 | 0.1835 |
| 512 | 0.4270 | 0.1713 |
| 1024 | 0.7135 | 0.2544 |

Best block size:
- Naive GPU: 128
- Optimised GPU: 512

## 7. Experiment Output Screenshot

The following screenshot shows the actual execution results, including CPU execution time, GPU execution time, speedup, bandwidth, block-size experiment and correctness verification.

![CUDA Experiment Results](screenshots/cuda-results.png)

## 8. Conclusion

The experiment demonstrates that CUDA parallel reduction significantly improves computation performance compared to sequential CPU execution.

The optimised CUDA kernel achieved:

- 44.93x speedup compared to CPU.
- 2.09x improvement over the naive GPU kernel.
- 389.49 GB/s effective bandwidth.
- 86.9% utilisation of theoretical peak bandwidth.
- All 88 edge-case correctness checks passed.

This experiment demonstrates the importance of thread cooperation, shared memory, sequential addressing and warp-level primitives in GPU programming.

## 9. Learning Outcomes

- Understanding parallel reduction.
- Understanding CUDA threads, blocks and warps.
- Using shared memory and synchronisation.
- Understanding branch divergence and bank conflicts.
- Optimising GPU kernels.
- Comparing CPU and GPU performance.
