# Wine Quality Prediction using Machine Learning

This project predicts the quality of red wine using machine learning techniques. It uses the Red Wine Quality Dataset and classifies wine samples into two categories:

- **Good Quality Wine**: `1`
- **Bad Quality Wine**: `0`

The classification model is built using a Random Forest Classifier and achieves an accuracy of **89.34%**.

## Project Workflow

1. Data collection
2. Data cleaning
3. Exploratory data analysis
4. Correlation analysis
5. Data preprocessing
6. Label binarization
7. Train-test split
8. Random Forest model training
9. Model evaluation
10. Prediction system

## Model Used

The project uses a **Random Forest Classifier**.

### Model Parameters

```python
n_estimators = 1000
random_state = 42
```

## Accuracy Achieved

The model achieved an accuracy of:

```text
89.34%
```

## Dataset

The dataset used in this project is the **Red Wine Quality Dataset**.

Place the dataset file inside the `data/` folder:

```text
data/winequality-red.csv
```

If the notebook contains a Google Colab path such as:

```python
"/content/winequality-red.csv"
```

replace it with the local project path:

```python
"data/winequality-red.csv"
```

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
Wine-Quality-Prediction/
+-- data/
|   +-- winequality-red.csv
+-- images/
|   +-- heatmap.png
|   +-- quality-countplot.png
+-- notebook/
|   +-- WineQualityPrediction_rbmlprjct.ipynb
+-- .gitignore
+-- README.md
+-- requirements.txt
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/yourusername/wine-quality-prediction-ml.git
cd wine-quality-prediction-ml
```

2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Run the notebook:

```text
notebook/WineQualityPrediction_rbmlprjct.ipynb
```

## Future Improvements

- Build a Flask or Streamlit web application
- Perform hyperparameter tuning
- Add better visualizations
- Deploy the model
- Save the trained model for future predictions

## Author

**Rohan Banerjee**
