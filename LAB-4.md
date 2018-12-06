### Member 1 Name: Fatema Hasta
### Class id: 10

### Member 2 Name: Vinay Jaibheem
### Class id: 11

### ICP team ID: 9        

### Video Link:       
 https://www.youtube.com/watch?v=XUDIO2N4BxQ                      

### Github Source Code Link: https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/tree/master/LAB4                         

**Introduction:**

In this lab assignment, we worked on:
1. Implement the text classification with CNN model, with a new dataset which is not used in the class
2. Implement the text classification with RNN/LSTM model, with a new dataset which is not used in the class
3. Compare the results of CNN and RNN/LSTM models, for the text classification (same dataset for 2 models to compare) and describe, which model is best for the text classification based on your results
4. Implement the image classification with CNN model, with a new dataset which is not used in the class(E.g. CIFAR 10 dataset)

**Objective:**

Objectives are as follows, 

1. Implement the text classification with CNN model, with a new dataset which is not used in the class
2. Implement the text classification with RNN/LSTM model, with a new dataset which is not used in the class
3. Compare the results of CNN and RNN/LSTM models, for the text classification (same dataset for 2 models to compare) and describe, which model is best for the text classification based on your results
4. Implement the image classification with CNN model, with a new dataset which is not used in the class(E.g. CIFAR 10 dataset)

**Approaches:**

1) Text Classification with CNN model: Here we are doing text classification with airline tweets collected. We are taking the text and airline sentiment from the Tweets.csv and tokenizing it. We are then spliting the data into train and test with 75% and 25% respectively. And then created a CNN model. The following hyperparameters are used:

Batch size: 512
Optimizer: Adam
Epochs: 20

Results: Training accuracy: 99%
         Training Loss: 0.005
         Validation Accuracy: 89%
         Validation Loss: 0.64

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB4/Documentation/cnn1.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB4/Documentation/cnn2.png)


Looks like the model is performing very well. It has a very good training accuracy and comparable validation accuracy. Also the training loss is surprisingly less.

2) Text Classification with LSTM model: Here we are doing text classification with airline tweets collected. We are taking the text and airline sentiment from the Tweets.csv and tokenizing it. We are then spliting the data into train and test with 75% and 25% respectively. And then created a LSTM model. The following hyperparameters are used:

Batch size: 512
Optimizer: Adam
Epochs: 20

Results: Training accuracy: 96%
         Training Loss: 0.09
         Validation Accuracy: 91%
         Validation Loss: 0.30

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB4/Documentation/LSTM1.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB4/Documentation/LSTM2.png)


Looks like the model is performing well. It has a very good training accuracy and similar validation accuracy. Also the training loss is surprisingly less along with the validation loss.

3) Text Classification with RNN model: Here we are doing text classification with airline tweets collected. We are taking the text and airline sentiment from the Tweets.csv and tokenizing it. We are then spliting the data into train and test with 75% and 25% respectively. And then created a RNN model. The following hyperparameters are used:

Batch size: 512
Optimizer: Adam
Epochs: 20

Results: Training accuracy: 84%
         Training Loss: 0.37
         Validation Accuracy: 81%
         Validation Loss: 0.45

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB4/Documentation/RNN1.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB4/Documentation/RNN2.png)


Looks like the model is performing well. It has a fair training accuracy and close validation accuracy. Also the training loss is less along with Validation loss.

Results:

Looking at the results above, it looks like CNN works best with text classification against RNN and LSTM as it has got a very good accuracy with less loss.        

4) Image classification with CNN model: Here we have taken cifar100 dataset to train our model. Cifar100 dataset contains 100 different classes where each class contains several different images. We applied CNN model on the dataset for prediction. The images in test data belongs to one of the classes.

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/DL_ICP6/Documentation/Screenshot%20(221).png)



