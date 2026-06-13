# Twitter Sentiment Analysis

## 📌 Project Overview

This project performs **Sentiment Analysis on Twitter Data** using Natural Language Processing (NLP) and Machine Learning techniques. The goal is to classify tweets into three sentiment categories — **Positive**, **Neutral**, and **Negative** — based on their textual content.

This project was developed as part of the **Oasis Infobyte Internship Program (Task 3)**.

---

## 📁 Project Structure

```
project-3/
│
├── Task_3.ipynb              # Main Jupyter Notebook with complete analysis
├── required_csv/
│   └── Twitter_Data.csv      # Dataset used for training and evaluation
├── images/
│   ├── viz_1.png             # Sentiment Distribution Plot
│   └── viz_2.png             # Confusion Matrix Heatmap
├── video/
│   └── 2026-06-13 06-01-38.mp4   # Project demo video
└── README.md                 # Project documentation
```

---

## 📊 Dataset

- **Source**: `Twitter_Data.csv`
- **Size**: 162,980 tweets
- **Columns**:
  | Column | Description |
  |---|---|
  | `clean_text` | Pre-cleaned tweet text |
  | `category` | Sentiment label (-1.0 = Negative, 0.0 = Neutral, 1.0 = Positive) |

- **Missing Values**: 4 missing in `clean_text`, 7 missing in `category` — all removed during preprocessing.
- **After Cleaning**: 162,969 records (duplicates and null values removed).

---

## 🔧 Methodology

### 1. Data Loading & Exploration
- Loaded the dataset using **Pandas**.
- Explored the dataset shape, data types, and checked for missing values.

### 2. Data Preprocessing
- **Removed missing values** (`dropna`) and **duplicate rows** (`drop_duplicates`).
- Renamed columns to `text` and `sentiment` for clarity.

### 3. Feature Extraction
- Used **TF-IDF Vectorizer** (Term Frequency–Inverse Document Frequency) to convert text data into numerical feature vectors.
- Configuration:
  - `stop_words='english'` — Removes common English stop words.
  - `max_features=5000` — Limits the vocabulary to the top 5,000 most important terms.
- Resulting TF-IDF matrix shape: **(162,969 × 5,000)**.

### 4. Model Training
- **Algorithm**: Multinomial Naive Bayes (`MultinomialNB`)
- **Train-Test Split**: 80% training, 20% testing (`test_size=0.2`, `random_state=42`)
- Trained the model on the TF-IDF transformed training data.

### 5. Evaluation
- Evaluated using **Accuracy Score**, **Classification Report**, and **Confusion Matrix**.

---

## 📈 Visualizations

### 1. Sentiment Distribution

This bar chart shows the distribution of tweets across the three sentiment classes in the dataset.

![Sentiment Distribution](images/viz_1.png)

**Key Observations:**
- The dataset has an **imbalanced distribution** — Positive tweets (1.0) form the majority class, followed by Neutral (0.0) and Negative (-1.0).
- The class imbalance directly impacts model performance, particularly for the minority (Negative) class.

---

### 2. Confusion Matrix

The confusion matrix provides a detailed view of the model's prediction performance across all three classes.

![Confusion Matrix](images/viz_2.png)

**Key Observations:**
- The model performs **best on Positive tweets** (high recall of 0.89), correctly identifying most positive sentiments.
- **Negative tweets** have high precision (0.86) but low recall (0.43), meaning the model is conservative in labeling tweets as negative — it misses many actual negative tweets.
- **Neutral tweets** show balanced performance with precision of 0.79 and recall of 0.64.

---

## 📋 Results

### Model Performance Summary

| Metric | Value |
|---|---|
| **Overall Accuracy** | **70.47%** |

### Detailed Classification Report

| Sentiment | Precision | Recall | F1-Score | Support |
|---|---|---|---|---|
| Negative (-1.0) | 0.86 | 0.43 | 0.58 | 7,152 |
| Neutral (0.0) | 0.79 | 0.64 | 0.70 | 11,067 |
| Positive (1.0) | 0.64 | 0.89 | 0.75 | 14,375 |
| **Macro Avg** | **0.76** | **0.65** | **0.67** | **32,594** |
| **Weighted Avg** | **0.74** | **0.70** | **0.69** | **32,594** |

