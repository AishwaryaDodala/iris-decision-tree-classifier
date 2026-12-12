# <img src="https://raw.githubusercontent.com/twitter/twemoji/master/assets/svg/1f33c.svg" width="28" alt="Flower icon"> Iris Species Classifier

## <img src="https://raw.githubusercontent.com/twitter/twemoji/master/assets/svg/1f3af.svg" width="24" alt="Target icon"> Project Definition

This project builds a machine learning classification model that predicts Iris flower species from petal measurements using a Decision Tree classifier in Python. The script loads the dataset, splits it into training and testing sets, fits a Gini-impurity decision tree on petal dimensions, and serializes the trained model with `pickle` so it can be reused outside the training script[cite: 1].

---

## <img src="https://raw.githubusercontent.com/twitter/twemoji/master/assets/svg/1f4ca.svg" width="24" alt="Chart icon"> Dataset Overview

The workflow expects a CSV dataset at `data/Iris.csv` and focuses on petal measurements as predictive features:

* **Input Features:** `PetalLengthCm` and `PetalWidthCm`
* **Target Variable:** `Species`
* **Data Structure:** Loaded as a pandas DataFrame and converted into NumPy arrays prior to splitting and model training[cite: 1]

---

## <img src="https://raw.githubusercontent.com/twitter/twemoji/master/assets/svg/2699.svg" width="24" alt="Gear icon"> Methodology

1. **Data Loading:** Reads `data/Iris.csv` into a pandas DataFrame.
2. **Feature & Target Selection:** Extracts `PetalLengthCm` and `PetalWidthCm` as features and `Species` as the target label, then converts both into NumPy arrays.
3. **Train/Test Split:** Splits the dataset using `train_test_split` with `test_size=0.25` (75% training, 25% testing) and `random_state=42` for reproducibility.
4. **Model Training:** Initializes a `DecisionTreeClassifier` using `criterion='gini'` and trains it on `X_train` and `y_train`.
5. **Model Serialization:** Saves the fitted classifier to `../models/iris_species_classifier.pkl` using `pickle.dump`[cite: 1].

---

## <img src="https://raw.githubusercontent.com/twitter/twemoji/master/assets/svg/1f6e0.svg" width="24" alt="Tools icon"> Technology Used

* **Python 3** — Core programming language
* **NumPy** — Array representation of features and target labels
* **pandas** — CSV ingestion and tabular data selection
* **scikit-learn (`scikit-learn`)** — `train_test_split` and `DecisionTreeClassifier`
* **pickle** — Binary model serialization (`../models/iris_species_classifier.pkl`)[cite: 1]

---

## <img src="https://raw.githubusercontent.com/twitter/twemoji/master/assets/svg/1f4a1.svg" width="24" alt="Bulb icon"> Key Insights

* **Compact Feature Set:** Species classification is performed solely using petal length and petal width (`PetalLengthCm` and `PetalWidthCm`), omitting sepal features in this script.
* **Gini Split Criterion:** The model evaluates node splits using Gini impurity (`criterion='gini'`).
* **Reproducible & Portable Output:** Fixing `random_state=42` keeps the 75/25 train-test split consistent across runs, while exporting to `.pkl` separates training from downstream inference[cite: 1].

---

## <img src="https://raw.githubusercontent.com/twitter/twemoji/master/assets/svg/1f3c1.svg" width="24" alt="Checkered flag icon"> Conclusion

`iris_species_classifier.py` provides a straightforward, reproducible pipeline for training a Gini decision tree on Iris petal measurements and persisting the resulting model to disk via `pickle`. Adding evaluation metrics on `X_test` and `y_test` (such as accuracy or a classification report) and verifying relative file paths (`data/Iris.csv` and `../models/iris_species_classifier.pkl`) are natural next steps when integrating the model into an application[cite: 1].
