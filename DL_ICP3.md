## Name: Rupa Sri Doppalapudi
## DeepLearning_Lesson3: Word Embedding
### Lesson Overview:
In this lesson, we are going to discuss types of ANNs and Recurrent Neural Network.

### Use Case Description:
1. Sentiment Analysis on the imdb dataset

### Video Recording:
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6c82e8e7-8043-4414-9c15-ad06004a8ad3

### In Class Programming (ICP):

### Task_1:
### 1. In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

### Source code:

Three mistakes which stop the code to get run successfully are,

1. The input dimension ( input_dim ) value is missing. As we have 2000 number words, the input_dim is given as 2000.

2. The output neurons should be 3 because there are three values in the target column of the dataset.

3. The activation function should be Softmax as it works better for the Multiclass classification rather than Sigmoid.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/code_1_1.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/code_1_2.png)

### Output:

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_1_1.PNG)

The loss and accuracy values are obtained as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_1_2.png)

### Task_2:
### 2. Add embedding layer to the model, did you experience any improvement?

### Source code:
We applied the code by adding embedding layer to the model and observed the loss and accuracy values.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/code_1_4.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/code_1_5.png)

### Output:

 It can be observed that the loss value is decreased from 1.06 to 1.01 and accuracy value is dropped from 0.51 to 0.48.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_2_1.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_2_2.png)

### Task_3:

### 3. Apply the code on 20_newsgroup data set we worked in the previous classes
from sklearn.datasets import fetch_20newsgroups
newsgroups_train = fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)

### Source code:

We have applied the code on the News group dataset and calculated the accuracy and loss values.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/code_3_1.png)

### Output:

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_3_1.png)

## Bonus question

1. Plot the loss and accuracy using history object
2. Predict over one sample of data and check what will be the prediction for that

### Source Code:

We have plotted the loss and accuracy curves using history object and predicted over one sample of data and observed the prediction values.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/code_1_3.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/code_3_b1.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/code_3_b2.png)

### Output:

The loss and accuracy plot is as shown below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_1.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_1_b1.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_1_b2.png)

The loss and accuracy plot after adding the embedding layer to the model is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_2_b1.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_2_b2.png)

Prediction over one sample of data is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_2_b3.png)

The loss and accuracy plot after applying the code on 20_newsgroup data set is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_3_2.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP3/Documentation/output_3_3.png)






