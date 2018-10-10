### Member 1 Name: Fatema Hasta
### Class id: 10

### Member 2 Name: Vinay Jaibheem
### Class id: 11

### ICP team ID: 9        

### Video Link:           

### Github Source Code Link: https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/tree/master/LAB2          

**Introduction:**

In this lab assignment, we worked on using the Diabetes dataset to do Naive bayes classification, and exaluate the model. We also had to also perform summarization on text data.        

**Objective:**

Objectives are as follows, 
1) Perform Naive Bayes classification on dataset and evaluate model. 

3) perform summarization on text data.

**Approaches:**

1)	In this we took the diabetes dataset, and plotted each field/category of the dataset using matplotib and 
        then evaluated the dataset on the Naive Bayes model outputting the testing accuracy.

3)	We took 'Emotion wiki' page to parse the web page and perform lemmatizaton on the text data. We now used 
        the text data to find the bigrams in the input file. Then used Counter to calculate the frequency of the 
        bigrams and then the top 5 bigrams using FreqDist(). We then found the most repeated sentences in the 
        bigrams and concatenated them .

**1. Perform Naive Bayes classification on dataset and evaluate model. 
Input:Diabetes dataset (input.txt)
Output: Test accuracy of model

In this we took the diabetes dataset, and plotted each field/category of the dataset using matplotib and 
then evaluated the dataset on the Naive Bayes model outputting the testing accuracy.
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/code1.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/output1.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/AGE.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/BMI.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/BP.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/S1.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/S2.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/S3.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/S4.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/S5.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/S6.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/SEX.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/Y.png)

**4. Perform summarization on text data.**
We took 'Emotion wiki' page to parse the web page and perform lemmatizaton on the text data. We now used 
the text data to find the bigrams in the input file. Then used Counter to calculate the frequency of the 
bigrams and then the top 5 bigrams using FreqDist(). We then found the most repeated sentences in the 
bigrams and concatenated them .


![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/input.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/code2.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/output2.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/lemma.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/bigrams.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/bigram_freq.png)
