## Name: Rupa Sri Doppalapudi
## DeepLearning_Lesson3: Word Embedding
### Lesson Overview:
In this lesson, we are going to discuss types of ANNs and Recurrent Neural Network.

### Use Case Description:
1. Sentiment Analysis on the imdb dataset

### Video Recording:


### In Class Programming (ICP):

### Task_1:
### 1. In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

### Source code:

Three mistake which stop the code to get run successfully are,

The input dimension ( input_dim ) value is missing. As we have 2000 number words, the input_dim is given as 2000.

The output neurons should be 3 because there are three values in the target column of the dataset.

The activation function should be Softmax as it works better for the Multiclass classification rather than Sigmoid.

### Output:

### Task_2:
### 2. Add embedding layer to the model, did you experience any improvement?

### Source code:
We applied the one embedding layer and observed the Loss and Accuracy values. The Loss value decreased from 1.06 to 1.01 and Accuracy value dropped from 0.51 to 0.48.

### Output:

### Task_3:
### 3. Apply the code on 20_newsgroup data set we worked in the previous classes
from sklearn.datasets import fetch_20newsgroups
newsgroups_train = fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)

### Source code:
We applied the same process for the News group dataset and calculated the Accuracy and Loss values.

We have applied the code on the News group dataset and calculated the Accuracy and Loss values.

### Output:

## Bonus question

We have plotted the loss and accuracy using history object

### Task_1:
### 1. Plot the loss and accuracy using history object

### Source code:

### Output:

### Task_2:
2. Predict over one sample of data and check what will be the prediction for that

### Source code:

### Output:



