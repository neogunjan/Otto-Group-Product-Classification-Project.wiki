### Neural Network

A neural network is a type of machine learning algorithm that can be used for a variety of supervised and unsupervised problems. In our case, since the goal of the project was to classify a certain product to a class label, the neural network learned by analyzing the prelabeled training data. In terms of architecture, neural networks are composed of an input layer, hidden layers and an output layer. Within these layers there are plenty of other factors that determine the performance of the network. These hyperparameters are the number of neurons in a layer, the type of activation functions, dropout layers and more. These hyperparameters are listed further below. Each layer consists of simple processing nodes/neurons that are densely interconnected, and each node has a “weight” number assigned to it. During an active network, the nodes receive data on each connection and the weights are multiplied to it. Then a single number is produced by summing the resulting products together. Using a threshold, the network determines whether to send the information further along to another node. Ultimately during training, all the weights and thresholds are continuously adjusted with the training data. To find the optimal values for the weights and threshold, the loss would need to be minimized and the neural network performs to find a minimal loss value.

| **Hyperparameter** | **Value** |
| ---- | ---- | 
|Epochs | 35|
|Batch size | 128 |
|Optimizer | SGD |
|Learning rate | 0.054 |
|Momentum | 0.32 |
| 1st Layer | 505 Neurons |
| 2nd Layer | 152 Neurons |

Each layer had a dropout and batch normalization

To improve the NN model stability and accuracy (lower loss) the technique, model-averaging or bagging was introduced. Here a single NN model achieved a loss of 0.46830, after the 25 NN model was averaged, loss dropped to 0.45042.

![image](https://user-images.githubusercontent.com/64944102/104889903-74579380-5934-11eb-82dd-868abf029cd7.png)

The graph above shows the loss values for the training and validation sets that were split with the conventional 80/20 split for every epoch using a 5-fold cross validation. To avoid overfitting, epoch 35 was the best epoch for this architecture.


### XGBoost

XGboost is an ensemble machine learning algorithm that utilizes the gradient boosting framework. The models are trained in succession, where each new model seeks to fix errors of the previous iterations. The algorithm adds new trees that predict the residuals of previous iterations and are then combined with previous trees to make a stronger prediction. The gradient descent algorithm is used to minimize the loss when adding new models. The advantage of XGboost is regularization, which discourages overfitting and leads to better results.
The evaluation metric was set to logloss, and the parameters were chosen using cross validation. To further improve model stability and accuracy, bagging was applied to the data. A single run of the xgboost achieved a logloss of 0.45369 on the test-set and 10 bags further reduced the logloss to 0.44429.

| **Hyperparameter** | **Value** |
| ---- | ---- | 
| booster | "gbtree" | 
| objective | "multi:softprob" | 
| eval_metric | "mlogloss" | 
| eta | 0.1776858 | 
| max_depth | 14 | 
| gamma | 0.1417733 | 
| subsample | 0.82314 | 
| colsample_bytree | 0.6828399 | 
| min_child_weight | 33 | 
| max_delta_step | 7 | 
| nround | 270 | 


### Final Solution

Final solution was an average of the bagged Neural Network and bagged XGBoost predictions, improving the logloss score significantly.


