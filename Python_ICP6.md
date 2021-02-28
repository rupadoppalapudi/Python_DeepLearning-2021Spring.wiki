## Name: Rupa Sri Doppalapudi
## Python_Lesson6: Python Programming
### Lesson Overview:
In this lesson, we will focus on clustering techniques. Clustering using KMeans and Dimension reduction using PCA

### Programming elements:
KMeans Clustering and Data Analysis

### Source Code:
https://umkc.box.com/s/pgqpapgr12wyuj63sgs3162wztpe3q77 

### Video Recording:

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a008cc99-f2ce-4c75-a36e-acdc0049b7f1

### In Class Programming (ICP):

### Task_1:
1.	Apply K means clustering in the data set provided below:
https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy  (You can find data description in this link https://umkc.box.com/s/okcxw829g3m5efkljbtwpoft23bmvvnw )

•	Remove any null values by the mean.
•	Use the elbow method to find a good number of clusters with the KMeans algorithm
•	Calculate the silhouette score for the above clustering


### Source code:
The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP6/Documentation/1_1Code.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP6/Documentation/1_2code.png)

### Output:
The output is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP6/Documentation/1_output.png)

### Task_2:
2.	Try feature scaling and then apply KMeans on the scaled features. Did that improve the Silhouette score? If Yes, can you justify why

### Source code:
The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP6/Documentation/2_code.png)

### Output:
The output is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP6/Documentation/2_output.png)

### Task_3:
3.	Apply PCA on the same dataset. Apply kMeans algorithm on the PCA result and report your observation if the silhouette score improved or not?

### Source code:
The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP6/Documentation/3_code.png)

### Output:
The output is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP6/Documentation/3_output.png)