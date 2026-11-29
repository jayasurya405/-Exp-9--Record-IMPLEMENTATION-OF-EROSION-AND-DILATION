# Exp-9-IMPLEMENTATION-OF-EROSION-AND-DILATION

## Name: JAYA SURYA R

## Reg No: 212225230114

## Aim

To implement erosion and dilation operations on an image using OpenCV and Python for performing basic morphological image processing.

## Software Required

- Anaconda - Python 3.7
- OpenCV
- NumPy
- Matplotlib

## Algorithm

Step 1 Import all the necessary modules for the program.

Step 2 Create a blank image using NumPy.

Step 3 Add text to the image using the `cv2.putText()` function.

Step 4 Create a 3 × 3 kernel using NumPy.

Step 5 Apply the erosion operation using `cv2.erode()` to shrink the foreground regions of the image.

Step 6 Apply the dilation operation using `cv2.dilate()` to expand the foreground regions of the image.

Step 7 Display the input image, eroded image, and dilated image using Matplotlib.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Import necessary modules

# Step 2: Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Step 3: Add text on the image
font = cv2.FONT_HERSHEY_SIMPLEX

cv2.putText(
    image,
    'Elakya L',
    (100, 250),
    font,
    1,
    (255, 255, 255),
    2,
    cv2.LINE_AA
)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image with Text")
plt.axis('off')

# Step 4: Create a 3x3 kernel
kernel = np.ones((3, 3), np.uint8)

# Step 5: Apply erosion
eroded_image = cv2.erode(
    image,
    kernel,
    iterations=1
)

# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))
plt.title("Eroded Image")
plt.axis('off')

# Step 6: Apply dilation
dilated_image = cv2.dilate(
    image,
    kernel,
    iterations=1
)

# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))
plt.title("Dilated Image")
plt.axis('off')
```

## Output

**Input Image with Text**

<img width="377" height="412" alt="image" src="https://github.com/user-attachments/assets/d05fae67-57c1-40cd-a4f9-0fb17e05999b" />

**Eroded Image**

<img width="391" height="406" alt="image" src="https://github.com/user-attachments/assets/4d402d02-d3b8-4e48-a0a2-478541f3fd9e" />

**Dilated Image**

<img width="407" height="428" alt="image" src="https://github.com/user-attachments/assets/2a77983e-4abd-4776-b98f-c38a9797ae8c" />

## Result

Thus, the erosion and dilation operations were implemented successfully using OpenCV and Python. The input, eroded, and dilated images were displayed successfully.
