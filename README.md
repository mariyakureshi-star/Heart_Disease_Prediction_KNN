❤️ Heart Disease Prediction using K-Nearest Neighbors (KNN)

📌 About the Project

Heart disease is one of the major health concerns, and early prediction can help in taking preventive measures.

In this project, I built a Machine Learning model using the K-Nearest Neighbors (KNN) algorithm to predict whether a person is likely to have heart disease based on different medical parameters.

I followed a complete Machine Learning workflow, including data exploration, preprocessing, model training, hyperparameter tuning, and performance evaluation.



📂 Dataset

The dataset contains medical records with various health-related features that can help in predicting heart disease.

Some important features include:

- Age of the patient
- Gender
- Chest pain type
- Resting blood pressure
- Cholesterol level
- Maximum heart rate achieved
- Exercise-induced angina
- Other medical attributes

The target column indicates whether a person has heart disease or not.

The dataset used in this project is included in the repository as `heart.csv`.

It contains medical information such as age, gender, chest pain type, blood pressure, cholesterol, maximum heart rate, and other health-related features used for predicting heart disease.



🛠️ Tools and Technologies Used

The following tools and libraries were used during this project:

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook



📊 Exploratory Data Analysis (EDA)

Before building the model, I performed Exploratory Data Analysis to understand the dataset and identify important patterns.

The following visualizations were created:

- Distribution of heart disease cases
- Age distribution analysis
- Correlation heatmap to understand feature relationships
- Chest pain type analysis with target variable
- Gender-wise comparison of heart disease cases
- K value vs Accuracy graph for model tuning

These visualizations helped in understanding the data before applying Machine Learning algorithms.



⚙️ Data Preprocessing

Before training the model, I prepared the data by performing the following steps:

- Removed duplicate records
- Separated input features and target variable
- Split the dataset into training and testing data
- Applied feature scaling using StandardScaler to improve KNN performance

---

🤖 Machine Learning Model

For prediction, I used the K-Nearest Neighbors (KNN) classification algorithm.

Since KNN performance depends on the value of K, I tested different K values ranging from 1 to 20 and compared their accuracy scores.

After evaluation, K = 6 provided the best performance.



📈 Model Performance

Algorithm Used: K-Nearest Neighbors (KNN)  
Best K Value: 6  
Final Accuracy:70.49%

The model performance was evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

The results show that the model can predict heart disease cases with a reasonable accuracy based on the given medical features.


👩‍💻 Author
Mariyaanam Kureshi
Data Science Enthusiast | Machine Learning Learner
🔗 GitHub: [mariyakureshi-star](https://github.com/mariyakureshi-star)




For future improvements and possible enhancements, refer to [Future_Improvements.md](Future_Improvements.md).
