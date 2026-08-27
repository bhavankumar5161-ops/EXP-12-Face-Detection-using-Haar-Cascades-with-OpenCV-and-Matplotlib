# EXP-12-Face-Detection-using-Haar-Cascades-with-OpenCV-and-Matplotlib
## Aim:

To write a Python program using OpenCV to perform the following image manipulations:
i) Extract ROI from an image.
ii) Perform face detection using Haar Cascades in static images.
iii) Perform eye detection in images.
iv) Perform face detection with label in real-time video from webcam.

## Software Required:
Anaconda - Python 3.7 or above
OpenCV library (opencv-python)
Matplotlib library (matplotlib)
Jupyter Notebook or any Python IDE (e.g., VS Code, PyCharm)


# Algorithm:
# I) Load and Display Images:

Step 1: Import necessary packages: numpy, cv2, matplotlib.pyplot
Step 2: Load grayscale images using cv2.imread() with flag 0
Step 3: Display images using plt.imshow() with cmap='gray'
II) Load Haar Cascade Classifiers
Step 1: Load face and eye cascade XML files


# III) Perform Face Detection in Images:
Step 1: Define a function detect_face() that copies the input image
Step 2: Use face_cascade.detectMultiScale() to detect faces
Step 3: Draw white rectangles around detected faces with thickness 10
Step 4: Return the processed image with rectangles


# IV) Perform Eye Detection in Images:
Step 1: Define a function detect_eyes() that copies the input image
Step 2: Use eye_cascade.detectMultiScale() to detect eyes
Step 3: Draw white rectangles around detected eyes with thickness 10
Step 4: Return the processed image with rectangles

# V) Display Detection Results on Images:
Step 1: Call detect_face() or detect_eyes() on loaded images
Step 2: Use plt.imshow() with cmap='gray' to display images with detected regions highlighted
VI) Perform Face Detection on Real-Time Webcam Video
Step 1: Capture video from webcam using cv2.VideoCapture(0)
Step 2: Loop to continuously read frames from webcam
Step 3: Apply detect_face() function on each frame
Step 4: Display the video frame with rectangles around detected faces
Step 5: Exit loop and close windows when ESC key (key code 27) is pressed
Step 6: Release video capture and destroy all OpenCV windows



# PROGRAM:

```
import numpy as np
import cv2 
import matplotlib.pyplot as plt
%matplotlib inline

model = cv2.imread('WhatsApp Image 2024-01-09 at 21.26.03_7aea8f7c.jpg',0)
withglass = cv2.imread('WITHGLASS.png',0)
group = cv2.imread('GROUP.png',0)

plt.imshow(model,cmap='gray')
plt.show()

```
<img width="439" height="522" alt="447239260-c7f6042d-c98d-4056-ba7e-38aac8d7314f" src="https://github.com/user-attachments/assets/2fe624b9-4490-41be-b1c2-60382bc1b223" />

```
plt.imshow(withglass,cmap='gray')
plt.show()
```
<img width="572" height="527" alt="447239284-3aa98977-330b-4ca6-92c1-99af2fc1ec9b" src="https://github.com/user-attachments/assets/17b80d52-df15-44e8-b626-44427ab199a5" />

```
plt.imshow(group,cmap='gray')
plt.show()
```
<img width="459" height="524" alt="447239295-ab402a02-24c3-4ec7-adbb-8694da8508ca" src="https://github.com/user-attachments/assets/f7fe664d-c21a-4f17-ae88-9b08c9c19a43" />




```
face_cascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
def detect_face(img):
    
  
    face_img = img.copy()
  
    face_rects = face_cascade.detectMultiScale(face_img) 
    
    for (x,y,w,h) in face_
rects: 
        cv2.rectangle(face_img, (x,y), (x+w,y+h), (255,255,255), 2) 
        
    return face_img
result = detect_face(withglass)


plt.imshow(result,cmap='gray')
plt.show()
```

<img width="594" height="531" alt="447239312-1049fd74-9282-4388-a0e8-023cb8232027" src="https://github.com/user-attachments/assets/b0741003-ad95-426b-8589-a348c10b1d55" />





```
result = detect_face(group)
plt.imshow(result,cmap='gray')
plt.show()
```

<img width="486" height="534" alt="447239325-9dc0c5e6-fdf7-42e2-bdd5-9fd945d39192" src="https://github.com/user-attachments/assets/42c715ea-2434-4139-b6b6-d19bf3eceef0" />





```


def detect_face(img):
    
  
    face_img = img.copy()
  
    face_rects = face_cascade.detectMultiScale(face_img) 
    
    for (x,y,w,h) in face_rects: 
        cv2.rectangle(face_img, (x,y), (x+w,y+h), (255,255,255), 4) 
        
    return face_img
    

# Doesn't detect the side face.
result = detect_face(group)
plt.imshow(result,cmap='gray')
plt.show()
```


<img width="500" height="529" alt="447239348-8958f731-b375-495b-82c5-b9ce4ac596de" src="https://github.com/user-attachments/assets/654e28ea-76db-4562-9fee-82bbf04a1922" />




```

eye_cascade = cv2.CascadeClassifier('haarcascade_eye.xml')


def detect_eyes(img):
    
    face_img = img.copy()
  
    eyes = eye_cascade.detectMultiScale(face_img) 
    
    
    for (x,y,w,h) in eyes: 
        cv2.rectangle(face_img, (x,y), (x+w,y+h), (255,255,255), 4) 
        
    return face_img
    

result = detect_eyes(model)
plt.imshow(result,cmap='gray')
plt.show()
```




eyes = eye_cascade.detectMultiScale(withglass)
# White around the pupils is not distinct enough to detect Denis' eyes here!
result = detect_eyes(withglass)
plt.imshow(result,cmap='gray')
plt.show()



<img width="572" height="525" alt="447239367-6a4e1002-249a-4838-8e01-0dc224fa1628" src="https://github.com/user-attachments/assets/2f5318fc-c1b4-4d7b-b87b-5dcc40e646c6" />





```
cap = cv2.VideoCapture(0)

# Set up matplotlib
plt.ion()
fig, ax = plt.subplots()

ret, frame = cap.read(0)
frame = detect_face(frame)
im = ax.imshow(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
plt.title('Video Face Detection')

while True:
    ret, frame = cap.read(0)

    frame = detect_face(frame)

    # Update matplotlib image
    im.set_data(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
    plt.pause(0.10)

   

cap.release()
plt.close()
```



<img width="739" height="544" alt="447239379-bc26050b-d55e-49c5-8711-4f052285d405" src="https://github.com/user-attachments/assets/16ff2203-034f-4385-90a6-2875f52c20f7" />




# Result:
Hence the program is completed successfully.
