# Sentiment Analysis with Simple RNN
This project uses a Recurrent Neural Network (RNN) to predict sentiment from text data, featuring a real-time UI built with Streamlit.

## 🚀 How it Works
- **Embedding Layer:** Converts word indices into 128-dimensional dense vectors.
- **SimpleRNN:** Processes sequences of 500 words to capture temporal patterns.
- **Dense Layer:** Uses a Sigmoid activation to output a final probability.

## 🛠️ Setup & Installation
1. Install dependencies:
   ```bash
   pip install tensorflow streamlit numpy

   streamlit run main.py
