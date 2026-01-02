# 🐶 Dog Vision – Dog Breed Identification using Deep Learning

## 📌 Project Overview
Dog Vision is an end-to-end **deep learning computer vision project** that identifies the **breed of a dog from an image**.

The model is trained on the **Kaggle Dog Breed Identification dataset** using **Transfer Learning with MobileNetV2**.

This project demonstrates the complete workflow of a real-world deep learning project.

---

## 🎯 Problem Statement
Given an image of a dog, classify it into one of **120 dog breeds**.

---

## 🧠 Approach
- Used **MobileNetV2 (ImageNet pre-trained weights)** as the base model
- Applied **Transfer Learning**
- Added a custom softmax classification head
- Trained and validated the model using TensorFlow & Keras
- Saved the trained model using the **native `.keras` format**
- Reloaded the model for inference without retraining

---

## 🛠️ Tech Stack
- Python
- TensorFlow / Keras
- MobileNetV2
- Google Colab (GPU)
- Google Drive
- Kaggle Dataset

---

## 📊 Dataset
- Source: Kaggle – Dog Breed Identification
- Total classes: 120 dog breeds
- Dataset type: Real-world labeled image dataset

---

## 🔄 Project Pipeline
1. Image loading & preprocessing  
2. Transfer Learning using MobileNetV2  
3. Model training & validation  
4. Model saving & loading  
5. Prediction on unseen test images  

---

## 💾 Model Saving & Loading

```python
# Save model
model.save("dog_breed_mobilenetv2.keras")

# Load model
model = tf.keras.models.load_model("dog_breed_mobilenetv2.keras")
