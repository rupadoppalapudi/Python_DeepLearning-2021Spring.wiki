## Name: Rupa Sri Doppalapudi
## DeepLearning_Lesson 6: Autoencoders
### Lesson Overview:
In this lesson, we are going to discuss types and applications of Autoencoder. 

### Programming elements:
1. Basics of Autoencoders
2. Role of Autoencoders in unsupervised learning
3. Types of Autoencoders 
4. Use case: Simple autoencoder-Reconstructing the existing image, which will contain most important features of the image 
5. Use case: Stacked autoencoder

Source Code:
https://umkc.box.com/s/l8ur55nwzrcs8ligh6fqm5yfmg0ea7ov 

### Video Recording:
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=c642af9d-905f-4586-bf09-ad1b002f2b46

### In Class Programming (ICP):

The output of the given source code before adding hidden layer is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_0_1.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_0_2.png)

### Task_1:
### 1. Add one more hidden layer to autoencoder

### Source code and Output:

We have added one more hidden layer in the given source code of Autoencoder. Autoencoder acts as mirror and consists of equal number of neutrons on both encoding and decoding side. Hence one more hidden layer of Autoencoder implies adding of 2 layers (one layer to encoding and one layer to decoding).

The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_1_1.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_1_2.png)

### Task_2:
### 2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

### Source code and Output:
We have plotted the input data and the reconstructed version of the image using the Matplotlib.

The visualization of the input data is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_2_1.png)

The visualization of the reconstructed version of the image is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_2_2.png)

### Task_3:
### 3. Repeat the question 2 on the denoisening autoencoder

### Source code and Output:
For this task, we have implemented the same for the Denoising Auto encoder by introducing a noise of 0.5 to the input data. The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_3_1.png)

Plotted the input data before applying noise and also noisy version of input data as shown below, 

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_3_2.png)

Prediction is done on the test data. Plotted the input image after applying noise and also the reconstructed version of data as shown below, 

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_3_3.png)

### Task_4:
### 4. plot loss and accuracy using the history object

### Source code and Output:

Using the history object, we have plotted the loss and accuracy curves for autoencoder.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_4.png)

### Bonus Question:

### Source code and Output:
Visualization of the compressed version of the input data in the middle layer is obtained as shown below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP6/Documentation/code_bonus.png)

### Conclusion:

Learned about types and applications of Autoencoder. Autoencoder acts as mirror and consists of equal number of neutrons on both encoding and decoding side.



