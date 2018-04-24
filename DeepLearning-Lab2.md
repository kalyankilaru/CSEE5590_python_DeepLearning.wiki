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

The data loading parameters are given as below that takes 5 new data sets.

tf.flags.DEFINE_string("fashion1_7000", "./ICP_data/fashion_7000.txt", "fashion_7000.txt")
tf.flags.DEFINE_string("finance2_7000", "./ICP_data/finance_7000.txt", "finance_7000.txt")
tf.flags.DEFINE_string("law3_7000", "./ICP_data/law_7000.txt", "law_7000.txt")
tf.flags.DEFINE_string("lifestyle4_7000", "./ICP_data/lifestyle_7000.txt", "lifestyle_7000.txt")
tf.flags.DEFINE_string("TestData5", "./ICP_data/TestData", "TestData")

The data is then loaded or passed to the data_helpers class as shown below.

x_text, y = data_helpers.load_data_and_labels(FLAGS.fashion1_7000,FLAGS.finance2_7000,
                                              FLAGS.law3_7000, FLAGS.lifestyle4_7000,
                                              FLAGS.TestData5)

The data is loaded here as shown below in the eval.py in order to evaluate the result or check the loss and accuracy.

if FLAGS.eval_train:

    x_raw, y_test = data_helpers.load_data_and_labels(FLAGS.fashion1_7000, FLAGS.finance2_7000,
                                                      FLAGS.law3_7000, FLAGS.lifestyle4_7000, FLAGS.TestData5)
    y_test = np.argmax(y_test, axis=1)

else:

    x_raw = ["master-piece 4 years making", "evrthng off."]
    y_test = [1, 0]

### Output:

Here is the output graph from the Tensor Flow.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic2.PNG)

### Accuracy Graph:
The accuracy for the default values that are provided.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic3.PNG)

The accuracy when the embedding_dim is reduced to half i.e., 64

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic4.PNG)

The accuracy when the num_filters is reduced to half of the default value.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic5.PNG)

### Loss Graph:

The loss graph with the default values provided for the hyper-parameters.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic6.PNG)

The loss when embedding_dim is reduced to half.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic7.PNG)

The loss when num_filters is reduced to half when compared to the default value.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-Lab2/Documentation/pic8.PNG)

### Conclusion:

The loss reduces and the accuracy increases as we increase the number of iterations. By more iterations the system or the model will be more accurate.
