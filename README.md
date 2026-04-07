# 🌾 Crop Recommendation System using Machine Learning & Deep Learning

##  Overview
This project aims to recommend the most suitable crop based on soil nutrients and environmental conditions using Machine Learning and Deep Learning techniques. It helps farmers make data-driven decisions to improve crop yield and productivity.

---

##  Dataset
The dataset contains the following features:
- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Humidity
- pH
- Rainfall

The target variable is the recommended crop.

---

##  Methodology

1. Data Preprocessing:
   - Train-test split
   - Feature scaling (MinMaxScaler)
   - Label encoding

2. Models Implemented:
   -  Random Forest
   -  Naive Bayes
   -  Support Vector Machine (SVM)
   -  K-Nearest Neighbors (KNN)
   -  Artificial Neural Network (ANN)

3. Evaluation Metrics:
   - Accuracy
   - Precision
   - Recall
   - F1-Score
   - Cross-validation

---

##  Results

| Model | Accuracy |
|------|--------|
| Random Forest | **99.5%** |
| Naive Bayes | **99.5%** |
| SVM | 98.6% |
| KNN | 98.1% |
| ANN | 95.6% |

---

##  Key Findings

- Machine Learning models outperform Deep Learning models for tabular data
- Random Forest and Naive Bayes achieved the highest accuracy
- ANN performed well but was not optimal for this dataset
- Hybrid model (RF + ANN) did not improve performance

---

##  Model Evaluation

- Confusion Matrix used for class-wise analysis
- ROC Curve plotted for performance evaluation
- Cross-validation accuracy: **~99.43%**

---

##  Improvements Over Base Paper

- Improved accuracy from ~87% to **99.5%**
- Used better model selection (RF, NB instead of only ANN)
- Applied advanced evaluation metrics
- Added cross-validation for reliability
- Implemented and analyzed hybrid model

---

##  Limitations

- Dataset is clean and structured (may differ in real-world)
- Deep learning models are not ideal for tabular data
- Performance may vary with noisy or real-time data

---

##  Future Scope

- Integrate real-time IoT sensor data
- Use weather APIs for dynamic prediction
- Deploy as a web/mobile application
- Explore advanced models like XGBoost

---

##  Conclusion

This project demonstrates that selecting the right model based on data type is more important than using complex architectures. Random Forest proved to be the most effective model for crop recommendation.

---

##  Tech Stack

- Python
- Scikit-learn
- TensorFlow / Keras
- Pandas, NumPy
- Matplotlib

---

##  Author

Bhavneet Singh  
B.Tech CSE (AI/ML Project)

---

##  If you like this project
Give it a star ⭐ on GitHub!