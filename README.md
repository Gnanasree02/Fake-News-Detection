# 📰 Fake News Detection System

## 📌 Overview
The Fake News Detection System is a Machine Learning-based application designed to classify news articles as **Real or Fake**.

The system analyzes the textual content of news using Natural Language Processing (NLP) techniques and predicts whether the given news is trustworthy or misleading.

It helps in reducing misinformation by providing quick and reliable predictions.

---

## 🎯 Features
- Detects whether news is **Real or Fake**
- Uses Machine Learning for accurate prediction
- Text preprocessing using NLP techniques
- Simple and user-friendly interface
- Fast and efficient classification
- Can be extended for real-time applications

---

## 🛠️ Tech Stack

**Frontend**
- HTML
- CSS

**Backend**
- Python (Flask)

**Machine Learning**
- Logistic Regression / Naive Bayes / Passive Aggressive (based on your model)

**Libraries Used**
- pandas  
- numpy  
- scikit-learn  
- nltk  
- joblib  

---

## 📊 Dataset
- Dataset contains labeled news articles (Real & Fake)
- Used for training and testing the model
- Preprocessed using NLP techniques like:
  - Tokenization  
  - Stopword removal  
  - TF-IDF Vectorization  

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Gnanasree02/Fake-News-Detection.git
cd Fake-News-Detection
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Application
```bash
python app.py
```

### 4. Open in Browser
```
http://127.0.0.1:5000/
```

---

## 🧠 How It Works
1. User enters news text  
2. Text is preprocessed (cleaning, tokenization)  
3. Converted into numerical format using TF-IDF  
4. Machine Learning model predicts the result  
5. Output displayed as:
   - Real News  
   - Fake News  

---

## 📁 Project Structure
```
Fake-News-Detection/
│── static/              # CSS files
│── templates/           # HTML pages
│── model/               # Trained ML model
│── dataset/             # Dataset files
│── app.py               # Flask application
│── requirements.txt     # Dependencies
│── README.md            # Documentation
```

---

## 📊 Output
- Input: News content  
- Output: Real or Fake classification  
- Fast prediction results  

---

## 🚀 Future Enhancements
- Real-time news API integration  
- Deep Learning models (LSTM, BERT)  
- Browser extension for fake news detection  
- Multi-language support  
- Improved UI/UX design  

---

## 👩‍💻 Author
**Gnanasree Arigala**  
B.Tech Computer Science Engineering  

---

## 📜 License
This project is developed for academic and educational purposes.
