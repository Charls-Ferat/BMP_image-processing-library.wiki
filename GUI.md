Desktop interface for the library. For the underlying functions, see [Library](Library). For example results, see [Gallery](Gallery).

## Overview

The BMP Image Processor GUI lets you load several BMP images, choose transformations and process them all in one batch. It calls the original C library for every read, transform and write.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/29e56ad6-d393-4542-9ab8-54b55580ad27" />

*Figure 1. Main window of the GUI.*

## Technologies

| Item | Value |
|---|---|
| Language | C++17 |
| Framework | Qt 6.8.3 Widgets |
| Bridge to the library | `ImageProcessor` (C++ class that calls the C functions) |
| Parallelism | Qt background thread + OpenMP |

<img width="800" alt="image" src="https://github.com/user-attachments/assets/fac5483d-3b76-49e0-8378-0b9d4fda2468" />

*Figure 2. Main window of the GUI. Images added and ready for transformations*

## Output files

- Results are saved as BMP files in the folder you choose.
- Filenames are made unique, so existing files are **not overwritten**. A "_x" is added.

## Limitations

- Input must be uncompressed 24-bit BMP (the library's reading limit).