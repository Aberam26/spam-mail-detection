# 📧 Spam Mail Detection using Machine Learning

A Machine Learning project that classifies SMS messages as **Spam** or **Ham (Not Spam)** using **TF-IDF Vectorization** and **Logistic Regression**. This project demonstrates the complete machine learning workflow, from data preprocessing and feature extraction to model training and prediction.

---

## 🚀 Features

- Detects whether an SMS message is **Spam** or **Ham**
- Text preprocessing and cleaning
- TF-IDF Vectorization for feature extraction
- Logistic Regression classification model
- Model and vectorizer saved using Pickle
- Interactive prediction with custom user input

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab
- Pickle

---

## 📂 Project Structure

```text
spam-mail-detection/
│── mail_data.csv
│── spam-mail-prediction.ipynb
│── spam_model.pkl
│── vectorizer.pkl
│── requirements.txt
│── README.md
│── .gitignore
└── images/
    └── prediction.png
```

---

## 🔄 Machine Learning Workflow

1. Load the SMS Spam Collection dataset
2. Clean and preprocess the text data
3. Convert labels (Spam/Ham) into numerical values
4. Split the dataset into training and testing sets
5. Transform text using TF-IDF Vectorization
6. Train a Logistic Regression model
7. Evaluate model performance
8. Predict whether new messages are Spam or Ham

---

## 📊 Dataset

This project uses the **SMS Spam Collection Dataset**, which contains labeled SMS messages categorized as:

- **Ham** – Legitimate messages
- **Spam** – Unwanted promotional or fraudulent messages

---

## 📦 Installation

### Clone the repository

```bash
git clone https://github.com/Aberam26/spam-mail-detection.git
```

### Navigate to the project folder

```bash
cd spam-mail-detection
```

### Install the required packages

```bash
pip install -r requirements.txt
```

### Open the notebook

Run the following notebook in **Google Colab** or **Jupyter Notebook**:

```text
spam-mail-prediction.ipynb
```

---

## 📸 Output

> Add your prediction screenshot here after creating the `images` folder.

```markdown
![Prediction](images/prediction.png)
```

---

## 📈 Future Improvements

- Develop a Streamlit web application
- Deploy the model to the cloud
- Improve accuracy using advanced ML algorithms
- Extend support to Email Spam Detection
- Build a REST API for real-time predictions

---

## 📌 Requirements

The required Python libraries are listed in `requirements.txt`.

---

## 👨‍💻 Author

**Mahes Aberam**

- GitHub: https://github.com/Aberam26

---

⭐ **If you found this project useful, consider giving it a star on GitHub!**