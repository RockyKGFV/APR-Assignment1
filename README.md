# APR-Assignment1

# T20 Cricket Ball-by-Ball Prediction 🏏  

This project analyzes T20 International cricket **ball-by-ball data** to build machine learning models that predict whether a match will be successfully chased.  

## 📂 Dataset
- Source: `ball_by_ball_it20.csv`  
- Key columns: `Batter`, `Bowler`, `Over`, `Ball`, `Runs`, `Wickets`, `Target Score`, `Chased Successfully`  

## ⚙️ Steps
1. **Data Cleaning & Exploration**  
   - Handled categorical/numeric features  
   - Explored distributions and balance of target variable  

2. **Preprocessing**  
   - One-hot encoding for categorical features  
   - SMOTE for handling class imbalance  

3. **Models Implemented**
   - Logistic Regression  
   - K-Nearest Neighbors (KNN)  
   - Random Forest  
   - XGBoost  

4. **Evaluation Metrics**
   - Accuracy  
   - ROC-AUC  
   - Precision, Recall, F1-Score  
   - Confusion Matrix  
   - Precision-Recall Curve  

5. **Model Comparison**
   - Compiled results into a summary table  
   - Selected best model based on ROC-AUC and PR AUC  

## 📊 Results
| Model               | Accuracy | ROC AUC | 
|----------------------|----------|---------|
| Logistic Regression  | 0.529603406097102       | 0.6025496113854767       |
| KNN                 | 0.842245      | 0.528718      | 
| Random Forest       | 0.902051        | 0.542194       | 
| XGBoost             |0.177432      | 0.603914      | 
  

## 🚀 How to Run
1. Open the notebook in Google Colab: [Colab Link](https://colab.research.google.com/drive/1INV_Lxhpu6HrgxHJhsWz_SfzlcN_2-PJ)  
2. Upload the dataset `ball_by_ball_it20.csv`  
3. Run cells step by step  

## 🛠️ Tools & Libraries
- Python 3  
- Pandas, NumPy  
- Scikit-learn  
- Imbalanced-learn (SMOTE)  
- XGBoost  
- Matplotlib / Seaborn  

## 📌 Future Improvements
- Add Deep Learning models (LSTM for sequence prediction)  
- Feature engineering (strike rates, economy, partnerships)  
- Hyperparameter tuning with GridSearchCV  

---

👨‍💻 **Author**: [Vishwas S (2201CS78)]  
📅 Project Date: !9/09/2025  
