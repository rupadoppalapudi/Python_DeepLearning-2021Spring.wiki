## Name: Rupa Sri Doppalapudi
## Python_Lesson3: Object Oriented Python
### Lesson Overview:
In this lesson, we will review Object Oriented Python and NumPy package.
Classes are one of the important concepts of Python. Everything in Python is an Object. Classes enable us to encapsulate data, restrict the scope of data members and functions. 

### Programming elements:
Object Oriented concepts (classes, constructors, inheritance etc.)

### Video Recording:
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=61346dd8-7d44-470b-b138-acc700332750

### In Class Programming (ICP):

### Task_1:
### 1. Create a class Employee and then do the following
•	Create a data member to count the number of Employees
•	Create a constructor to initialize name, family, salary, department
•	Create a function to average salary
•	Create a Fulltime Employee class and it should inherit the properties of Employee class
•	Create the instances of Fulltime Employee class and Employee class and call their member functions.

### Source code:
The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP3/Documentation/1_1_code.png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP3/Documentation/1_2_code.png)

### Output:
The output is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP3/Documentation/1_output.png)

### Task_2:
### 2. Web scraping
Write a simple program that parse a Wiki page 
mentioned below and follow the instructions:
https://en.wikipedia.org/wiki/Deep_learning
•	Print out the title of the page
•	Find all the links in the page (‘a’ tag)
•	Iterate over each tag(above) then return the link using attribute "href" using get
•	Save all the links in the file

### Source code:
The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP3/Documentation/2_code.png)

### Output:
The Employee count, total salary of Employees and average salary of Employees are obtained as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP3/Documentation/2_1_output.png)

All the links are saved in the file as shown below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP3/Documentation/2_2_output.png)

### Task_3:
### 3. Numpy
Using NumPy create random vector of size 20 having only float in the range 1-20. 
Then reshape the array to 4 by 5
Then replace the max in each row by 0 (axis=1)
(you can NOT implement it via for loop)

### Source code:
The source code is as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP3/Documentation/3_code.png)

### Output:
The output is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP3/Documentation/3_output.png)