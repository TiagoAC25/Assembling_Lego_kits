# LEGO Kit Assembly – Computer Vision Project

This project focuses on the **automatic detection, classification, and assembly verification of LEGO-like bricks** using **computer vision techniques**.  
It was fully developed and executed in **Google Colab**, using **OpenCV**, **NumPy**, and **Matplotlib** for image processing, segmentation, and visualization.

---

## Overview

The goal of this project is to build a complete pipeline that detects LEGO bricks from camera images, identifies their **color** and **size**, and verifies if a given LEGO kit is correctly assembled.  
The project combines **camera calibration**, **color-based segmentation**, **geometric analysis**, and **kit validation** into a single workflow.

---

## Main Stages of the Notebook

### 1. **Camera Calibration**
The first part of the notebook performs camera calibration using chessboard images.  
This step computes intrinsic and distortion parameters, allowing undistortion of all following frames to ensure geometric accuracy.  
Calibration is achieved using OpenCV functions such as `cv2.findChessboardCorners()` and `cv2.calibrateCamera()`.

### 2. **Color Segmentation**
After calibration, the notebook applies color segmentation to detect bricks inside a Region of Interest (ROI).  
The ROI is converted to the **HSV color space**, and predefined hue ranges are used to detect **blue**, **green**, **yellow**, and **red** bricks.  
All valid contours are filled in a segmentation mask, counted, and stored along with their centroid and area.

### 3. **Background Removal**
Before white brick detection, the system removes the background using the function `get_foreground_mask(roi_bgr, bg_roi_bgr, diff_thresh=...)`.  
This function compares the current ROI with a background image (same view without bricks) and produces a binary mask where 255 = bricks and 0 = background.  
The cleaned ROI is then used for white detection.

### 4. **White Brick Detection (LAB + CLAHE + Relief)**
White bricks are challenging due to low color saturation.  
The ROI (with background and colored areas removed) is converted to the **LAB color space**.  
Contrast is enhanced using **CLAHE**, and a “relief” map is computed (`L_eq - blurred L`) to highlight local brightness variations.  
Adaptive percentile thresholds isolate bright and structured areas, which are further filtered by **area, aspect ratio, and extent** to keep only brick-like shapes.

### 5. **Size Detection**
Each detected brick contour is analyzed geometrically to estimate its **dimensions**.  
Bounding boxes are fitted to contours using `cv2.boundingRect()` or `cv2.minAreaRect()`.  
The relative width and height are used to infer the **size category** of each brick (e.g., 1x1, 2x2, 2x4).  
This allows the system not only to count colors but also to distinguish between different LEGO brick types.

### 6. **Kit Assembly Validation**
The notebook includes a comparison module that checks if all required bricks (based on color and size) are present in the detected scene.  
If all expected bricks are found, the system classifies the kit as **correctly assembled**; otherwise, it highlights missing or misplaced elements.

### 7. **Visualization**
The notebook displays multiple visual outputs for analysis and debugging:
- The original and undistorted camera images;
- Color segmentation masks and cleaned ROIs;
- LAB channels, relief maps, and white detection masks;
- Final segmentation overlays with contours and labels.

---

## ⚙️ Technologies Used

- **Python 3.10**
- **Google Colab**
- **OpenCV (cv2)**
- **NumPy**
- **Matplotlib**

.
├── data/
│   ├── Calibration/        # Chessboard images for camera calibration
│   ├── LEGO/               # Test images containing LEGO kits
│   └── background.jpg      # Background reference image (no bricks)
├── Assignemnt_1_Assembling_Lego_kits.ipynb   # Main Google Colab notebook
├── calibration.py          # Camera calibration functions
├── segmentation.py         # Color and white brick detection logic
└── README.md               # Project documentation (this file)
