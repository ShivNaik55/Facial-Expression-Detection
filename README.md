# 🎭 Facial Expression Detection

A real-time facial expression detection project built using **Python**, **OpenCV**, and **TensorFlow/Keras**.  
It classifies human emotions (like Happy, Sad, Angry, Surprise, etc.) using **Convolutional Neural Networks (CNNs)** trained on the **FER2013** dataset.

---

## 🚀 Features
- Detects faces using OpenCV Haar cascades or DNN.
- Classifies expressions in real-time from webcam input.
- Supports multiple emotions such as:
  - Happy 😀
  - Sad 😢
  - Angry 😠
  - Surprise 😮
  - Neutral 😐
- Implemented in Jupyter Notebook for clear step-by-step explanation.
- Can be extended for live video feed or integrated into other AI applications.

---

## 🧠 Technologies Used
- **Python 3.x**
- **OpenCV**
- **TensorFlow / Keras**
- **NumPy**
- **Matplotlib**
- **Pandas**
- **Scikit-learn**

---

## 📦 Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/Facial-Expression-Detection.git
   cd Facial-Expression-Detection
   ```

2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Open the Jupyter notebook:
   ```bash
   jupyter notebook "Facial_Expression_Detection.ipynb"
   ```

---

## 🧩 Dataset
This project uses the **FER2013** dataset — a popular open-source dataset for facial expression recognition.  
📁 You can download it from: [Kaggle - FER2013 Dataset](https://www.kaggle.com/datasets/msambare/fer2013)

---

## 📊 Model Overview
- Uses **Convolutional Neural Networks (CNN)** for emotion classification.
- Trained on grayscale images resized to `48x48`.
- Optimized using **Adam** optimizer and **categorical cross-entropy** loss.

---

## 🎥 Real-time Detection
Integrate the trained model with your webcam using OpenCV’s `VideoCapture()` to detect live facial expressions.

---

## 🧑‍💻 Author
**Shiv Nileshbhai Naik**  
B.E. in Computer Engineering | AI/ML Enthusiast  
GitHub: [@ShivNaik55](https://github.com/ShivNaik55)

---

## 🪪 License
This project is open-source under the **MIT License**.
