Dated, machine-specific measurements of the benchmark program. For how it works and do your own benchmark, see the [Benchmarking Guide](Benchmarking-Guide).

## What was measured

| Item | Value |
|---|---|
| Program | `tests/bench_mark.c` |
| Parallelization model | OpenMP parallel loop: the 10 images are split across **5 threads** |
| Workload | 10 images × 8 transformations = 80 output files |
| Transformations | Horizontal flip · Vertical flip · Derivative X · Derivative Y (each to grayscale and to RGB) |
| Not included | `image_blur` (this benchmark does not exercise it) |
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
<img width="751" height="452" alt="image" src="https://github.com/user-attachments/assets/e1360b65-45c8-4ede-9543-581da1769814" />

*Figure 1. Mean execution time in seconds per machine.*

| Machine | Mean (s) | Min (s) | Max (s) | Std. dev. (s) |
|---|---|---|---|---|
| A: macOS, Apple Silicon | **1.939** | 1.419 | 3.091 | 0.513 |
| B: Windows, AMD | 5.203 | 3.145 | 7.023 | 1.453 |
| C: Windows, Intel | 4.956 | 4.251 | 5.659 | 0.531 |

### Individual runs (seconds)

| Run | A | B | C |
|---|---|---|---|
| 1 | 2.093 | 3.639 | 5.659 |
| 2 | 2.200 | 7.018 | 5.576 |
| 3 | 2.286 | 6.139 | 5.111 |
| 4 | 1.856 | 3.357 | 4.720 |
| 5 | 1.599 | 5.399 | 4.263 |
| 6 | 3.091 | 7.023 | 5.115 |
| 7 | 1.901 | 3.145 | 4.251 |
| 8 | 1.419 | 6.249 | 5.008 |
| 9 | 1.506 | 5.375 | 4.396 |
| 10 | 1.438 | 4.687 | 5.462 |

## Limitations of this comparison

- The workload covers **flips & derivatives only**, so these numbers say nothing about `image_blur`.
- The task includes file I/O, so storage speed can influence the result as much as CPU speed.
- The machines differ in several ways at once (CPU, storage, OS, compiler, Python version), so the differences cannot be attributed to a single factor.
- Output files are overwritten on every run, so disk caching may affect repeated runs.

