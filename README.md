# Iris Species Classification 🌸

A machine learning classification project that compares multiple algorithms to predict the species of Iris flowers using the built-in Iris dataset from Scikit-learn.

## 📌 Project Overview

The objective of this project is to classify an Iris flower into one of three species based on four flower measurements:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

The project follows a complete machine learning workflow, including data exploration, visualization, preprocessing, model training, evaluation, cross-validation, and prediction.

## 🌸 Iris Flower Gallery

The following photographs show the three Iris species used in this classification project.

| Iris Setosa | Iris Versicolor | Iris Virginica |
|---|---|---|
| ![Iris Setosa](https://commons.wikimedia.org/wiki/Special:FilePath/Wild_iris_flower_iris_setosa.jpg?width=400) | ![Iris Versicolor](https://commons.wikimedia.org/wiki/Special:FilePath/Iris_versicolor_FWS.jpg?width=400) | ![Iris Virginica](https://commons.wikimedia.org/wiki/Special:FilePath/Iris_virginica.jpg?width=400) |

*These photographs are included for educational and presentation purposes. They are not used as model input features.*

### Photo Credits

- Setosa: [U.S. Fish and Wildlife Service](https://commons.wikimedia.org/wiki/File:Wild_iris_flower_iris_setosa.jpg) (Public Domain).
- Versicolor: [U.S. Fish and Wildlife Service](https://commons.wikimedia.org/wiki/File:Iris_versicolor_FWS.jpg) (Public Domain).
- Virginica: [Frank Mayfield](https://commons.wikimedia.org/wiki/File:Iris_virginica.jpg) (CC BY-SA 2.0).

## 📊 Dataset Information

- **Dataset:** Iris Dataset
- **Source:** Scikit-learn built-in dataset
- **Total Samples:** 150
- **Features:** 4
- **Classes:** 3

### Target Classes

1. Setosa
2. Versicolor
3. Virginica

No separate dataset download is required.

## 🤖 Machine Learning Models

Six classification algorithms are evaluated using different parameter configurations.

| Model | Parameters Tested |
|---|---|
| Logistic Regression | C = 0.1, 1, 10 |
| K-Nearest Neighbors (KNN) | n_neighbors = 3, 5, 7 |
| Decision Tree | max_depth = 2, 3, 5 |
| Random Forest | n_estimators = 50, 100, 200 |
| Support Vector Machine (SVM) | C = 0.1, 1, 10 |
| Gaussian Naive Bayes | var_smoothing = 1e-9, 0.001, 0.1 |

**Total Models:** 6 algorithms  
**Total Configurations:** 18

Feature scaling is applied to Logistic Regression, KNN, and SVM using pipelines. The other models are trained without feature scaling.

## 🔄 Project Workflow

1. Load the Iris dataset.
2. Explore the dataset structure and features.
3. Perform Exploratory Data Analysis (EDA).
4. Visualize feature distributions and relationships.
5. Preprocess the data.
6. Split the dataset into training and testing sets (80/20).
7. Train multiple classification models.
8. Evaluate model performance.
9. Compare all model configurations.
10. Perform 5-fold stratified cross-validation.
11. Analyze the confusion matrix.
12. Predict the species of a new flower sample.

The train-test split uses `random_state=42` and stratification to maintain class proportions.

## 📈 Evaluation Metrics

The models are evaluated using:

- **Accuracy:** Overall percentage of correct predictions.
- **Precision (Macro):** Average precision across all classes.
- **Recall (Macro):** Average recall across all classes.
- **F1-Score (Macro):** Balance between precision and recall.

Five-fold stratified cross-validation is also used to assess model performance and stability.

## 🏆 Results

Based on the recorded notebook results:

| Evaluation | Best Model | Performance |
|---|---|---|
| Test Set | Logistic Regression (C=10) | 100% Accuracy |
| Cross-Validation | KNN (n_neighbors=3) | 96.67% Mean Accuracy |

The test set contains only 30 samples, so the perfect test accuracy should be interpreted with this relatively small sample size in mind.

Detailed comparison tables and evaluation results are available in the notebook.

## 🛠️ Technologies Used

- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 🚀 How to Run

### Google Colab

1. Open the notebook from this repository.
2. Upload it to [Google Colab](https://colab.research.google.com/) if needed.
3. Run all cells from top to bottom.

### Run Locally

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Iris-Species-Classification.git
cd Iris-Species-Classification
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Iris_Species_Classification.ipynb` and run the cells.

## 📁 Repository Structure

```text
Iris-Species-Classification/
│
├── Iris_Species_Classification.ipynb
└── README.md
```

## 🎯 Learning Outcomes

- Understanding classification problems.
- Performing exploratory data analysis.
- Visualizing dataset features.
- Training multiple machine learning algorithms.
- Applying feature scaling using pipelines.
- Evaluating classification models.
- Using cross-validation.
- Making predictions on new data.

## 👨‍💻 Author

**Saikat Talukder**  
CSE Student | Metropolitan University, Bangladesh

- GitHub: [SaikatTalukder7](https://github.com/SaikatTalukder7)
- Portfolio: [saikattalukder7.vercel.app](https://saikattalukder7.vercel.app/)

---

*This project was completed as part of an academic Artificial Intelligence Lab assignment.*
