    DEEP LEARNING LAB ASSIGNMENT – 3
    Sai Mohith Reddy Chagamreddy
    Class ID - 9 

**Introduction:**
 
The given task is to implement Text Classification using CNN, RNN and LSTM. Build and run the models on a new dataset on pycharm. We also compare the models based on some metrics and conclude which is the best model to the considered dataset. 

**Objectives:**

The main objective is to implement the text classification on the IMDB dataset using CNN, RNN and LSTM.  We build the model first and run on the dataset. Then using the accuracy and loss we need to see which model suits for the given dataset. During the building of the model, we take 25,000 train and 25,000 test samples. 

**Approaches:**

Firstly, we set the parameters and load the dataset. In this assignment, I had made 25,000 train and 25000 test samples. We build the model and add the embedding layer which gives the word embeddings. We then add a convolution layer and then do the max pooling to decrease the dimension. We then add the hidden layer which are activated by ReLU and project to the single unit output layer which uses Sigmoid function. We then test our trained model using the test samples and calculate the accuracy and loss. Based on those metrics, we will choose which of the three models is a best suit for the dataset. We use same dataset for all the three implementations, so that we can compare the performance of them equally. 

**Workflow:**

1. We first import the required classes, libraries and functions used in the program.

2. We load the IMDB dataset and confine it to only 5000 words and split into test and train datasets by 50%. Each sentence is limited to have 400 words each.

3. With this dataset, we build our model starting building with the embedding layer. 

4. We then apply ‘Convolution2D’ in CNN, ‘LSTM’ in LSTM and ‘SimpleRNN’ in RNN models. 

5. We use ReLU at the hidden layer and sigmoid at the output layer. 

6. The model will be trained for 2 epochs with the batch size of 1000. 

7. We use the ‘Adam’ optimizer to optimize the loss. 

8. We then calculate the accuracy and loss for every iteration and calculate the avg of the epoch and compare the values to conclude the best model for the dataset. 

**Dataset:**

Dataset we used in this assignment is a popular movie review dataset. It has the binary sentiment labels for the data or reviews. We divide the data into Test and train data with a division rate of 50%. 25000 reviews for train and remaining as test. 

**Parameters:**

The parameters considered while building model are max_features which limits the sentences and maxlen which limits the length of the reviews. We use the batch_size which is used to get the data for every iteration. Epochs is nothing but number of iterations to take place on building the data. We used one hidden layer which is activated using ReLU. Our output layer is activated using sigmoid. Optimizer used here is Adam which is best compared to other optimizers available. Loss and acc are parameters for Loss and Accuracy. 

**Evaluation & Discussion:**
**CNN:** 

![CNN](https://github.com/SaiMohith/Python-Deep-Learning-/blob/master/DeepLearningLab3/Documentation/CNN.PNG)

**LSTM:** 

![LSTM](https://github.com/SaiMohith/Python-Deep-Learning-/blob/master/DeepLearningLab3/Documentation/LSTM.PNG)
 
**RNN:**

![RNN](https://github.com/SaiMohith/Python-Deep-Learning-/blob/master/DeepLearningLab3/Documentation/RNN.PNG)

If we look at the above screenshots, we can see the accuracies of the models. These are obtained running with the model using the same batch_size, maxlen, max_features etc. If we look at the accuracy obtained for three models, LSTM gave me the highest accuracy of 81.98%. CNN gave a accuracy of 79.99% which is not too bad compared to LSTM. RNN scored the accuracy of 78.42% which is mostly close to CNN but far less than LSTM. If we see LSTM has a good accuracy than other two models. But LSTM took more processing time than other two models. It’s probably because of the gates in the LSTM. If we consider the time as main thing, CNN works best than the other two models.

**Conclusion:**

CNN will be best suit for the IMDB dataset because of good accuracy and less processing time. LSTM, on other hand, has good accuracy (not a lot different than CNN) but takes more time to build and test. RNN has a good accuracy but less than other two models because it first translates and then aggregates which makes it slower than CNN. Considering all these factors, we can choose CNN as a best model for implementing the text classification on this dataset. 

**References:**
 
https://stackoverflow.com/questions/41322243/how-to-use-keras-rnn-for-text-classification-in-a-dataset

https://github.com/keras-team/keras/blob/master/examples/imdb_lstm.py

http://adventuresinmachinelearning.com/keras-tutorial-cnn-11-lines/

https://github.com/jiegzhan/multi-class-text-classification-cnn-rnn

https://machinelearningmastery.com/sequence-classification-lstmrecurrent-neural-networks-python-keras/

https://datascience.stackexchange.com/questions/11619/rnn-vs-cnn-at-ahigh-level
