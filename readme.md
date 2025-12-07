# House Price Prediction (California Housing Dataset)

This project builds a **Machine Learning pipeline** that predicts house prices using the California Housing dataset.
It includes:

* Automated **data preprocessing**
* **Stratified train-test split** based on median income categories
* **Pipeline creation** for numerical and categorical attributes
* Training a **Random Forest Regressor**
* Saving/loading model + pipeline for inference
* Automatic prediction from `input.csv` → saves results to `output.csv`

The project is implemented in **Python**, using **scikit-learn**, **pandas**, **NumPy**, and **joblib**.

---

## 📂 Project Structure

```
├── housing.csv            # Dataset (full data)
├── main.py                # Main script (training + inference)
├── model.pkl              # Saved model (auto-generated after training)
├── pipeline.pkl           # Saved preprocessing pipeline
├── input.csv              # Auto-generated test data for inference
├── output.csv             # Auto-generated predictions
└── README.md
```

---

##  How the Project Works

This project uses **one script (`main.py`)** for both:

### ✔ Training Mode

Runs **only when model.pkl does NOT exist**.

Steps:

1. Loads `housing.csv`
2. Creates income-based category bins using `pd.cut`
3. Performs **StratifiedShuffleSplit** to maintain income distribution
4. Saves test data as `input.csv`
5. Splits dataset into:

   * `housing_features`
   * `housing_labels`
6. Builds a preprocessing pipeline:

   * Numerical: Imputer (median) + StandardScaler
   * Categorical: OneHotEncoder
7. Trains **Random Forest Regressor**
8. Saves:

   * `model.pkl`
   * `pipeline.pkl`
9. Prints: **“Model is trained. Congrats!”**

---

### ✔ Inference Mode

Runs **when model.pkl exists**.

Steps:

1. Loads `model.pkl` and `pipeline.pkl`
2. Reads `input.csv` (created during training)
3. Transforms input using pipeline
4. Predicts house values
5. Saves results to `output.csv`
6. Prints:
   **"Inference is complete, results saved to output.csv Enjoy!"**

---

##  Machine Learning Pipeline

### **Numerical Features**

* Missing value imputation (median)
* Standard scaling

### **Categorical Features**

* One-Hot Encoding (ignores unknown categories)

### **Model Used**

* **RandomForestRegressor**

  * Works well for structured tabular datasets
  * Handles non-linear relationships
  * Robust to outliers

---

##  Requirements

Install the dependencies using:

pip install pandas numpy scikit-learn joblib

---

##  How to Run

### **1. Training the Model**

Make sure `housing.csv` is present in the project folder.

Then run:

```bash
python main.py
```

This will:

* Train the pipeline + model
* Save `model.pkl` and `pipeline.pkl`
* Create `input.csv` (test data)

---

### **2. Running Predictions**

After training, run the script again:

```bash
python main.py
```

It will:

* Load existing model + pipeline
* Read `input.csv`
* Generate predictions
* Save them to `output.csv`

---

## Output

The file `output.csv` will contain:

| Feature | ... | median_house_value |
| ------- | --- | ------------------ |
| input…  |     | predicted value    |


---

## Contribution

Feel free to open issues or add improvements via pull requests!

---

## Contact

For questions or help, reach out anytime — I’m happy to assist!