### Author: 
Kalyan Kilaru<br>
Class Id : 22<br>
Student Id : 16245031

### Configuration:
IDE : pycharm<br>
python : version 3

### Main Objective: 
The main objective is to get familiar with the basics of python by solving the lab assignments. I became familiar with loops, lists, functions and basic python methods. 

### Features:
* Problem 1: The program checks a given string if it contains all the characters that are required for a good password.<br> 
* Problem 2: The program calculates the middle word, longest word and also reverses all the words in the string.<br>
* Problem 3: The program calculate the triplets in the list which gives a sum of zero<br>
* Problem 4: This program calculates the common student, uncommon and total students who are attending two different classes

### Objective 1: 
To write a program, to check if the password given by the user is following the given criteria by using loops. 

### Implementation:
The password is taken from the user and then the string is passed to the function. In the function we use a While loop to iterate through the set of cases and will find out if the password string has met the criteria.
By using the length property we will find out the length of the string and then compare it with the required criteria.
We will use the isNumeric() method to check if the password contains a digit.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/question1-1.PNG)

The special characters that can be used in the password are checked in the below code. And then we will check if the string contains at least one upper case and one lower case by using the string methods.
If the user entered password does not meet the criteria, the loop will ask for the user to enter the password again. If the password entered is correct which means if it satisfies all the conditions then it will display that the password is good. 

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/question1-2.PNG)

### Input/Output:

The screenshots for the various inputs given and the output displayed based on the input.
![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/Problem1-1.PNG)

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/Problem1-2.PNG)

### Objective 2: 
Program that accepts a sequence of words(sentence) from the user and then displaying the Middle word, Longest word and the sentence with the words in reverse order.

### Implementation:
The given input by the user is split by using space and then we store the values of words in the sentence in a list and the length of each word in a separate list.
If the sentence has even number of words we will be having two mid values so based on that the code is written and we will display the two middle values.
If the total number of words are odd then there will be only one middle word and that will be the output for the middle word.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/question2-1.PNG)

Now to get the longest word we will sort the words based on the length of each word. If we find two or more words with same length then by using the for loop we will print all of them.
The sentence with words In reverse is displayed by using the for loop.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/question2-2.PNG)

### Input/Output:

For the given input we will get the output as shown below in the screenshot

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/problem2-1.PNG)

For the longest word, there can be more than one word with the same length. Here we are displaying all the words that are long in the given sentence.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/problem2-2.PNG)

### Objective 3: 
For a given list of numbers we need find the triplets whose sum will be equal be zero(0).

### Implementation:
The list is passed to the function where we find the length of the list and then we write three for loops in order to get three digits and we will then find the sum of these numbers. If they are equal to zero then all the triplets will be displayed.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/question3-1.PNG)

### Input/Output:

For the given input numbers we will display the triplets whose sum is equal to 0 

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/problem3-1.PNG)

Even if there are many triplets all of them will be displayed excluding the duplicates.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/problem3-2.PNG)

### Objective 4: 
To find the common students who are in both python and web application courses and to find the un common students in both of them.

### Implementation:
we will be using two for loops one with python students list and the other with web application students list, if the student is in both the lists then the student is appended to a list that is created earlier as Common students list.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/question4-1.PNG)

Similarly, we take a new list for uncommon students, we will remove the common students from both the python and web application list of students so that we get the un common students list.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/question4-2.PNG)

### Input/Output:

For the two-lists given we can get the common items among them and also the uncommon items among them.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/problem4-1.PNG)

If there are no items as uncommon then the empty list will be displayed.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/Python-Lab1/Documentation/problem4-2.PNG)

### References:
https://www.digitalocean.com/community/tutorials/how-to-construct-for-loops-in-python-3
https://www.learnpython.org/en/Loops
