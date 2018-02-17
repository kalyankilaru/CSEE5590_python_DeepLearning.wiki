### Author: 
Kilaru Kalyan
Class Id : 22
Student ID: 16245031

### Configuration:
IDE : pycharm Community Edition
python : version 3.6.4

### Main Objective: 
The main objective is to get familiar with the basics of python and object oriented concepts, using numpy. I became familiar with loops, lists, functions and basic python methods.

### Objective 1: To write a program to get all the books that are in the specific price range,where the dictionary is used to store the values of books and its price.

### Implementation:
First, a dictionary with key value pairs is taken and then we ask the user to enter the minimum and the maximum cost to search for the books that can be affordable. By using the for loop we pass through all the items. We use the if conditional statement to check when the price is between the maximum and the minimum and then we print the books list that are with in the range given by the user.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question1-1.PNG)

### Input/Output:

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question1-2.PNG)

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question1-3.PNG)

### Objective 2: To perform different operations like displaying the contact details or the dictionary details based on one of the input and to edit the values in the dictionary.

### Implementation:
First, we will display the operations that we are going to perform so that the user selects from it. Then we use the if conditions for different operations based on the user input. And in each operation, we go through a for loop with an if condition inside it. The for loop iterates through the dictionary sets and then the if loop will search for the value we are looking for. If the value is not found then we are going to print that the value is not found. Similarly, we will edit by giving the new value to the dictionary values and then display the updated contact list.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question2-1.PNG)

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question2-1.PNG)

### Input/Output:

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question2-3.PNG)
![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question2-4.PNG)
![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question2-5.PNG)
![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question2-6.PNG)

### Objective 3: We will be creating a application based on the inputs given. Here we use all the object-oriented concepts in making this system. Inheritance, constructors, global variables, super method and any topics are covered in the process of writing the code.

### Implementation:
First a class is created then five different classes are created, where two of these classes inherit the System and the Student classes. The constructor is declared in each of the classes so that we can initialize the values. The classes that are inherited will also initialize its values and then the calls the super method before that, which call the constructor in the super class. We also used self for all the methods.	Later, we created the instance of the classes created and passes the values to them through arguments.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question3-1.PNG)

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question3-2.PNG)

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question3-3.PNG)

### Input/Output:

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question3-4.PNG)

### Objective 4: To get a random list of 15 numbers ranging from 0 to 20 and then to find the number is more frequent in the list. 

### Implementation:
we imported the numpy module and then by using this we generated the list that consists of 15 numbers. The range of these numbers are from 0 to 20. Then by using the bincount method we will get the count of each number. Then we print the number that has maximum number of occurrences.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question4-1.PNG)

### Input/Output:

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab2/Documentation/question4-2.PNG)

### Deployment:
The code is written in python in pycharm IDE
Imported the numpy module for the objective-4
Ran the code in IDE and the outputs are checked in console

### Limitations:
Code is not robust
Inputs are given manually
Validations are not taken care for inputs in dictionary values.

### References:
https://www.python-courses.eu/dictionaries.php
