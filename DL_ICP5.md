## Name: Rupa Sri Doppalapudi
## DeepLearning_Lesson5: LSTM
### Lesson Overview:
In this lesson, we are going to discuss types of ANNs and Recurrent Neural Network.

### Use Case Description:
1. Sentiment Analysis on the Twitter dataset

### Programming elements:
1. Basics of LSTM
2. Types of RNN 
3. Use case: Sentiment Analysis on the Twitter data set

### Source Code:
https://umkc.box.com/s/xrxrv8un2xen18yb1p9nq2xw70tm849g 

### Video Recording:
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=8b2a919b-2048-486f-b337-ad13017b1ba3

### In Class Programming (ICP):

In this ICP, we have worked on Sentiment analysis of twitter data and the spam detection using the Long short-term memory (LSTM).

### Task_1:
1. Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

### Source code and Output:
For this use case we saved the model and used the saved model to predict the sentiment value of the given text data. The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP5/Documentation/1_1_code.png)

We have performed few preprocessing functions on the input text like tokenization, padding and predicted the text data by using the saved model.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP5/Documentation/1_2_code.png)

### Task_2:
2. Apply GridSearchCV on the source code provided in the class

### Source code and Output:

We applied the GridSearchCV on the model with hyper parameters as batch size of 10, 20, 40 and the epochs as 1,2 and estimated the best score by fitting the model. The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP5/Documentation/2_1_code.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP5/Documentation/2_2_code.png)

The best score achieved is 0.682556 by using the parameters batch_size: 40, epochs: 2

### Task_3:
3. Apply the code on spam data set available in the source code (text classification on the spam.csv data set)

### Source code and Output:
We applied the same source code on the Spam Dataset by processing the feature and target columns of the data and evaluated the model. The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP5/Documentation/3_1_code.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP5/Documentation/3_2_code.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/DL_ICP5/Documentation/3_3_code.png)

The accuracy of the model is obtained as 97.44%.

### Conclusion:
Learned about types of ANNs and Recurrent Neural Network. Implemented Sentiment analysis of twitter data and the spam detection using the Long short-term memory (LSTM).