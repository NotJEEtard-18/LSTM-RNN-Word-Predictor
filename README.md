# 📖 Next Word Prediction using LSTM (Streamlit App)

A deep learning–based **Next Word Prediction** application built using **LSTM neural networks**, trained on William Shakespeare’s *Hamlet*.  
The model predicts the most probable next word for a given input text sequence and is deployed using **Streamlit** for an interactive web interface.

🚀 **Model Accuracy:** **86%**

---

## 🔥 Features

- 🔮 Predicts the **next word** based on input text
- 🧠 Trained using **LSTM with Early Stopping**
- 📚 Dataset based on **Shakespeare’s Hamlet**
- 🎛️ Interactive **Streamlit web application**
- ⚡ Fast and lightweight inference using a saved `.h5` model
- 📈 Clean preprocessing with tokenizer persistence

---

## 🧠 Model Overview

- **Architecture:** LSTM-based Recurrent Neural Network  
- **Embedding Layer:** Yes  
- **Optimizer:** Adam  
- **Loss Function:** Categorical Crossentropy  
- **Training Technique:** Early Stopping  
- **Accuracy Achieved:** **86%**

---

## 📂 Project Structure

```

├── app.py                  # Streamlit application
├── next_word_lstm.h5       # Trained LSTM model
├── tokenizer.pickle        # Saved tokenizer
├── hamlet.txt              # Training dataset
├── lstm_gru.ipynb          # Model training notebook
├── requirements.txt        # Project dependencies
└── README.md               # Project documentation

````

---

## ⚙️ Tech Stack & Libraries

- **Python**
- **TensorFlow / Keras**
- **NumPy**
- **NLTK**
- **Scikit-learn**
- **Streamlit**
- **Matplotlib**
- **TensorBoard**
- **Scikeras**

---

## 🛠️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/next-word-prediction-lstm.git
cd next-word-prediction-lstm
````

### 2️⃣ Create a Virtual Environment (Optional but Recommended)

```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

Then open your browser and navigate to:

```
http://localhost:8501
```

---

## 🧪 How It Works

1. User inputs a sequence of words
2. Text is tokenized using a pre-trained tokenizer
3. Sequence is padded to match model input length
4. LSTM model predicts the probability distribution
5. The word with the highest probability is returned

---

## ✨ Sample Input & Output

**Input:**

```
To be or not to
```

**Predicted Output:**

```
be
```

---

## 📊 Training Details

* Dataset cleaned and tokenized
* Input sequences generated using n-gram modeling
* Padding applied to maintain uniform input length
* Model trained until convergence with Early Stopping
* Best-performing model saved for deployment

---

## 🚀 Future Enhancements

* 🔁 Multi-word prediction
* 📚 Larger and diverse datasets
* 🤖 Transformer-based language models
* 🌐 Cloud deployment (AWS / HuggingFace Spaces)
* 📱 Mobile-friendly UI

---

## 👨‍💻 Author

Developed with ❤️ by **Shubham Kumar Jha**

---
