### Member 1 Name: Fatema Hasta
### Class id: 10

### Member 2 Name: Vinay Jaibheem
### Class id: 11

### ICP team ID: 9        

### Video Link: Question 1 and 3: https://www.youtube.com/watch?v=RP0nd0HI8BQ&t=15s                 
                Question 2 and 4: https://youtu.be/rVr7RQwuklc          

### Github Source Code Link: https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/tree/master/LAB2          

**Introduction:**

In this lab assignment, we worked on using the Diabetes dataset to do Naive bayes classification, and exaluate the model. We also had to also perform summarization on text data.        

**Objective:**

Objectives are as follows, 
1) Perform Naive Bayes classification on dataset and evaluate model.

2) Implement Support Vector Machine classification. 

3) Perform summarization on text data.

4) Reporting our views on the k nearest neighbor algorithm when we change the K, how it will affect the accuracy.

**Approaches:**

1)	In this we took the diabetes dataset, and plotted each field/category of the dataset using matplotib and 
        then evaluated the dataset on the Naive Bayes model outputting the testing accuracy.

2) For this task we took diabetes dataset, and used 'poly' kernel with degree 4 and 'rbf' kernel for training the model and comparing the accuracy between these two models.

3)	We took 'Emotion wiki' page to parse the web page and perform lemmatizaton on the text data. We now used 
        the text data to find the bigrams in the input file. Then used Counter to calculate the frequency of the 
        bigrams and then the top 5 bigrams using FreqDist(). We then found the most repeated sentences in the 
        bigrams and concatenated them.

4) For this task we tried to calculate the accuracy score with change in 'K' (nearest neighbours).

**1. Perform Naive Bayes classification on dataset and evaluate model.** 
Input:Diabetes dataset (input.txt)
Output: Test accuracy of model

In this we took the diabetes dataset, and plotted each field/category of the dataset using matplotib and 
then evaluated the dataset on the Naive Bayes model outputting the testing accuracy.
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/code1.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/output1.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/AGE.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/BMI.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/BP.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/S1.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/S2.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/S3.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/S4.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/S5.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/S6.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB2/Documentation/SEX.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/Y.png)

**2. Implement Support Vector Machine classification**

We used RBF kernel vs poly kernel with degree 4 for checking which have more accuracy and what parameters are affecting the accuracy. 

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/svm.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/svm_output.png)

Based on the Result, RBF Kernel have more accuracy compared to Poly kernel for the diabetes Dataset. But the accuracy depends on different parameters like random_state, gamma parameter etc.. If there is change in random_state or gamma parameters, we can achieve more accuracy. In some cases we have more accuracy for poly kernel than RBF kernel one for the same Diabetes dataset. 

So, RBF kernel generally outperforms poly Kernel.

**3. Perform summarization on text data.**
We took 'Emotion wiki' page to parse the web page and perform lemmatizaton on the text data. We now used 
the text data to find the bigrams in the input file. Then used Counter to calculate the frequency of the 
bigrams and then the top 5 bigrams using FreqDist(). We then found the most repeated sentences in the 
bigrams and concatenated them .


![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/input.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/code2.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/output2.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/lemma.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/bigrams.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/bigram_freq.png)

**4. Reporting our views on the k nearest neighbor algorithm when we change the K**

For this Task, we tried to calculate the accuracy score with the Change in 'K' (nearest_neighbours). We imported all the Required Imports and Fitted data and created train and test data based on which we calculated the Accuracy Scores by change in 'K'

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/knn1.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/knn2.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%202/Documentation/knn_output.png)

Analysis: As the 'K' (nearest_neighbours) increases the model will fit better which leads to Low Variance. But if K is low, say 1 then the model will be overfit which leads to High Variance. K-Value will have impact on the test data, that is why there will be variations in the accuracy.