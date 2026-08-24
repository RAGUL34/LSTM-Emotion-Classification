# LSTM Emotion Classification

A deep learning project that uses an **LSTM (Long Short-Term Memory)** neural network to classify text into different emotions.

## 📌 Project Overview

This project implements an LSTM-based text classification model using TensorFlow and Keras. The model processes text data from the **dair-ai Emotion dataset**, converts text into numerical sequences using tokenization, and predicts the emotion expressed in the input text.

## 🧠 Emotions

The project works with six emotion categories:

* Sadness
* Enjoy
* Love
* Anger
* Fear
* Surprise

## 🛠️ Technologies Used

* Python 3.11
* NumPy
* TensorFlow
* Keras
* Hugging Face Datasets
* LSTM
* Tokenization
* Text Sequence Padding

## ⚙️ Model Architecture

The model consists of:

1. Embedding Layer
2. LSTM Layer
3. Dropout Layer
4. Dense Layer with ReLU activation
5. Dropout Layer
6. Output Dense Layer with Softmax activation

The model uses the **Adam optimizer** and **Sparse Categorical Crossentropy** loss.

## 📊 Dataset

The project uses the `dair-ai/emotion` dataset from Hugging Face. The dataset is divided into:

* Training: 16,000 samples
* Validation: 2,000 samples
* Testing: 2,000 samples

## 🔄 Data Preprocessing

The text data is processed using:

* Keras Tokenizer
* Vocabulary size of 12,000
* Out-of-vocabulary token handling
* Conversion of text into sequences
* Padding/truncating sequences to a maximum length of 60

## 🏋️ Training

The model was trained with:

* Batch Size: 64
* Epochs: 5
* Embedding Dimension: 100
* LSTM Hidden Dimension: 128
* Maximum Sequence Length: 60

## 📈 Results

The final test results from the notebook are:

* **Test Loss:** 1.5595
* **Test Accuracy:** 34.75%

The current implementation can be further improved through better preprocessing, hyperparameter tuning, class-label handling, and additional training.

## 🔮 Prediction

The notebook includes a prediction function that accepts new text and returns:

* Predicted emotion
* Sentiment
* Confidence score

For example:

`I am feeling very great today.`

The model predicted **enjoy** with a confidence of **33.61%** in the demonstrated example.

## 📁 Project Structure

```text
LSTM-Emotion-Classification/
│
├── LSTM_dair_dataset.ipynb
├── README.md
└── requirements.txt
```

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/LSTM-Emotion-Classification.git
cd LSTM-Emotion-Classification
```

### 2. Install dependencies

```bash
pip install numpy tensorflow datasets
```

### 3. Open the notebook

```bash
jupyter notebook
```

Open:

```text
LSTM_dair_dataset.ipynb
```

Run the cells sequentially.

## 🎯 Future Improvements

* Improve model accuracy
* Train for more epochs
* Tune LSTM and embedding parameters
* Add confusion matrix and classification report
* Improve emotion-to-sentiment mapping
* Deploy the model as a web application

## 👨‍💻 Author

**Ragul S**

GitHub: https://github.com/RAGUL34
