Dated, machine-specific measurements of the benchmark program. For how it works and do your own benchmark, see the [Benchmarking Guide](Benchmarking-Guide).

## What was measured

| Item | Value |
|---|---|
| Program | `tests/bench_mark.c` |
| Parallelization model | OpenMP parallel loop: the 10 images are split across **5 threads** |
| Workload | 10 images × 10 transformations = 100 output files |
| Transformations | Horizontal flip · Vertical flip · Derivative X · Derivative Y · Blur (kernel:9) >> (each to grayscale and to RGB) |
| Build command | `gcc -O2 -fopenmp src/image.c tests/bench_mark.c -o build/image_processor` |
| Measurement | `benchmark.py`, whole-process time (1 warm-up run + 10 timed runs) |
| Date | 2026-11-19 |

Each thread loads one image and applies the 8 transformations to it, each on its own copy, so threads never share data. The measured time includes BMP reading, the transformations, BMP writing and process startup.

## Test machines

| | Machine A | Machine B | Machine C |
|---|---|---|---|
| OS | macOS (arm64) | Windows 11 | Windows 11 |
| Processor | Apple M2 | AMD64 Ryzen 7 | Intel Core i5 |
| Python | 3.14.8 | 3.14.7 | 3.10.11 |
| Threads used | 5 | 5 | 5 |

## Results
<img width="751" height="452" alt="image" src="https://github.com/user-attachments/assets/5b332425-5c2b-4f6b-b0e6-3ab74f670e56" />

*Figure 1. Mean execution time in seconds per machine.*

| Machine | Mean (s) | Min (s) | Max (s) | Std. dev. (s) |
|---|---|---|---|---|
| A: macOS, Apple M2 | **4.002** | 3.908 | 4.098 | 0.060 |
| B: Windows, AMD Ryzen 7 | 8.191 | 6.773 | 10.046 | 1.080 |
| C: Windows, Intel Core i5 | 10.426 | 9.232 | 12.065 | 0.904 |

### Individual runs (seconds)

| Run | A | B | C |
|---|---|---|---|
| 1 | 3.977 | 7.748 | 10.512 |
| 2 | 4.098 | 9.526 | 10.191 |
| 3 | 3.998 | 6.788 | 9.232 |
| 4 | 3.988 | 7.605 | 10.370 |
| 5 | 3.925 | 7.737 | 9.983 |
| 6 | 4.054 | 6.773 | 12.065 |
| 7 | 4.027 | 8.314 | 9.416 |
| 8 | 3.908 | 8.829 | 11.789 |
| 9 | 4.067 | 10.046 | 10.553 |
| 10 | 3.975 | 8.544 | 10.146 |

## Limitations of this comparison

- The task includes file I/O, so storage speed can influence the result as much as CPU speed.
- The machines differ in several ways at once (CPU, storage, OS, compiler, Python version), so the differences cannot be attributed to a single factor.
- Output files are overwritten on every run, so disk caching may affect repeated runs.

