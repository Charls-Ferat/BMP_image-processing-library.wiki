# Benchmarking Guide

How to measure the library's performance. For recorded results, see [Benchmark Results](Benchmark-Results). For build steps, see [Getting Started](Getting-Started).

## What it runs

`tests/bench_mark.c` processes 10 images (`img0.bmp` to `img9.bmp`) with 4 transformations each:

| # | Transformation |
|---|---|
| 0 | Horizontal flip → grayscale |
| 1 | Horizontal flip → RGB |
| 2 | Vertical flip → grayscale |
| 3 | Vertical flip → RGB |

That makes 40 OpenMP tasks, each working on its own copy of the image. `image_blur` is not included.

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

- Set threads with `OMP_NUM_THREADS`.
- Make sure all 10 images exist. A missing image is skipped without an error, which makes the run look faster.
- Times include file reading and writing, not only the flips.