# SVM Classification
## README under construction
### Using Support Vector Classifiers with linear, polynomial, and RBF kernels to do classification on both a synthetic dataset and the Wisconsin Breast Cancer dataset

This project consists of 2 phases:  
* phase1; works on linearly inseparable synthetic data.  
* phase2; works on the famous [Wisconsin Breast Cancer dataset](https://www.instagram.com/stories/procreate/4053335037499016817?utm_source=ig_story_item_share&dmpr=MW5xYmk0ZGZsYjk1cg==)

Each phase consist of 4 main parts:
1. Preprocessing: making a dataframe of the dataset, inspecting data, cheking for missing values and duplicate records, separating features from target classes, splitting to trai and test sets, normalizing wit Z-score
2. Training Models: Using SVC class from sklearn.svm to train 3 Support Vector Classifiers with linear, polynomial, and rbf kernels(default hyperparameters). Then making predictions for the test set and visualizing decision boudaries by predictig for the grid and plotting predictions.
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
<img width="1572" height="1070" alt="Screenshot (1891)" src="https://github.com/user-attachments/assets/ca31b3bf-b26d-49e0-8f27-4c2a551fec23" />
<br>
<br>

##notes to me:

**reminder of notes to cover:**

1. poly kernel perform suspicious, it classifies almost every data point as positive, and i think it has to do with the degree.

**to dos for later:**
1. highlight and visualize support vectors and see if you can decrease the number while maintaining accuracy.
2. use cross validation
3. explore gridSearchCV
4. observe and explain overfitting / underfitting
5. Analyze feature selection or dimensionality reduction as an optional extension.
