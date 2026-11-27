# Detect-the-lines-using-Hough-Transform

##  Aim

To implement a basic Hough-Transform pipeline using OpenCV by completing missing code segments at specified locations.

---

## Learning Objective

* Understand each stage of image processing
* Learn how to build a complete computer vision pipeline
* Practice writing code in guided sections


##  Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

##  Developed By

* **Name:** Pragatheeshraaj D
* **Register No:** 212224230199

##  Algorithm & Explanation

---

###  Step 1: Import Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

---

###  Step 2: Read the Image

```python
image = cv2.imread('pragatheeshraaj.jpeg')
```

---

###  Step 3: Convert to Grayscale

```python
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

---

###  Step 4: Display Images

```python
# Input image and grayscale image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')
```

---

###  Step 5: Grayscale Image

```python
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
```

---

###  Step 6: Canny Edge Detector

```python
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150

# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')
plt.show()
```

---

### Step 7: Result of Hough Transform

```python
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)

# Step 6: Using a for loop, draw the lines on the original image using the detected coordinates
# The lines variable contains the endpoints of the detected lines

if lines is not None:
    for line in lines:
        line = np.array(line).flatten()
        x1, y1, x2, y2 = line

        cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)

# Display the result of Hough Transform (Image with lines)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')
```

---



---

##  Expected Output


* Original image


<img width="467" height="385" alt="image" src="https://github.com/user-attachments/assets/f00d8b20-d444-489f-b805-36c9b34fffa1" />



* Grayscale image


<img width="350" height="385" alt="image" src="https://github.com/user-attachments/assets/036c207e-acbe-4d9f-8d40-8a63d1100c16" />


 * Canny Edge Detector

<img width="417" height="377" alt="image" src="https://github.com/user-attachments/assets/7184c97d-a5ae-433f-9ce3-fefddf55425d" />


* Result of Hough Transform



<img width="292" height="387" alt="image" src="https://github.com/user-attachments/assets/95f336d8-19ca-4830-8315-b24ed88b310d" />



## Result

Thus, the Hough-Transform pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.

---
