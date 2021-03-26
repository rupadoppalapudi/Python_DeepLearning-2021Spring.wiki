
### Python and Deep Learning Project

### Project Title: Gender and Age Classification

### Team Members: 
1. Madhuri Sarode
2. Vennela Kovuru 
3. Rupa Sri Doppalapudi
4. Sai Srinivas Reddy Velugoti

### Story/Description:

This application main goal is to provide more security to access the electronic devices and providing content suggestions/ taglines based on gender, age, emotions and detection. 
The age detection feature of the application is used to restrict the people especially the children to avoid accessing the sensitive data. 
The gender detection feature of the application is used to improve the content suggestions based on the gender (Such as for shopping clothes, accessories, interests, health etc).
The expressions detection helps tagline the pictures.

### Data for the project:

1. The dataset for individual pictures are taken from the Kaggle source : https://www.kaggle.com/serkanpeldek/face-recognition-on-olivetti-dataset.

2. The dataset for group pictures are taken from Kaggle source: https://www.kaggle.com/serkanpeldek/face-detection-with-opencv

### About the project:
In this Project, we used Deep Learning to identify the gender and age of a person from a single image of a face. We  used the existing models that are alreadt trained. Predicted gender may be one of ‘Male’ and ‘Female’, and the predicted age may be one of the following ranges ['(0-3)', '(4-7)', '(8-15)', '(16-23)', '(24-33)', '(34-45)', '(46-54)', '(55-100)']

### Working screens from project:

First we are importing CV2 library from OPENCV for gender and age prediction.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/code_0.PNG)

We are using DNN Face Detector for face detection. We are using blobfromimage method from deep neural network. Function extract_face is used for face detection.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/code_1.PNG)

We are loading the gender, age and face networks into the memory.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/code_2.PNG)

Here we are passing the detected face through the network. The forward method gives us the probabilities or confidence of both the classes. Finally, gender prediction is done by taking the maximum of the two outputs 

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/code_3.PNG)

Similarly the forward method here gives us the probabilities or confidence of both the classes. And, age group is predicted by taking the maximum of the two outputs 

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/code_4.PNG)

We are using cv.putText method to render specified text string in the image

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/code_5.PNG)

Here we are displaying the output of the network on the input images and using the imshow function the output image with predicted age and gender is shown. 

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/code_6.PNG)

Output:

We see the below output here where the network is able to predict both Gender and approximate Age of the person in the image.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/o1.jpg)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/o2.jpg)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/o3.jpg)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_DL_Project/Screenshots/o4.jpg)

### Work sharing/Module sharing between teammates:

Source code changes: Vennela, Srinivas, Madhuri, Rupa Sri
Research about the story: Vennela, Srinivas
Report: Madhuri, Srinivas 
Issues and blockages: Rupa Sri

### Issues and blockages: 
1. Sometimes few images get identified with wrong age and gender.
2. Group images not getting identified.

### Any issues, blockages, plan for future work with project:
1.We are planning to identify emotions in the face for which we are taking time to find the necessary libraries and models.
2. Also, we plan to detect age and gender of different people from a video. 
3. We also will plan to identify and count the faces in a group picture.

### References:
https://learnopencv.com/age-gender-classification-using-opencv-deep-learning-c-python/
