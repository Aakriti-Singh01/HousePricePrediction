# House Price Prediction 

A machine learning project to predict house prices based on property features like area, number of rooms, location, and age. This project was completed as part of a data analytics internship and demonstrates a full ML pipeline: data exploration, cleaning, modeling, evaluation, visualization, and business insights.

---

## 🎯 Problem Statement

Real estate buyers and sellers often rely on guesswork or outdated comparisons to estimate a property’s fair value. This project builds a regression model that predicts house prices based on property features and identifies which features most strongly influence price.

---

## 📊 Dataset

- **Source**: [Housing Prices Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)  
- **Rows**: 545 houses  
- **Features**: 12 variables  
  - Numeric: `area`, `bedrooms`, `bathrooms`, `stories`, `parking`  
  - Binary (yes/no): `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `prefarea`  
  - Categorical: `furnishingstatus` (furnished, semi-furnished, unfurnished)  
- **Target**: `price`

---

## 🛠️ Tools & Technologies

- **Language**: Python 3.x  
- **Environment**: Jupyter Notebook  
- **Libraries**:
  - `pandas`, `numpy` – Data loading, cleaning, transformation  
  - `scikit-learn` – Linear Regression, Random Forest, train-test split, metrics  
  - `matplotlib`, `seaborn` – Visualization (histogram, heatmap, scatter plots)

---

## 🧠 Models Used

Two regression models were trained and compared:

1. **Linear Regression**
2. **Random Forest Regressor**

### Model Performance

| Model               | MAE (₹)      | RMSE (₹)     | R² Score |
|---------------------|-------------|-------------|----------|
| Linear Regression   | 970,043     | 1,324,507   | 0.6529   |
| Random Forest       | 1,014,947   | 1,399,769   | 0.6124   |

**Conclusion**: Linear Regression outperforms Random Forest on this dataset.

---

## 🔑 Key Insights

- **Most influential features**:
  1. **Area** (dominant factor)
  2. **Bathrooms**
  3. `airconditioning`, `parking`, `stories`, `bedrooms`
- Categorical features like `mainroad`, `guestroom`, and `prefarea` have relatively low impact on price.

- The best model (**Linear Regression**) explains about **65% of the variation** in house prices and is typically off by around **₹970,000**.

- **Surprising observation**: Random Forest performed slightly worse than Linear Regression, likely due to:
  - Mostly linear relationship between features and price.
  - Small dataset (545 samples) → Random Forest may overfit.

---

## 💡 Recommendation for Real Estate Business

- Use this model to:
  - Quickly estimate fair house prices.
  - Flag overpriced or underpriced listings.
- Focus on features with highest impact:
  - Prioritize **area** and **bathrooms** in marketing and renovation decisions to maximize property value.

---

## 📁 Project Structure

```text
HousePricePrediction_[YourName]/
  ├─ analysis.ipynb      # Complete Jupyter Notebook with all tasks
  ├─ Housing.csv         # Dataset used
  ├─ summary.pdf         # 1-page summary of findings
  └─ charts/
       ├─ price_histogram.png
       ├─ correlation_heatmap.png
       ├─ price_vs_area_regression.png
       └─ feature_importance_rf.png (optional)
```

---

## 🧪 How to Run

1. Clone or download this repository.
2. Install required packages:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

3. Open the notebook:

```bash
jupyter notebook analysis.ipynb
```

4. Run all cells to explore the full pipeline from data loading to insights.

---
