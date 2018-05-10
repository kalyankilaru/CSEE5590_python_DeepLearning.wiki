### Author: 
Kilaru Kalyan
Class Id : 22
Student ID: 16245031

### Configuration:
IDE : pycharm Community Edition
python : version 3.6.4

### Introduction: 
By using the new set of Data we need to implement the text classifications with CNN, LSTM and RNN models. Apart from that we also need to compare the results of each model with the others.

### Objective: 
The main objective of this assignment is to study how each model works and how can we implement them. Also to know how the accuracy or loss is effected in each model that takes the same data.

### Approaches: 
To implement text classification with CNN, LSTM and RNN models I have considered the mnist Data set for the 3 models mentioned above. The code is modified slightly from that of the given tutorials in order to create the accuracy or loss and also the graph in the Tensor Board. I used the same data set in order to check how the accuracy is affected when the parameters are changed. I observed the changes regarding the loss that occurs whenever the Hyper Parameters are modified.

### Workflow:
•	To get the same data set for all the models.

•	To write the code that generates the Accuracy/Loss and the graph in the Tensor Board.

•	To keep the parameters same for all the models and run them.

•	Then we will compare the result for each model.

•	To modify the Hyper Parameters and check how it effects the Accuracy for all the models.


### Datasets: 
Same Data set is used for all the three models in order to compare the results effectively. The Data set used is “MNIST”.

### Parameters:
•	The Learning Rate is taken as 0.001

•	The Training steps taken is 1000

•	128 is the Batch Size taken

•	200 is the Display step taken

### Evaluation:
I have changed the code that is given in class 4 and class 5 slightly for the CNN model. 

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab3/Documentation/pic1.PNG)

The Below mentioned is the Code for the RNN Model

def RNN(x, weights, biases):
    x = tf.unstack(x, timesteps, 1)
#LSTM cell value

    lstm_cell = rnn.MultiRNNNCell([rnn.BasicLSSTMCell(num_hidden), rnn.BasicLSTMCell(num_hidden)])
#States, outputs
    outputs, states = rnn.static_rnn(lstm_cell, x, dtype=tf. float32)
    return tf.matmul(outputs[-1], weights['out']) + biases['out']

As both the RNN and LSTM are of similar Models some small changes are made for the RNN model in order to get the graph of LSTM.

def LSTM(x,weights,biases):

    x = tf.unstaack(x, timesteps, 1)

    lstm_cell = rnn.BasicLSTMCell(num_hidden, forget_bias=1.0)

    outputs, states = rnn.static_rnn(
lstm_cell, x, dtype=tf.float32)
    return tf.matmul(outputs[-1], 

### Output(Graphs):
Here is the output graph for the CNN model in the Tensor Board.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab3/Documentation/pic2.PNG)

The graph or the output for the RNN Model.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab3/Documentation/pic3.PNG)

The graph or the output for the LSTM Model which is quite similar to that of the RNN.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab3/Documentation/pic4.PNG)

The below is the Step_Loss_Accuracy for the CNN Model
Step 1, Loss=69134.38228, Accuracy=0.190
Step 200, Loss=1349.51222, Accuracy=0.9245
Step 400, Loss=714.62136, Accuracy=0.9353
Step 600, Loss=529.60330, Accuracy=0.9253
Step 800, Loss=425.59349, Accuracy=0.9153
Step 1000, Loss=439.52534, Accuracy=0.9861
Optimization Done.
Testing Accuracy: 0.970668575

The below is the Step_Loss_Accuracy for the RNN Model
Step 1, Loss=2.9316, Accuracy= 0.128

Step 200, Loss=2.2572, Accuracy= 0.159

Step 400, Loss=1.8823, Accuracy= 0.417

Step 600, Loss=1.9841, Accuracy= 0.363

Step 800, Loss=1.7148, Accuracy= 0.441

Step 1000, Loss=1.44889, Accuracy= 0.514

/Optimization Finished!
Testing Accuracy: 0.536867

The below is the Step_Loss_Accuracy for the LSTM Model
Step 1, Loss=2.4718,Accuracy=0.064

Step 200, Loss=2.1881,Accuracy=0.409

Step 400, Loss=1.9338,Accuracy=0.567

Step 600, Loss=1.8280,Accuracy=0.467

Step 800, Loss=1.7814,Accuracy=0.564

Step 1000, Loss=1.3934,Accuracy=0.514

/Optimization Finished!
Testing Accuracy: 0.47125452

### Conclusion:
From the above results we can observe that the accuracy and the loss is high for the CNN Model when compared to that of the RNN and LSTM Models. When the Training steps has been increased for the RNN and LSTM the accuracy Increased and the loss has been decreased. In this case the LSTM performs best over RNN Model. 

### References:
https://www.tensorflow.org/programmers_guide/
https://stackoverflow.com/questions/44167134/
