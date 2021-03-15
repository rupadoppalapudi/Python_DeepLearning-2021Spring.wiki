## Name: Rupa Sri Doppalapudi
## DeepLearning_Lesson1: Basics in Keras
### Lesson Overview:
In this lesson, we are going to have an introduction to Deep Learning programming on Keras. Before to that, we will introduce some of the applications of the Deep Learning in the area of vision and NLP.

### Programming elements:
Keras Basics

### Video Recording:
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=d16fa80d-9d21-434c-bde1-acea00308e44

### In Class Programming (ICP):

### Task_1:
### 1. Use the use case in the class:
a. Add more Dense layers to the existing code and check how the accuracy changes.
sc = StandardScaler()

### Source code:

In this task, we have added few more hidden layers to the given source code.
Then, the accuracy changes are observed by evaluating the model using summary() and evaluate() methods as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP1/Screenshots/1_code.png)

### Output:

The output of the given code(basicOP.py) is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP1/Screenshots/1_1output.png)

The output after adding more hidden layer is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP1/Screenshots/1_2output.png)

From the above output images, it can be observed that the accuracy score is improved from 0.6771 to 0.7292 by adding few more hidden layers. 

### Task_2:
### 2. Change the data source to Breast Cancer dataset * available in the source code folder and make required changes. Report accuracy of the model.

### Source code:

Loaded the Breast Cancer dataset and performed the label encoding on the target value and trained the model as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP1/Screenshots/2_code.png)

Then, we have implemented the model using the Breast Cancer dataset to predict the diagnosis category either M or B.
Finally, the accuracy changes are observed by evaluating the model using summary() and evaluate() methods as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP1/Screenshots/2_1output.png)

### Output: 

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP1/Screenshots/2_2output.png)

From the above image, it can be observed that the accuracy score is obtained as 0.8811 for the Breast Cancer dataset.

### Task_3:
### 3. Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below). 
from sklearn.preprocessing 
import StandardScaler

### Source code:
The source code is as mentioned below,

For task3, we have implemented the Normalization of data using the StandardScaler and trained the model and observed the accuracy changes.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP1/Screenshots/3_1code.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP1/Screenshots/3_2code.png)

### Output:
The output is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP1/Screenshots/3_output.png)

There is an increase in accuracy score from 0. 8811 to 0.9580 .

### Conclusion:

Explored the basics of Deep Learning Programming and implemented the programming on Keras and Tensorflow. 