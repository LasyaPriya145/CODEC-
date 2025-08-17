# 🖊️ Handwritten Digit Recognizer using CNN (MNIST Dataset)

This project trains a **Convolutional Neural Network (CNN)** to recognize handwritten digits (`0–9`) from the **MNIST dataset**.  
The MNIST dataset contains **60,000 training** and **10,000 testing** grayscale images of handwritten digits (28x28 pixels).  

---

## 🚀 Features
- Loads and preprocesses the MNIST dataset
- Builds a CNN with TensorFlow/Keras
- Achieves **~98% accuracy** on test data
- Plots training/validation accuracy graph
- Saves trained model as `digit_recognizer.h5`

---

## 🛠️ Tech Stack
- **Language:** Python 3.9+  
- **Libraries:** TensorFlow/Keras, NumPy, Matplotlib  
- **Tools:** Jupyter Notebook / Anaconda  

---

## 📂 Project Structure
Handwritten-Digit-Recognizer/
│
├── Handwritten_Digit_Recognizer.ipynb # Jupyter Notebook version
├── handwritten_digit_recognizer.py # Python script version
├── digit_recognizer.h5 # Saved trained model (after running)
├── README.md # Project documentation


Create a Virtual Environment (Recommended with Anaconda)
conda create -n tf_env python=3.9 -y
conda activate tf_env

 Install Dependencies
pip install tensorflow matplotlib

 How to Run
Option 1: Run as Python Script
python handwritten_digit_recognizer.py

Option 2: Run in Jupyter Notebook
jupyter notebook


Open Handwritten_Digit_Recognizer.ipynb

Run cells step by step

📊 Results

Training accuracy reaches ~98% after 5 epochs

Test accuracy: 97–99% depending on run

Example Training Curve:

💾 Model Saving & Loading

The trained model is saved as digit_recognizer.h5.
You can load it later using:

from tensorflow.keras.models import load_model

model = load_model("digit_recognizer.h5")

🔮 Future Enhancements

Add Tkinter/Streamlit GUI for drawing digits live

Use data augmentation for better generalization

Deploy model as a Flask/Django web app