### Sample Predictions

| Input Text | Predicted Sentiment |
|---|---|
| "I love this product" | Positive (1.0) ✅ |
| "This is the worst experience ever" | Negative (-1.0) ✅ |
| "The meeting was held today" | Neutral (0.0) ✅ |

---

## 💡 Recommendations

1. **Address Class Imbalance**:
   - Apply techniques such as **SMOTE** (Synthetic Minority Over-sampling Technique), **random oversampling**, or **class weight adjustments** to improve performance on the underrepresented Negative class.
   - Consider using **stratified sampling** more aggressively during train-test splits.

2. **Explore Advanced Models**:
   - Experiment with more sophisticated classifiers such as **Logistic Regression**, **Support Vector Machines (SVM)**, **Random Forest**, or **Gradient Boosting** for potentially higher accuracy.
   - Leverage deep learning models like **LSTM**, **BiLSTM**, or **Transformer-based models** (e.g., BERT, RoBERTa) for significantly improved sentiment classification.

3. **Enhance Feature Engineering**:
   - Incorporate **n-grams** (bigrams, trigrams) in TF-IDF to capture phrase-level sentiment patterns (e.g., "not good" vs "good").
   - Experiment with **Word2Vec**, **GloVe**, or **FastText** embeddings for richer semantic representations.
   - Add additional features like **tweet length**, **presence of exclamation marks**, **hashtag count**, and **emoji analysis**.

4. **Improve Text Preprocessing**:
   - Apply **lemmatization** instead of basic cleaning to normalize word forms more effectively.
   - Handle **negation** explicitly (e.g., "not happy" should be treated differently from "happy").
   - Consider domain-specific stop word lists tailored to Twitter data.

5. **Cross-Validation**:
   - Use **k-fold cross-validation** (e.g., 5-fold or 10-fold) instead of a single train-test split to get more reliable and robust performance estimates.

6. **Hyperparameter Tuning**:
   - Perform **Grid Search** or **Randomized Search** on the Naive Bayes smoothing parameter (`alpha`) and TF-IDF parameters to optimize model performance.

7. **Real-Time Deployment**:
   - Package the trained model into a **REST API** using Flask or FastAPI for real-time sentiment predictions.
   - Build a simple **web dashboard** to visualize live tweet sentiments.

---

## 🔍 Conclusions

1. **Multinomial Naive Bayes with TF-IDF** provides a solid baseline for Twitter sentiment analysis, achieving an overall accuracy of **70.47%** on the test set.

2. The model demonstrates **strong precision for negative tweets (0.86)** and **strong recall for positive tweets (0.89)**, indicating that it can reliably identify positive sentiments and is highly confident when predicting negative sentiments.

3. The **primary limitation** is the low recall for negative tweets (0.43), meaning the model **fails to detect more than half of the negative tweets**. This is largely attributable to the class imbalance in the dataset.

4. **TF-IDF with 5,000 features** effectively captures the most relevant textual patterns for sentiment classification, though there is significant room for improvement with more advanced feature extraction techniques.

5. The **weighted average F1-score of 0.69** suggests the model has moderate overall effectiveness, with room for improvement through better handling of class imbalance and more sophisticated modeling approaches.

6. Despite its simplicity, the Naive Bayes classifier serves as an **excellent starting point** and baseline for comparison with more complex models. Its training speed and interpretability make it valuable for rapid prototyping in sentiment analysis tasks.

7. For production-level sentiment analysis, transitioning to **pre-trained transformer models** (such as BERT fine-tuned on Twitter data) would likely yield substantial improvements in accuracy across all sentiment categories.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| **Python** | Programming language |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computing |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical data visualization |
| **Scikit-learn** | Machine learning (TF-IDF, Naive Bayes, metrics) |
| **Google Colab** | Development environment |

---

## 🚀 How to Run

1. **Clone this repository** or download the project files.
2. Ensure you have Python 3.x installed with the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Place `Twitter_Data.csv` in the `required_csv/` directory.
4. Open `Task_3.ipynb` in Jupyter Notebook or Google Colab.
5. Run all cells sequentially to reproduce the analysis.

---

## 👤 Author

Developed as part of the **Oasis Infobyte Data Science Internship Program**.

---
