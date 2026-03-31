# Image Enhancement and Restoration using Histogram Processing

## 📌 Overview

This project improves the quality of low-contrast and noisy images using classical computer vision techniques.

## Problem Statement

Low-quality images (such as CCTV or mobile images) often suffer from poor contrast and noise, making them difficult to analyze.

## Techniques Used

* Histogram Equalization
* CLAHE (Adaptive Histogram Equalization in LAB color space)
* Image Denoising (Non-Local Means)
* Image Sharpening

## Approach

1. Convert image to LAB color space
2. Apply CLAHE on luminance channel
3. Perform denoising to remove noise
4. Apply sharpening filter for edge enhancement

## 📊 Results

* Improved contrast and brightness
* Reduced noise
* Enhanced edges and clarity

### Original
![Original](input.jpg)

### CLAHE
![CLAHE](clahe.jpg)

### Denoised
![Denoised](denoised.jpg)

### Sharpened
![Sharpened](sharpened.jpg)

## ▶️ How to Run

1. Install dependencies:
   pip install opencv-python matplotlib numpy

2. Place input image in folder

3. Run:
   python main.py

## 📌 Conclusion

The method enhances image quality effectively using simple and computationally efficient techniques.

## Author

*Tanvi Sudhir Lalsare
*Lavanya Kataria
