### Member 1 Name: Fatema Hasta
### Class id: 10

### Member 2 Name: Vinay Jaibheem
### Class id: 11

### ICP team ID: 9        

### Video Link: Question 1:      
Question 2: https://www.youtube.com/watch?v=ye5f3EigpWk              

### Github Source Code Link: https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/tree/master/LAB3                

**Introduction:**

In this lab assignment, we worked on different datasets to achieve linear regression and logistic regression results and evaluated the model for loss and accuracy and mean square error.      

**Objective:**

Objectives are as follows, 
1) Implement the Linear Regression with any data set of your choice except the datasets being discussed in the class      

2) Implement *Logistic Regression with any data set of your choice.          

**Approaches:**

1) To achieve linear regression, we have used MNIST dataset which contains handwritten digits. We built sequential model and trained the model by varying epochs, batch size and optimizer. We noted down all the observations for different values. And calculated the loss and plotted these values in tensorboard. We had 3 cases:

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/Screenshot%20(175).png)
Case 1: batch_size = 128
       nb_classes = 10
       nb_epoch = 30
       optimizer=SGD
       Results: Loss- 19%

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/Screenshot%20(176).png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/Screenshot%20(177).png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/Screenshot%20(178).png)
Case 2: batch_size = 40
       nb_classes = 10
       nb_epoch = 30
       optimizer=SGD
       Results: Loss- 12%

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/Screenshot%20(179).png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/Screenshot%20(180).png)
Case 3: batch_size = 40
       nb_classes = 10
       nb_epoch = 20
       optimizer=SGD
       Results: Loss- 14%

Looking at the statistics we realised that CASE2 performed better that CASE 1 and CASE3, since loss was less in CASE2.

2) To achieve logistic regression, we used to MNIST dataset of handwritten digits. We built a Sequential model and tuned the model with varying hyperparameters and checked which suited the best while calculating the loss and accuracy and also plotting these values in tensorboard. We had 4 cases:

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/tensorboard.png)
CASE1: batch_size = 128
       nb_classes = 10
       nb_epoch = 100
       optimizer=SGD
       Results: Accuracy- 92% Loss- 27%

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/128batches_100epochs%201.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/128batches_100epochs%202.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/128batches_100epochs.png)

CASE2: batch_size = 50
       nb_classes = 10
       nb_epoch = 100
       optimizer=SGD
       Results: Accuracy- 93% Loss- 27%

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/50batches_100epochs%201.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/50batches_100epochs%202.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/50batches_100epochs.png)

CASE3: batch_size = 50
       nb_classes = 10
       nb_epoch = 20
       optimizer=SGD
       Results: Accuracy- 92% Loss- 27%

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/50batches_20epochs%201.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/50batches_20epochs%202.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/50batches_20epochs.png)


CASE4: batch_size = 128
       nb_classes = 10
       nb_epoch = 100
       optimizer=RMSprop
       Results: Accuracy- 93% Loss- 29%

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/128batches_100epochs%20RMS%201.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/128batches_100epochs%20RMS%202.png)
![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB3/Documentation/128batches_100epochs%20RMS.png)


Looking at the statistics we realised that CASE1-CASE3 performed better that CASE4, since loss was less by 2%. 