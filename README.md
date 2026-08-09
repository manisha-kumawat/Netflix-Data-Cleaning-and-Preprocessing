# 🎬 Netflix Data Science Internship Projects

This repository contains the projects completed during my **Data Science Internship at Auspify Technologies**.

The projects focus on **Data Cleaning, Exploratory Data Analysis, Recommendation Systems, and Machine Learning Classification** using the Netflix Movies and TV Shows dataset.

---

## 👩‍💻 Developed By

**Manisha Kumawat**

---

## 🏢 Internship

**Auspify Technologies – Data Science Internship**

---

# 📂 Repository Structure

```text
Netflix-Data-Science-Projects
│
├── Task1- Data Cleaning & Preprocessing
│   ├── Task1_DataCleaning.ipynb
│   ├── cleaned_dataset.csv
│   └── README.md
│
├── Task-2 Exploratory Data Analysis (EDA)
│   ├── Task2_EDA.ipynb
│   ├── Graphs
│   └── README.md
│
├── Task-3 Recommendation System Analysis
│   ├── Task3_Recommendation_System.ipynb
│   └── README.md
│
├── Task5- Machine Learning Classification Model
│   ├── Task5_ML_Classification.ipynb
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   └── README.md
│
├── Dataset
│   └── netflix_titles.csv
│
├── requirements.txt
└── README.md
```

---

# 📌 Project Overview

This repository consists of four Data Science tasks performed using the Netflix Movies and TV Shows dataset.

---

# 🧹 Task 1 – Data Cleaning & Preprocessing

## 🎯 Objective

Prepare the raw Netflix dataset for further analysis by cleaning, transforming, and organizing the data.

## 🔄 Task Workflow

### Step 1: Import Dataset

The Netflix dataset was imported using Pandas.

### Step 2: Identify Missing and Duplicate Records

The dataset was checked for:

- Missing values
- Duplicate records
- Unique values
- Dataset structure

### Step 3: Handle Null Values and Inconsistent Formats

Missing values and inconsistent data formats were checked and handled appropriately.

### Step 4: Transform Categorical and Date Columns

Categorical and date-related columns were transformed into suitable formats for analysis.

### Step 5: Create Clean Dataset

After preprocessing, the cleaned dataset was saved as:

```text
cleaned_dataset.csv
```

## 🛠️ Skills Learned

- Pandas
- Data Cleaning
- Data Wrangling
- Feature Engineering
- Data Preprocessing

---

# 📊 Task 2 – Exploratory Data Analysis (EDA)

## 🎯 Objective

Analyze the cleaned Netflix dataset to discover patterns, trends, relationships, and useful insights.

## 🔄 Task Workflow

### Dataset Analysis

Performed:

- Dataset overview
- Statistical summary
- Data type analysis
- Unique value analysis

### Content Analysis

Analyzed:

- Movies vs TV Shows
- Top countries
- Rating distribution
- Top categories
- Release year distribution
- Director analysis
- Content added by year
- Content added by month
- Duration analysis

### Data Visualization

Created different visualizations using:

- Matplotlib
- Seaborn

A correlation heatmap was also created to understand relationships between numerical features.

## 🛠️ Skills Learned

- Exploratory Data Analysis
- Data Visualization
- Statistical Analysis
- Matplotlib
- Seaborn
- Data Interpretation

---

# 🎯 Task 3 – Recommendation System Analysis

## 🎯 Objective

Build a **Content-Based Recommendation System** that recommends similar Netflix titles based on their content information.

## 🔄 Task Workflow

### Step 1: Extract Relevant Content Features

Relevant information such as title-related content was selected for building the recommendation system.

### Step 2: Text Preprocessing

The selected text data was prepared for machine learning.

### Step 3: TF-IDF Vectorization

TF-IDF was used to convert text information into numerical feature vectors.

### Step 4: Calculate Content Similarity

**Cosine Similarity** was calculated between Netflix titles.

### Step 5: Generate Recommendations

A recommendation function was created to return similar titles for a selected movie or TV show.

Example:

```python
recommend_movies("Naruto")
```

The system generates similar Netflix titles based on content similarity.

## 🛠️ Skills Learned

- Recommendation Systems
- Natural Language Processing
- TF-IDF Vectorization
- Cosine Similarity
- Text Processing
- Machine Learning Basics

---

# 🤖 Task 5 – Machine Learning Classification Model

## 🎯 Objective

Build a Machine Learning classification model using the cleaned Netflix dataset to classify Netflix content into:

- 🎬 Movie
- 📺 TV Show

## 🔄 Task Workflow

