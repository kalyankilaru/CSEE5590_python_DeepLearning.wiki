### Author: 
Kilaru Kalyan
Class Id : 22
Student ID: 16245031

### Configuration:
IDE : pycharm Community Edition
python : version 3.6.4

### Main Objective: 
The main objective is to get familiar with the Machine learning Models and to use the Natural Language Processing-NLP techniques.

### Objective 1: 
To  make a prediction using the Linear discriminant analysis and that shows the difference between it and the logistic regression.

### Implementation:
I have taken two arrays which represent the data of x-axis and y-axis. I have considered the forest fires data set where y axis represents the burned area in the forest and x axis holds the temperature, humidity and wind. Created the linear discriminant model for the above data. I have considered two predictions one the forest has fire and the other is forest has no fire. When the temperature being high , humidity and wind also being high and the rain is less, the chance for the fire is high. For the second one we don’t have fire when we have all the factors low with high rain.
Both the Logistic and linear discriminant use the same concept of linear model but the difference comes from the parameters, the way they predict them.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab3/Documentation/question1-2.PNG)

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab3/Documentation/question1-3.PNG)

### Input/Output:

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab3/Documentation/question1-1.PNG)

### Objective 2: 
To implement SVM with linear kernel and RBF kernel and to find out the accuracy in both the cases.

### Implementation:
First, we need to implement SVM with both linear and RBF kernals on a data set. The data will be loaded in to the x and y which is the data and the target. Here I have taken 80 percent of training data and the 20 percent of testing data. And I observed that linear kernel is better than RBF when the accuracy is considered.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab3/Documentation/question2-2.PNG)

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab3/Documentation/question2-3.PNG)

### Input/Output:

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab3/Documentation/question2-1.PNG)

### Objective 3: 
To write a program to implement all the natural language processing techniques to perform operation on the data and analyze them.

### Implementation:
First I used the function to get the tokens and then used the lemmatization method to lemmatize the tokens that I got from the data. Secondly I created the function to generate the bi-gram from the tokens that I got previously. Then I calculated the frequency of each bigram. I used the collections to get the top five bi-grams.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab3/Documentation/question3-1.PNG)

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab3/Documentation/question3-1.PNG)

### Input/Output:

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab3/Documentation/question3-1.PNG)

### Objective 4: 
To compare the accuracy for K nearest neighbor algorithm for various K values. 

### Implementation:
The accuracy increases with the increase in the K value. When the small data set is considered we get the below graph which represents that the accuracy will be a almost same from one point of the K value. When we have the low value of K it means it is most flexible fit.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab3/Documentation/Question4-1.jpeg)

### Deployment:
The code is written in python in pycharm IDE
Imported the numpy module for the objective-4
Ran the code in IDE and the outputs are checked in console

### Limitations:
Code is not robust
Validations are not taken care for inputs in dictionary values.

### References:
https://www.python-courses.eu/dictionaries.php