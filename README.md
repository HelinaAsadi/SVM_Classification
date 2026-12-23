# SVM Classification
## README under construction
### Using Support Vector Classifiers with linear, polynomial, and RBF kernels to do classification on both a synthetic dataset and the Wisconsin Breast Cancer dataset

This project consists of 2 phases:  
* phase1; works on linearly inseparable synthetic data.  
* phase2; works on the famous [Wisconsin Breast Cancer dataset](https://www.instagram.com/stories/procreate/4053335037499016817?utm_source=ig_story_item_share&dmpr=MW5xYmk0ZGZsYjk1cg==)

Each phase consist of 4 main parts:
1. Preprocessing: making a dataframe of the dataset, inspecting data, cheking for missing values and duplicate records, separating features from target classes, splitting to trai and test sets, normalizing wit Z-score
2. Training Models: Using sklearn to train 3 Support Vector Classifiers with linear, polynomial, and rbf kernels. Then making and saving predictions for the test set and visualizing decision boudaries by predictig for the grid and plotting predictions.
3. Evaluation:
4. Tuning hyperparameters:
<br>
<br>
<br>

### Phase 1; Synthetic data
2-D Dataset created with sklearn's make_circles() function:
<img width="1136" height="816" alt="Screenshot (1881)" src="https://github.com/user-attachments/assets/92057f62-8b5f-46c8-ab87-8697efddd4d8" />
<br>
Visualizing decision boundaries for the three classifiers after model training and making predictions for the test set:
<img width="2256" height="558" alt="Screenshot (1882)" src="https://github.com/user-attachments/assets/4c18e8cf-4707-44d0-a65f-070e396b45cb" />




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
