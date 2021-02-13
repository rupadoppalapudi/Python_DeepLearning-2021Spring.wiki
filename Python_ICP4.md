## Name: Rupa Sri Doppalapudi
## Python_Lesson4: Python Programming
### Lesson Overview:
In this lesson we will introduce classification.
b. Classification algorithm
c. Scikit learn
d. Advanced concept related to machine learning algorithm like overfitting, underfitting, cross validation, evaluation for clustering methods

### Programming elements:
Classification

### Video Recording:
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=37026adc-e1d5-4489-bf6f-acce005cdbca

### In Class Programming (ICP):

### Task_1:
### 1. find the correlation between ‘survived’ (target column) and ‘sex’ column for the Titanic use case in class.
 Do you think we should keep this feature?

### Source code and Output:

Firstly, imported pandas library and then calculated the correlation between the two columns using the function .corr(). It is observed that the output shows a positive correlation depicting that both the quantities are dependent on each other and change in the same direction. Hence this feature is needed.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP4/Documentation/code_1.png)

### Task_2:
### 2. Implement Naïve Bayes method using scikit-learn library
Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd 
Use train_test_split to create training and testing part
Evaluate the model on test part using score and 
classification_report(y_true, y_pred)

### Source code:

First, the dataset is loaded from pandas library. Next the data is split into training and test sets using the train_test_split function of scikit-learn.
Then naive bayes classifier model is called and trained the model using train sets using the fit method.
Next the predictions are made using the predict method on the model.
Finally the model is evaluated by calculating the accuracy score.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP4/Documentation/code_2.png)

### Output:

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP4/Documentation/output_2.png)

### Task_3:
### 3. Implement linear SVM method using scikit library
Use the same dataset above
Use train_test_split to create training and testing part
Evaluate the model on test part using score and 
classification_report(y_true, y_pred)
Which algorithm you got better accuracy? Can you justify why?

### Source code:

First, dataset is loaded from pandas library. Next the data is split into training and test sets using the train_test_split function of scikit-learn.
Then SVM model is called and trained the model using train sets using the fit method.
Next the predictions are made using the predict method on the model.
Finally the model is evaluated by calculating the accuracy score.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP4/Documentation/code_3.png)

### Output:

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP4/Documentation/output_3.png)

### Conclusion:

On comparing the accuracy score of both the models, the naïve bayes classifier has higher accuracy compared to SVM. Hence in this scenario NB classifier is a better algorithm than SVM for the given data set.