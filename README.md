# Forest-Cover-Type-Prediction-Model

## About the Project

This project focuses on predicting the type of forest cover in a 30m × 30m land area using geographical and environmental features.

The dataset contains information about four wilderness areas in the Roosevelt National Forest, Northern Colorado. The aim is to classify each land area into one of seven forest cover types using machine learning algorithms.

## Dataset

- **Dataset:** Forest Cover Type Prediction
- **Source:** Roosevelt National Forest, Northern Colorado
- **Target Variable:** `Cover_Type`
- **Number of Records:** 15,120
- **Number of Features:** 54 (before feature engineering)
- **Number of Classes:** 7

## Algorithms Used

The following machine learning algorithms were implemented and compared:

1. Decision Tree Classifier
2. Random Forest Classifier
3. Extra Trees Classifier
4. XGBoost Classifier

## Project Workflow

1. **Data Loading:** Loaded the dataset using Pandas.
2. **Exploratory Data Analysis:** Examined the dataset, feature distributions, correlations and forest cover types.
3. **Data Preprocessing:** Removed unnecessary and constant columns and split the data into training and testing sets.
4. **Feature Engineering:** Created additional features using hydrology distances, elevation, hillshade, roadways and fire points.
5. **Model Building:** Trained four different classification algorithms.
6. **Hyperparameter Tuning:** Used RandomizedSearchCV to tune Random Forest, Extra Trees and XGBoost.
7. **Model Evaluation:** Compared the models using accuracy, precision, recall, Macro F1-score and cross-validation.
8. **Feature Importance:** Examined the important features of the selected model.

## Results

Extra Trees Classifier performed best among the models tested.

- **Test Accuracy:** 88.76%
- **Test Macro F1-score:** 88.55%
- **5-Fold Cross-Validation Macro F1-score:** 88.52%

The tuned Extra Trees model did not improve the results, so the original Extra Trees model was selected.

## Challenges Faced

Some of the challenges during the project included handling unnecessary soil type columns, creating useful features from the available data, dealing with overfitting in Decision Tree and finding a model that performed better on the test data.

Extra Trees was also explored as an additional algorithm beyond the ones covered in the syllabus.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook / Google Colab

## Conclusion

Through this project, I explored different machine learning algorithms and learned how preprocessing, feature engineering and hyperparameter tuning affect model performance. Comparing the models helped me understand their strengths and limitations and select Extra Trees as the best-performing model in this experiment.