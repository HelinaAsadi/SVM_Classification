# SVM Classification
## README under construction
### Using Support Vector Classifiers with linear, polynomial, and RBF kernels to do classification on both a synthetic dataset and the Wisconsin Breast Cancer dataset

This project consists of 2 phases:  
* phase1; works on linearly inseparable synthetic data.  
* phase2; works on the famous [Wisconsin Breast Cancer dataset](https://www.instagram.com/stories/procreate/4053335037499016817?utm_source=ig_story_item_share&dmpr=MW5xYmk0ZGZsYjk1cg==)

Each phase consist of 4 main parts:
1. Preprocessing: making a dataframe of the dataset, inspecting data, cheking for missing values and duplicate records, separating features from target classes, splitting to trai and test sets, normalizing wit Z-score
2. Training Models: Using SVC class from sklearn.svm to train 3 Support Vector Classifiers with linear, polynomial, and rbf kernels(default hyperparameters). Then making predictions for the test set and visualizing decision boudaries by predictig for the grid and plotting predictions(only for the 2-D Dataset).
3. Evaluation: Calculating precision, accuracy, recall, F1score, and confusion matrix for the 3 classifiers and making predictions.
4. Tuning hyperparameters: tweaking hyperparameters to experience with their effect and to find the best combo for polynomial and rbf kernel models. making functions to take input values as hyperparameters and then plotting the decision boundary(for the 2-D models), or using first two features to visualize classes and predictions(for the breast cancer dataset)
<br>

### Phase 1; Synthetic data
2-D Dataset created with sklearn's make_circles() function:
<img width="1136" height="816" alt="Screenshot (1881)" src="https://github.com/user-attachments/assets/92057f62-8b5f-46c8-ab87-8697efddd4d8" />
<br>
<br>
Visualizing decision boundaries for the three classifiers after model training and making predictions for the test set:
<img width="2256" height="558" alt="Screenshot (1882)" src="https://github.com/user-attachments/assets/4c18e8cf-4707-44d0-a65f-070e396b45cb" />
<br>
<br>
Evualation metrics and confusion matrices:
<img width="782" height="134" alt="Screenshot (1883)" src="https://github.com/user-attachments/assets/d9334ab0-dd00-4356-9993-50ee0632a097" />
<img width="2051" height="593" alt="Screenshot (1884)" src="https://github.com/user-attachments/assets/03b1730f-5c14-4954-a12e-11f7d3c3eb7c" />
<br>
<br>
**Important observation about the polynomial kernel**
The default pair of degree ad coefficient, 3 and 0 respectively, performs poorly on this dataset; It classifies almost every data point as positive.
But great improvement is seen when degree is set to 2, or when coefficient is set to 1 (with degree=3) so the models counts for the quadratic nature of the circle shaped classes. To be specific, accuracy increases from 0.55 to 0.99 in both later cases.
<img width="1412" height="960" alt="Screenshot (1886)" src="https://github.com/user-attachments/assets/c41da107-b349-4044-9566-35f034fea35d" />
<img width="1497" height="980" alt="Screenshot (1887)" src="https://github.com/user-attachments/assets/e6c3bf01-f092-49cd-95c3-29ff8e41661f" />
<img width="1473" height="956" alt="Screenshot (1889)" src="https://github.com/user-attachments/assets/56409251-fcaf-4f25-a858-25254252cc73" />
<br>
<br>
For the rbf kernel, we can see how too low values for gamma results in underfittng(the infulence of individual data points extends too far):
<img width="1536" height="964" alt="Screenshot (1890)" src="https://github.com/user-attachments/assets/3133b13c-5518-4550-a1fd-d8838325777e" />
<br>
And we also see how too high values for gamma results in overfitting(the model gets too biased):
<img width="1572" height="971" alt="Screenshot (1891)" src="https://github.com/user-attachments/assets/25d1b434-6dd4-4aaa-9018-fb14d0bba9cf" />

<br>
<br>

### Phase 2; Diagnostic Breast Cancer Dataset
**In this dataset Benign cases are set to 1 and Malignant cases to 0.**
Histograms of features demonstrate the presence of anomalies and also the need to normalize the data:
<img width="2000" height="1071" alt="Screenshot (1899)" src="https://github.com/user-attachments/assets/22277aa1-b133-4ecd-9916-e6b01aea014d" />

<br>
<br>

Evaluation metrics, confusion matrices, and their comparison for the classifiers:
**Due to the nature of the dataset and the problem, extra attention must be paid to the models' performance when it comes to correctly predicting malignant cases (false negatives could have devastating consequences in real-world applications).**
**To evaluate this criterion, the recall of malignant cases was also calculated, indicating the proportion of actual malignant cases that were correctly predicted.**
**The polynomial model fails to meet this expectation, with a recall score of 0.76, compared to 0.97 for both the linear and RBF models. This issue is later mitigated through hyperparameter tuning.**

<br>
<br>
<img width="1809" height="593" alt="Screenshot (1896)" src="https://github.com/user-attachments/assets/76e9f142-44a7-4b80-baf9-613c5ec00194" />
<br>
<br>
<img width="2016" height="584" alt="Screenshot (1897)" src="https://github.com/user-attachments/assets/1f1e8b97-069d-4b02-95fe-590862af5cde" />
<br>
<br>
<img width="1854" height="863" alt="Screenshot (1898)" src="https://github.com/user-attachments/assets/09c007bf-0644-4ab5-b33b-e070e25e21de" />
<br>
<br>

**while tuning hyperparameters, a 2-D scatter plot is demonstrated using first 2 features from test set to visualize correct and false predictions for both benign and malignant cases.**
<br>
Best combination of hyper parameters for polynomial kernel:
- C=20, gamma=scale, degree=0, coef=0
- C=1, gamma=0.1, degree=0, coef=0
- C=1, gamma=scale, degree=2, coef=1
all achieved accuracy of 0.982<br>
<br>

**reducing false predictions of malignants to 1 case:**
<img width="1369" height="1028" alt="Screenshot (1901)" src="https://github.com/user-attachments/assets/80111d45-b836-4f09-931e-0fc26d7130ce" />
<br>
<br>
Best combos of hyperparameters for RBF classifier:
the defaults perform the best: C=1 and gamma=scale or 0.01, with accuracy of 0.982:
<img width="1379" height="1028" alt="Screenshot (1902)" src="https://github.com/user-attachments/assets/ce6bb318-57ca-47d1-8109-82a6c34f23f3" />
<br>
<br>
<br>
<br>
<br>
**to dos for later:**
- [ ] highlight and visualize support vectors and see if you can decrease the number while maintaining accuracy.
- [ ] use cross validation
- [ ] explore gridSearchCV
- [x] observe and explain overfitting / underfitting
- [ ] Analyze feature selection or dimensionality reduction as an optional extension.