### Step 1: Load Cleaned Dataset

The cleaned dataset generated during Task 1 was used for this task.

### Step 2: Feature Selection

Relevant features were selected for classification.

Example features include:

```text
release_year
rating
duration
```

The target variable is:

```text
type
```

### Step 3: Data Preprocessing

Categorical data was converted into numerical form using encoding techniques.

The duration feature was also transformed into a numerical representation where required.

### Step 4: Train-Test Split

The dataset was divided into training and testing data.

```text
80% → Training Data
20% → Testing Data
```

### Step 5: Machine Learning Model

A **Random Forest Classifier** was used to train the classification model.

```python
model = RandomForestClassifier(random_state=42)

model.fit(X_train, y_train)
```

### Step 6: Prediction

The trained model was used to predict whether a Netflix title belongs to the Movie or TV Show category.

```python
y_pred = model.predict(X_test)
```

### Step 7: Model Evaluation

The model was evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix

### Step 8: Feature Importance

Feature importance was analyzed to understand which features contributed most to the classification model.

## 📊 Model Evaluation

The project includes:

- Accuracy evaluation
- Precision
- Recall
- F1-score
- Confusion Matrix
- Feature Importance

### Confusion Matrix

The confusion matrix helps visualize correct and incorrect predictions made by the model.

### Feature Importance

Feature importance helps identify the features that contribute most to the classification predictions.

## 🛠️ Skills Learned

- Machine Learning Classification
- Random Forest
- Feature Selection
- Data Preprocessing
- Label Encoding
- Train-Test Split
- Model Evaluation
- Confusion Matrix
- Feature Importance
- Scikit-learn

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# 📊 Dataset

The projects use the:

**Netflix Movies and TV Shows Dataset**

The dataset contains information about Netflix movies and TV shows, including:

- Show ID
- Type
- Title
- Director
- Country
- Date Added
- Release Year
- Rating
- Duration
- Listed In

---

# 🚀 Key Features

### Task 1
- Data Cleaning
- Missing Value Analysis
- Duplicate Detection
- Data Transformation
- Date Processing
- Clean Dataset Creation

### Task 2
- Exploratory Data Analysis
- Statistical Analysis
- Data Visualization
- Trend Analysis
- Category Analysis
- Correlation Analysis

### Task 3
- Content-Based Recommendation
- Text Preprocessing
- TF-IDF
- Cosine Similarity
- Similar Movie Recommendations

### Task 5
- Machine Learning Classification
- Random Forest Classifier
- Feature Selection
- Model Training
- Prediction
- Accuracy Evaluation
- Confusion Matrix
- Feature Importance

---

# 📈 Project Outcomes

Through these projects:

- Cleaned and prepared the Netflix dataset for analysis.
- Performed detailed exploratory data analysis.
- Created meaningful visualizations and identified patterns.
- Developed a content-based recommendation system.
- Applied TF-IDF and cosine similarity for recommendations.
- Built a Random Forest classification model.
- Evaluated the classification model using multiple evaluation metrics.
- Gained practical experience in Python, Data Science, Machine Learning, and Recommendation Systems.

---

# 📦 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/manisha-kumawat/Netflix-Data-Science-Projects.git
```

## 2. Navigate to the Project

```bash
cd Netflix-Data-Science-Projects
```

## 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

## 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Then open the required task notebook.

---

# 📚 Future Improvements

Future improvements may include:

- 🔹 Hybrid Recommendation System
- 🔹 Personalized Recommendation System
- 🔹 Streamlit Web Application
- 🔹 Interactive Netflix Dashboard
- 🔹 Advanced Machine Learning Models
- 🔹 Deep Learning Recommendation Models
- 🔹 Real-Time Recommendation System

---

# 🏆 Internship Learning

This internship helped me gain practical experience in:

- Python Programming
- Pandas & NumPy
- Data Cleaning
- Data Visualization
- Exploratory Data Analysis
- Machine Learning
- Recommendation Systems
- Natural Language Processing
- Model Evaluation
- Git & GitHub

---

# ⭐ Acknowledgement

This project was completed as part of the **Data Science Internship Program at Auspify Technologies**.

I would like to thank the organization for providing the opportunity to gain practical experience and work on real-world Data Science tasks.

---

# 📬 Contact

## 👩‍💻 Manisha Kumawat

**GitHub:**  
https://github.com/manisha-kumawat

**LinkedIn:**  
https://www.linkedin.com/in/kumawatmanishakhemraj

---

⭐ If you found this project useful, consider giving it a Star!

Thank you for visiting my repository! 😊
