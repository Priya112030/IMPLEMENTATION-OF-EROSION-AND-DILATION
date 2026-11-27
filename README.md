# Implementation of Erosion and Dilation Using OpenCV
### NAME : PRIYA B
### REG NO : 212224230208

## Aim
To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

The program performs the following operations:

 Image Erosion
 
 Image Dilation
 
## Software Used

Anaconda – Python 3.7

Jupyter Notebook / VS Code

OpenCV (cv2)

NumPy

Matplotlib

## Algorithm

Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2:
Create a blank image using NumPy.

Step 3:
Insert text onto the image using OpenCV's text drawing function.

Step 4:
Display the original image.

Step 5:
Create a structuring element (kernel) of suitable size.

Step 6: Image Erosion

 Apply the erosion operation using the created kernel.
 
 Remove pixels from the boundaries of foreground objects.
 
 Display the eroded image.
 
Step 7: Image Dilation

 Apply the dilation operation using the same kernel.
 
 Add pixels to the boundaries of foreground objects.
 
 Display the dilated image.
 
Step 8:Compare the original, eroded, and dilated images.

## Program
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'PRIYA B(212224230208)', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)

# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('off')

# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)

# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('off')
```
## Output

<img width="368" height="708" alt="image" src="https://github.com/user-attachments/assets/51df216b-cc32-494d-8fff-b866b29adb0e" />

<img width="327" height="342" alt="image" src="https://github.com/user-attachments/assets/36bca012-9ced-47db-8cc6-e8592b18e954" />

<img width="341" height="341" alt="image" src="https://github.com/user-attachments/assets/a16114a8-bf8b-4590-84ac-15d21659d62d" />

<img width="345" height="342" alt="image" src="https://github.com/user-attachments/assets/8556d152-a8a9-4205-aeef-778d4e7393ea" />

## Result
Thus, the morphological operations Erosion and Dilation are successfully implemented using OpenCV.
