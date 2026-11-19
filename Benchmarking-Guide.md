# Benchmarking Guide

How to measure the library's performance. For recorded results, see [Benchmark Results](Benchmark-Results). For build steps, see [Getting Started](Getting-Started).

## What it runs

`tests/bench_mark.c` processes 10 images (`img0.bmp` to `img9.bmp`) with 8 transformations each:

| # | Transformation |
|---|---|
| 0 | Horizontal flip → grayscale |
| 1 | Horizontal flip → RGB |
| 2 | Vertical flip → grayscale |
| 3 | Vertical flip → RGB |
| 4 | Derivative X → grayscale |
| 5 | Derivative X → RGB |
| 6 | Derivative Y → grayscale |
| 7 | Derivative Y → RGB |

That makes 480 results, saved as `images/output/Test<image>_<name>.bmp` (for example `Test0_DerXGray.bmp`). `image_blur` is not included.

## How it is parallelized

OpenMP splits the **10 images** across **5 threads**. Each thread loads one image, applies the 8 transformations to it one after another (each on a fresh copy), then moves on to the next image. Only about one image per thread is in memory at a time.

## Steps

1. Build and place the 10 input images (see [Getting Started](Getting-Started)).
2. From the repository root, run:

```bash
python3 tests/benchmark.py      # Linux / macOS
python tests\benchmark.py       # Windows
```

The script does 1 warm-up run and 10 timed runs.

## Output

- Console: mean, min, max and standard deviation.
- File: `results/benchmark_<date>_<time>.csv` with one row per run plus the summary values.

## Two kinds of time

| Source | Measures |
|---|---|
| `Total time` printed by the C program | Time inside the program (`omp_get_wtime`) |
| `benchmark.py` | Whole process, including startup |

Use one consistently when comparing results.

## Tips

- **Thread count:** it is fixed in the code (`#define NUM_THREADS 5`). The `OMP_NUM_THREADS` variable has no effect because the program calls `omp_set_num_threads`. To test another count, change the number and rebuild.
- Make sure all 10 images exist. A missing image is skipped without an error, which makes the run look faster.
- Times include file reading and writing, not only the transformations.
- Output files are overwritten on every run.