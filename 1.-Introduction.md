## **Evaluation**

Submissions were evaluated using the multi-class logarithmic loss. Each product was labeled with one true category. For each product, a set of predicted probabilities (one for every category) is generated. The formula is then,

![image](https://user-images.githubusercontent.com/64944102/104884178-8da81200-592b-11eb-96ef-cd44e7b3b472.png)

where N is the number of products in the test set, M is the number of class labels, log is the natural logarithm, yij is 1 if observation i is in class j and 0 otherwise, and pij is the predicted probability that observation i belongs to class j.

## **Models**

In this project, we started off using six models, and found two to be the best. The figure below shows the original 6 tuned models that were implemented along with their individual training time. The computer used had 8GB RAM with a CPU architecture.

| **Model** | **Time** | **Log Loss** |
| ---- | ---- | ---- |
| K-means: | 5.12 minutes | 6.56481 |
| Random Forest: | 24.52 minutes | 0.56084 |
| **XGBoost:** | 40.25 minutes | 0.45369 |
| SVM: | 80.11 minutes | 0.56348 |
| KNN: | 42.32 minutes | 0.65560 |
| **Neural Network:** | 12.13 minutes | 0.46592 |

## **Best Models**

The two best models were XGBoost and NN, as it can be seen from the table above. However, to get better results the individual models were bagged to improve the stability of the results. Finally, to get the best answer an average of the bagged XGBoost and NN was taken.

| **Bagged Model** | **Log Loss** |
| ---- | ---- |
| **XGBoost:** | 0.44429 |
| **Neural Network:** | 0.45042 |
| **Average(XGBoost & NN)** | 0.43012 |

![image](https://user-images.githubusercontent.com/64944102/104883954-28ecb780-592b-11eb-91b3-b5fbc234dc20.png)