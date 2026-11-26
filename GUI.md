Desktop interface for the library. For the underlying functions, see [Library](Library). For example results, see [Gallery](Gallery).

## Overview

The BMP Image Processor GUI lets you work with the library without writing code. You can open or drag and drop several uncompressed 24-bit BMP images, preview the originals, and select which transformations to apply: horizontal flip, vertical flip, blur, derivative X and derivative Y. The transformations run in the order shown in the window, and you choose the output folder and whether the results are saved as RGB or grayscale. Processing runs in the background so the window stays responsive, and when the batch finishes the GUI displays the **total elapsed time**. Every read, transform and write is done by the original C library.



<img width="600" alt="image" src="https://github.com/user-attachments/assets/29e56ad6-d393-4542-9ab8-54b55580ad27" />

*Figure 1. Main window of the GUI.*

<img width="600" alt="image" src="https://github.com/user-attachments/assets/fac5483d-3b76-49e0-8378-0b9d4fda2468" />

*Figure 2. Main window of the GUI. Images added and ready for transformations*

<img width="600" alt="image" src="https://github.com/user-attachments/assets/c82d6a7e-a799-46c6-9683-13011558184b" />

*Figure 3. Main window of the GUI. Transformations completed, total elapsed time is shown.*

## Technologies

| Item | Value |
|---|---|
| Language | C++17 |
| Framework | Qt 6.8.3 Widgets |
| Bridge to the library | `ImageProcessor` (C++ class that calls the C functions) |
| Parallelism | Qt background thread + OpenMP |


## Output files

- Results are saved as BMP files in the folder you choose.
- Filenames are made unique, so existing files are **not overwritten**. A "_x" is added.

## Limitations

- Input must be uncompressed 24-bit BMP (the library's reading limit).