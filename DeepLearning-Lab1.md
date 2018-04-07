### Author: 
Kilaru Kalyan
Class Id : 22
Student ID: 16245031

### Configuration:
IDE : pycharm Community Edition
python : version 3.6.4

### Objective: The task is to use TesnsorFlow for implementing Logistic Regression and using TensorBoard to plot it. 

### Introduction:
The main objective of this lab assignment is to get familiar with the TensorFlow and TensorBoard. After doing a little research online for examples that are related to Logistic Regression for Python 3 was that Pycharm was used initially. But for TensorBoard, Anaconda was determined to be the best software to run it. 

### Approach:
Data set from examples is selected and logistic regression model was trained on this dataset.

### Datasets:
The data set used was the input_data set from the Tensorflow example tutorials.

### Evaluation & Discussion:
The following code was used to run:
import tensorflow as tf
#### Import MNIST data
from tensorflow.examples.tutorials.mnist import input_data
mnist = input_data.read_data_sets("/tmp/data/", one_hot=True)

#### Parameters
learning_rate = 0.01
training_epochs = 25
b_size = 100
display_step = 1

####  tf Graph Input
x = tf.placeholder(tf.float32, [None, 785])
y = tf.placeholder(tf.float32, [None, 10]) 
W = tf.Variable(tf.zeros([784, 10]))
b = tf.Variable(tf.zeros([10]))

####  Model
predict = tf.nn.softmax(tf.matmul(x, W) + b) # Softmax

#### # Minimize error
cost = tf.reduce_mean(-tf.reduce_sum(y*tf.log(pred), reduction_indices=1))
####  Gradient Descent
optimizer = tf.train.GradientDescentOptimizer(learning_rate).minimize(cost)

####  Initialize variables (i.e. assign their default value)
init = tf.global_variables_initializer()

####  Start training
with tf.Session() as sess:

    ####  initialization
    sess.run(init)
    writer = tf.summary.FileWriter('./graphs/linear_reg', sess.graph)
    #### Train the model
    for item in range(training_epochs):
        a_cost = 0.
        batch = int(mnist.train.num_examples/batch_size)
        ####  Loop all batchs
        for i in range(batch):
            xi, yi = mnist.train.next_batch( batch_size)
            # optimization (backprop) and cost op (to get loss value)
            _, c = sess.run([optimizer, cost], feed_dict={x: xi,
                                                          y: yi})
            #### Average loss computation
            avg_cost += c / batc
        if (epoch+1) % display_step == 0:
            print("Epoch:", '%04d' % (epoch+1), "cost=", "{:.9f}".format(avg_cost))
    writer.close()

    ####  Testing model
    correct_prediction = tf.equal(tf.argmax(pred, 1), tf.argmax(y, 1))
    ####  Calculate accuracy
    accuracy = tf.reduce_mean(tf.cast(correct_prediction, tf.float32))

The code ran in PyCharm and the screehots are attached below. 

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab1/Documentation/out.PNG)

### Tensor Board: 

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab1/Documentation/graph.PNG)

### Conclusion:
Tensorflow is very efficient in handling very large datsets. The graph from tensorboard is displayed and model accuracy is increased using gradient descent.
