### Author: 
Kilaru Kalyan
Class Id : 22
Student ID: 16245031

### Configuration:
IDE : pycharm Community Edition
python : version 3.6.4

### Introduction: 
By using the CNN model, we need to implement the text classification with the new data sets.

### Objective: 
The main objective is to make us familiar with TensorFlow and by implementing the Test classification with the CNN model.

### Approaches: 
To achieve Text classification with CNN Model, I used 5 new data sets. Then I have written the code that accepts the data sets after which I run it to get the accuracy and the loss. Then I checked the accuracy and the loss continuously by changing the hyper-Parameters, i.e., to know how these factors impact the loss and accuracy.

### Workflow:
•	To get the 5 different data sets.
•	To write the code that accepts the data or the input data files.
•	To train the system or model with the new data sets.
•	Then we need to evaluate the model by checking the accuracy and loss.
•	To modify the factors and check how it effects loss and accuracy.

### Datasets: 
The datasets I used are as follows
fashion_7000, finance_7000, law_7000, lifestyle_7000 and test_data these are the data sets given in the class.

### Parameters:
•	Initially I have taken the embedding_dim  to the default value of 128 and later I made it to 64 to check the accuracy and loss.
•	The default num_filter is taken as 128 and then it is reduced to half to check how it effects the accuracy and loss.

•	To evaluate Model on Dev set after number of steps, the default is 100. Also checked with 200 steps.

### Evaluation:
I have modified the code of data_helpers.py by giving the new data sets and the below code accepts the new data.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic1.PNG)
![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic1.PNG)
![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic1.PNG)
![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic1.PNG)
![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic1.PNG)
