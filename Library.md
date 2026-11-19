How the library works and what each function does. Defined in `include/image.h` and implemented in `src/image.c`.

## Overview

The library loads a BMP file into memory, transforms it and saves it back.

```
bmp_read → image_flip_* / image_blur / image_der* → bmp_write → image_free
```

All functions return **`1` on success and `0` on failure**.

## Data types

```c
typedef enum { IMAGE_RGB, IMAGE_GRAYSCALE } ImageFormat;

typedef struct {
    long width;
    long height;
    ImageFormat channels;   // the format (RGB or grayscale), not a number
    unsigned char* data;    // pixel buffer
} Image;
```

| Field | Meaning |
|---|---|
| `width`, `height` | Size in pixels |
| `channels` | `IMAGE_RGB` (3 bytes per pixel) or `IMAGE_GRAYSCALE` (1 byte per pixel) |
| `data` | Rows stored one after another, pixels in R, G, B order, bottom row first |

Pixel position: `data[(y * width + x) * channels_per_pixel]`.

## Functions

| Function | Description |
|---|---|
| `int bmp_read(Image* image, const char* inputPath)` | Loads a BMP file into `image` |
| `int bmp_write(Image* image, const char* outputPath)` | Saves `image` as a BMP file |
| `int image_flip_horizontal(Image* image, ImageFormat format)` | Mirrors left to right |
| `int image_flip_vertical(Image* image, ImageFormat format)` | Mirrors top to bottom |
| `int image_blur(Image* image, ImageFormat format, int kernel_size)` | Applies a box blur |
| `int image_derX(Image* image, ImageFormat format)` | Horizontal difference (edges along X) |
| `int image_derY(Image* image, ImageFormat format)` | Vertical difference (edges along Y) |
| `int image_free(Image* image)` | Releases the pixel buffer |

### `bmp_read`
- Accepts **24-bit, uncompressed** BMP files only. The result is always `IMAGE_RGB`.
- Prints header information to the console.
- Reads the file one row at a time. A missing padding at the end of the last row is tolerated.

#### Memory allocation

`bmp_read` reserves the pixel buffer with `malloc`, based on the image size read from the file header:

```c
size_t pixel_size = width * height * 3;   // 3 bytes per pixel (R, G, B)
unsigned char* data = malloc(pixel_size);
```

| Step | |
|---|---|
| 1 | The size is calculated: width × height × 3 bytes. Row padding from the BMP file is **not** stored in memory. |
| 2 | `malloc` reserves that many bytes. The memory is **not** cleared, so it is filled completely while reading. |
| 3 | If `malloc` returns `NULL`, the function prints `Cannot allocate image`, closes the file and returns `0`. |
| 4 | If reading fails later (for example `Unexpected end of BMP`), the buffer is freed before returning `0`. |
| 5 | Only when everything succeeds is the buffer assigned to `image->data`. |

**What this basically means:**
- On failure, the `Image` is left untouched and nothing needs to be freed.
- On success, you own the buffer and must release it with `image_free`.
- The function does not free an existing `image->data`. Call `image_free` first if you reuse an `Image`, or the old buffer leaks.
- Very large images may fail to load if memory is insufficient.

### `bmp_write`
- `IMAGE_RGB` is saved as a 24-bit BMP.
- `IMAGE_GRAYSCALE` is saved as an 8-bit BMP with a grayscale palette.
- Writes one row at a time, adding the padding BMP requires.
- Returns `0` if the file would be larger than 2 GB.

### `image_flip_horizontal` and `image_flip_vertical`
- The `format` argument is the **output** format. Pass the image's current format to keep it, or the other one to convert.

| Conversion | Result |
|---|---|
| RGB → grayscale | Weighted sum: 0.21 R + 0.72 G + 0.07 B |
| Grayscale → RGB | The gray value is copied to R, G and B |

### `image_blur`
- `kernel_size` must be 1 or greater, otherwise the call returns `0`.
- The window is `2 × (kernel_size / 2) + 1` pixels wide, so an even size behaves like the next odd one (4 acts like 5).
- Edge pixels are averaged using only the pixels inside the image.
- Applied as two passes, horizontal then vertical. `format` works as in the flips.

### `image_derX` and `image_derY`
- Each pixel becomes the **absolute difference** with its neighbor: the pixel to the left for `derX`, the pixel above for `derY`. Flat areas turn dark and sharp changes turn bright.
- The first column (`derX`) or the top row (`derY`) has no neighbor and becomes `0`.
- For RGB, the difference is computed per color channel. If you ask for grayscale output, the result is converted afterwards.
- `format` works as in the flips.

### `image_free`
- Frees `data` and sets it to `NULL`. Returns `0` if `image` is `NULL`.
- `width`, `height` and `channels` are left unchanged.

## Notes

- Transformations replace the image's buffer. Do not keep pointers to the old `data`.
- Calls on **different** `Image` objects can run in parallel. Calls on the same object cannot.
- `image.h` also declares `static` helper functions. They are internal and not part of the API.