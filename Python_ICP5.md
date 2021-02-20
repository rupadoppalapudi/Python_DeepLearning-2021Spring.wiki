## Name: Rupa Sri Doppalapudi
## Python_Lesson5: Python Programming
### Lesson Overview:
In this lesson we will review regression techniques
Regression techniques
a.	Linear Regression
b.	Multiple Regression

### Programming elements:
Linear Regression and Data Analysis

### Video Recording:
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=642a5c1f-ddbb-4d8a-b11c-acd500ce205d

### In Class Programming (ICP):

### Task_1:
1. Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).
* for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies. 

### Source code:

The source code is as mentioned below,

1. Firstly, imported pandas and matplotlib libraries and then fetched the data from train.csv file.
2. Then, Scatter plot for GaurageArea field and SalePrice is used to find out the outliers data.
3. Finally, the outliers data for GaurageArea field is deleted and visualized using scatter plot.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP5/Documentation/1_code.png)

### Output:

The output is as follws,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP5/Documentation/1_1output.png)

The outliers data for GaurageArea field is deleted and visualized using scatter plot as shown below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP5/Documentation/1_2output.png)

### Task_2:
2. Create Multiple Regression for the “Restaurant Revenue Prediction” dataset.
Evaluate the model using RMSE and R2 score.

### Source code:

The source code is as mentioned below,

1. Firstly, imported pandas, numpy and matplotlib libraries and then fetched the data from data.csv file.
2. Next, by considering the numeric functions, the number of null values for the features are found and handled the null values.
3. For building the multiple linear model, the data is split into train and test data.
4. The model is trained by using fit method and predicted the test data using the model.
5. The performance of the model is evaluated in terms of R2 score and RMSE.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP5/Documentation/2_1code.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP5/Documentation/2_2code.png)

### Output:
The output is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP5/Documentation/2_output.png)

### Task_3:
3. Find top 5 most correlated features to the target label(revenue) and then build a model on top of those 5 features. Evaluate the model using RMSE and R2 score and then compare the result with the RMSE and R2 you achieved in question 2

### Source code:

The source code is as mentioned below,

1. Firstly, imported pandas, numpy and matplotlib libraries and then fetched the data from data.csv file.
2. Next, by considering the numeric functions, the number of null values for the features are found and handled the null values.
3. Calculated the correlation between the label 'revenue' and features using the function .corr() and obtained the top 5 and least 5 correlated features with the label revenue.
4. For building the multiple linear model, the data is split into train and test data.
5. The model is trained by using fit method and predicted the test data using the model.
6. The performance of the model is evaluated in terms of R2 score and RMSE.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP5/Documentation/3_1code.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP5/Documentation/3_2code.png)

### Output:
The output is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP5/Documentation/3_output.png)

By comparing the result with the RMSE and R2 values achieved in question 2, it can be observed that the RMSE and R2 values are improved. Thus the performance of the model is improved by considering only the most correlated features with the revenue.  