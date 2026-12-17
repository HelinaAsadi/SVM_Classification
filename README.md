# SVM Classification
## README under construction
### Using Support Vector Classifiers with linear, polynomial, and RBF kernels to do classification on both a synthetic dataset and the Wisconsin Breast Cancer dataset

This project consists of 2 phases:  
* phase1; works on linearly inseparable synthetic data (created with sklearn's make_circles() function).  
* phase2; works on the famous [Wisconsin Breast Cancer dataset](https://www.instagram.com/stories/procreate/4053335037499016817?utm_source=ig_story_item_share&dmpr=MW5xYmk0ZGZsYjk1cg==)

Each phase consist of 4 main parts:
1. Preprocessing:
2. Training Models:
3. Evaluation:
4. Tuning hyperparameters:


   
##notes to me:

**reminder of notes to cover:**

1. poly kernel perform suspicious, it classifies almost every data point as positive, and i think it has to do with the degree.

**to dos for later:**
1. highlight and visualize support vectors and see if you can decrease the number while maintaining accuracy.
2. use cross validation
3. explore gridSearchCV
4. observe and explain overfitting / underfitting
5. Analyze feature selection or dimensionality reduction as an optional extension.
