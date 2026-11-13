# Benchmark Results

Dated, machine-specific measurements of the benchmark program. 

## What was measured

| Item | Value |
|---|---|
| Program | `tests/bench_mark.c` |
| Parallelization model | OpenMP **task parallelism**: one task per image, with a nested task per transformation |
| Workload | 10 images × 4 transformations = 40 tasks, 1 thread per task |
| Transformations | Horizontal flip → grayscale · Horizontal flip → RGB · Vertical flip → grayscale · Vertical flip → RGB |
| Not included | `image_blur` (this benchmark does not exercise it) |
| Build command | `gcc -O2 -fopenmp src/image.c tests/bench_mark.c -o build/image_processor` |

Each task works on its own copy of the image, so tasks never share data. The measured time includes BMP reading, the transformation, BMP writing and process overhead, not only the flips.


## Results

<img width="756" height="454" alt="image" src="https://github.com/user-attachments/assets/cec805a6-6119-472e-8aa8-dbd9e6f10233" />

*Figure 1. Mean execution time in seconds per machine.*

## Limitations of this comparison

- The workload covers **flips only**, so these numbers say nothing about `image_blur`.
- The task includes file I/O, so storage speed can influence the result as much as CPU speed.
- The machines differ in several ways at once (CPU, storage, OS, compiler), so the differences cannot be attributed to a single factor.
- Output files are overwritten on every run, so disk caching may affect repeated runs.

