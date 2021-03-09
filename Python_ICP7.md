## Name: Rupa Sri Doppalapudi
## Python_Lesson7: Python Programming
### Lesson Overview:
In this lesson we will focus on text processing like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model. Learning these features will help us for more meaningful project as document classification, spelling corrector, document summarization, etc.

### Programming elements:
Basic NLP techniques like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model 

### Video Recording:
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a3f1f59f-5752-4f60-a24f-ace300584af4

### In Class Programming (ICP):

### Task_1:
### 1. Change the classifier in the given source code to
a.  SVM and see how accuracy changes
b. Set the tfidf vectorizer parameter to use bigram and see how the accuracy changes TfidfVectorizer(ngram_range=(1,2))
c. Set tfidf vectorizer argument to use stop_words='english' and see how accuracy changes

### Source code:

In this task, text processing ( Natural Language Processing ) is done using the Natural Language Tool Kit that provides different modules for different functionalities.

For this, we have downloaded the Natural Language Tool Kit (nltk) as shown below, 

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(432).png)

SVM Classifier: 
As shown below, first we have prepared training and test data and then trained the SVM model with the data. 
Later, we predicted the output using the testing data and calculated the Accuracy score with with MultinomialNB model and SVM Classifier.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(439).png)

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(440).png)

We have set the tfidf vectorizer parameter to use bigram and calculated the Accuracy score as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(441).png)

As shown below, we have set the tfidf vectorizer argument to use stop_words='english' and calculated the Accuracy score.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(442).png)

### Output:

The result of the Accuracy scores with MultinomialNB model, TF-IDF with Bigram range and also passing the argument stop_words as "English" to tfidf vectorizer are obtained as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(443).png)

From the above image, it can be observed that the accuracy score with SVM is better compared to Multinomial NB model.
Also, accuracy score using stopward is the best among all the 4 scenarios.

### Task_2:
### 2. Extract the following web URL text using BeautifulSoup and save the result in a file “input.txt”. Apply the following on the “input.txt” file 
https://en.wikipedia.org/wiki/Google

•	Tokenization
•	POS
•	Stemming
•	Lemmatization 
•	Trigram
•	Named Entity Recognition

### Source code:
The source code is as shown below,

Extracted the text from given web URL using BeautifulSoup and stored the result in a file “input.txt”.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(454).png)

To perform text processing like tokenization, stemming etc., the input file is too large so that only 150 lines text from the input file is sliced and saved to another file 'in_150lines' as shown below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(455).png)

Imported the required libraries to perform text processing NLP features.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(448).png)

First tokenizing the input data into Sentences and Words. 
Performed Part of Speech tagging by using pos_tag.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(449).png)

Performed Stemming using PorterStemmer,  LancasterStemmer and SnowballStemmer.
Applied Lemmatization using WordNetLemmatizer.

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(450).png)

Performed Trigram and Named Entity Recognition as mentioned below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(451).png)

### Output:

The output is as follows,

Tokenization of the input data is done into Sentences and Words. The number of Sentences and Words are obtained as shown below, 

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(456).png)

The Part of Speech tagging output is as follows,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(457).png)

The Stemming using PorterStemmer output is as shown below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(458).png)

Performing Trigram and Named Entity Recognition on the text resulted in the output as shown below,

![](https://github.com/rupadoppalapudi/Python_DeepLearning-2021Spring/blob/main/Python_ICP7/Screenshots/Screenshot%20(459).png)

### Conclusion: 
The accuracy score with SVM is better compared to Multinomial NB model. Performed the text processing NLP features like Tokenization, POS, Stemming, Lemmatization, Trigram and Named Entity Recognition. Stemming is quick because it is based on certain rules whereas Lemmatization is more efficient as it is done based on the actual meaning rather than following specific rules.