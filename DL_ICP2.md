## Name: Rupa Sri Doppalapudi
## DeepLearning_Lesson2: Basics in Keras
### Lesson Overview:
In this lesson, we are going to discuss Neural Network, Backpropagation, Activation Function, Linear Regression, Cost/Loss Functions, Gradient Descent (Optimization Algorithm) and Learning Rate.

### Video Recording:
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=bc3cd9b7-4c09-4c65-9551-acf1000f183d

### In Class Programming (ICP):

### Task_1:
### 1. Plot the loss and accuracy for both training data and validation data using the history object in the source code.

### Source code:

First, the model is evaluated. Then for both training and validation data, we have plotted loss and accuracy graphs using the history object.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP2/Screenshots/code_1_1.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP2/Screenshots/code_1_2.png)

### Output:

The loss curves for training and validation data are plotted with epoch as xlabel and loss as ylabel as shwon below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP2/Screenshots/output_1_1.png)

From the above graph, it is observed that the loss is 12.43% for the model implemented.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP2/Screenshots/output_1_2.png)

From the above graph of accuracy score for training and validation data, it is observed that the accuracy is 96.42% for the model implemented.

### Task_2:
### 2. Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image.

### Source code:

Fetched one of the images in the test data. Plotted image from test data and predicted the digit using model.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP2/Screenshots/code_2.png)

### Output:

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP2/Screenshots/output_2.png)

It can be observed that the predicted single image and plotted image in the test data is determined as 5.

### Task_3:
### 3. We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens.

### Source code:

Added few more hidden layers and changed the activation to tanh, sigmoid and see what happens. Calculated accuracy and loss of the model.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP2/Screenshots/code_3.png)

### Output:

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP2/Screenshots/output_3.png)

By changing the number of hidden layers and the activation to tanh and sigmoid, it is observed that the accuracy is increased from 96.42% to 97.28%.

### Task_4:
### 4. Run the same code without scaling the images and check the performance.

### Source code:

Model implemented with skipping the scaling operation of the images part and evaluated the model.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP2/Screenshots/code_4.png)

### Output:

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP2/Screenshots/output_4.png)

By removing the scaling operation and evaluating the model, the accuracy is slightly dropped to 97.06% from 97.28%.

### Conclusion:
It is observed that the maximum accuracy is achieved by scaling the images. Also, the accuracy is improved by adding more hidden layers and changing the activation to tanh and sigmoid.