# Lane Detection Using Hough Transform

## Aim

To implement lane detection using Hough Transform in OpenCV by applying image processing techniques such as grayscale conversion, thresholding, edge detection, region of interest masking, Gaussian blur, and Hough Line Transform.

---

## Objective

The objective of this experiment is to detect road lane lines from an input image using OpenCV and visualize the detected lanes before and after extrapolation.

---

## Software Used

- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- Jupyter Notebook / VS Code

---

## Theory

Lane detection is an important application in computer vision and autonomous driving systems. It helps identify road boundaries and lane markings using image processing algorithms.

The Hough Transform is commonly used to detect straight lines in edge-detected images. By combining edge detection and Hough Transform, lane lines can be extracted and highlighted effectively.

---

## Concepts Used

The following image processing operations are used in this experiment:

- Image reading
- Grayscale conversion
- Thresholding
- Region of Interest (ROI)
- Edge detection using Canny algorithm
- Gaussian smoothing
- Hough Line Transform
- Line extrapolation

---

## Algorithm

### Step 1
Import the required libraries such as OpenCV, NumPy, and Matplotlib.

### Step 2
Read the input lane image using OpenCV.

### Step 3
Convert the input image into grayscale format.

### Step 4
Display the original and grayscale images.

### Step 5
Apply binary thresholding to the grayscale image.

### Step 6
Create a Region of Interest (ROI) mask to isolate the road region.

### Step 7
Apply Canny Edge Detection to identify lane edges.

### Step 8
Apply Gaussian Blur to smooth the detected edges.

### Step 9
Apply Hough Line Transform to detect straight lane lines.

### Step 10
Separate left and right lane lines based on slope direction.

### Step 11
Extrapolate the lane lines to create continuous lane boundaries.

### Step 12
Display the final lane detection output before and after extrapolation.

---

## OpenCV Functions Used

| Function | Purpose |
|---|---|
| `cv2.imread()` | Read image |
| `cv2.cvtColor()` | Convert color space |
| `cv2.threshold()` | Apply thresholding |
| `cv2.Canny()` | Edge detection |
| `cv2.GaussianBlur()` | Smooth image |
| `cv2.fillPoly()` | Create polygon mask |
| `cv2.bitwise_and()` | Apply ROI masking |
| `cv2.HoughLinesP()` | Detect lines |
| `cv2.line()` | Draw lane lines |

---

## Expected Output

The program produces the following outputs:

- Original image
- Grayscale image
- Thresholded image
- ROI masked image
- Edge detected image
- Blurred edge image
- Hough transformed lines
- Lane detection before extrapolation
- Lane detection after extrapolation

---

## Applications

- Autonomous vehicles
- Driver assistance systems
- Traffic monitoring systems
- Road safety systems
- Self-driving car technology

---

## Result

Thus, lane detection using Hough Transform is successfully implemented using OpenCV. The lane lines are effectively detected and extrapolated using image processing techniques.

---

## Developed By

**Name:**  THIRUMALAI K

**Register Number:** 212224240176