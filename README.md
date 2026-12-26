# Principal Component Analysis of RGB Images

How much of the variation in a photograph’s colors can be described by a single direction in RGB space? This Linear Algebra course project explores that question by treating each pixel as an observation with three variables: red, green, and blue. The Python script uses NumPy to examine how the channels vary together and Pillow to save a visualization of the pixels in the computed eigenvector basis.

| Input photograph | Included output |
| --- | --- |
| ![Original coffee photograph](coffee.jpg) | ![Three-channel visualization of the transformed pixel values](result.png) |
| `coffee.jpg` · 4032 × 3024 pixels | `result.png` · 2000 × 2000 pixels |

## Run the project

From the directory containing `finalProject.py` and `coffee.jpg`, install the two dependencies and run the script with Python 3.

```bash
python3 -m pip install numpy Pillow
python3 finalProject.py
```

The script reads `coffee.jpg`, prints the intermediate calculations to the terminal, writes `result.png` in the current directory, and attempts to open it in an image viewer. Each run overwrites the existing output. To try another photograph, change the filename in `Image.open("coffee.jpg")` and use an RGB image. The `pixel` setting near the top controls both dimensions of the resized image. A smaller value speeds up the per-pixel loops.

## How the analysis works

1. **Build the data matrix.** Resize the photograph to 2000 × 2000 pixels and flatten it into four million rows. Each row holds one pixel’s RGB values. The script also reads the original photograph’s EXIF tags.
2. **Examine channel variation.** Calculate the mean of each channel, subtract the means, and form a 3 × 3 covariance matrix. Its diagonal entries represent individual channel variances. Its off-diagonal entries describe how pairs of channels vary together.
3. **Analyze the eigenvalues.** Print the eigenvalues of the computed matrix and each eigenvalue’s percentage of their sum. In standard PCA, the largest eigenvalue identifies the direction of greatest variance. The script prints the values in the order NumPy returns them.
4. **Visualize the transformed pixels.** Express each pixel in the computed eigenvector basis, store its three coordinates as the output image’s red, green, and blue values, and save the result. All three coordinates are retained, so the output illustrates a change of basis rather than image compression.

## Interpreting the results

The original implementation centers the pixels in an unsigned 8-bit array. Subtracting the means in place loses fractional and negative values, and the subsequent integer matrix multiplication can overflow. These effects can distort the covariance matrix, eigenvalues, and reported variance percentages. For quantitative PCA, the pixel matrix should be converted to floating point **before** centering and multiplication.

The final visualization also casts the transformed coordinates directly to unsigned 8-bit color values. Its colors therefore depend on that conversion as well as the change of basis. For a visualization that preserves relative component magnitudes within each channel, each component can be scaled to the display range before saving.
