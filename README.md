<div align="center">

# 🌿 AI-Based Plant Disease Detection System

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow"/>
  <img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras"/>
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV"/>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Early%20Development-orange?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/badge/Timeline-Dec%202025%20–%20Feb%202026-blue?style=flat-square" alt="Timeline"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome"/>
</p>

</div>

---

## About the Project

Crop diseases cause major losses every year, and they often go unnoticed until the damage is already done. **AI-Based Plant Disease Detection System** is an intelligent web application that helps farmers catch these diseases **early**.

Just upload a photo of a plant leaf 📸 and a trained **Convolutional Neural Network (CNN)** analyzes it, predicts the disease, and gives **preventive suggestions and crop-care recommendations** so action can be taken right away.

The interface is kept **simple and user-friendly**, so even non-technical users can operate it with ease. 🧑‍🌾

> ⚠️ **Note:** This project is in its **early development stages**. Features and the model are actively being improved.

---

## Features

| Feature | Description |
|:--|:--|
| 🔐 **User Authentication** | Secure signup and login system |
| 🤖 **AI-Powered Detection** | CNN model identifies diseases from leaf images |
| ⚡ **Real-Time Prediction** | Get results within seconds of uploading |
| 💊 **Prevention Suggestions** | Actionable crop-care and treatment tips |
| 🖼️ **Image Processing Pipeline** | Automatic resizing and normalization of uploads |
| 🌐 **Web-Based Interface** | Works right from the browser, no installs for users |
| 🏷️ **Multi-Class Classification** | Detects multiple diseases across several crops |

---

##  Supported Diseases

<div align="center">

| 🍎 Apple | 🍒 Cherry | 🌽 Corn | 🥔 Potato | 🌾 Rice | 🍅 Tomato |
|:--:|:--:|:--:|:--:|:--:|:--:|
| Apple Scab | Powdery Mildew | Northern Leaf Blight | Early Blight | Brown Spot | Early Blight |
| Black Rot | | | Late Blight | | |

✅ **Healthy crop detection** included &nbsp;•&nbsp; ➕ *More classes coming soon...*

</div>

---

## 📸 Screenshots

<div align="center">

| 🔐 Login | 📝 Sign Up |
|:--:|:--:|
| <img src="assets/img1.png" alt="Login Page" width="400"/> | <img src="assets/img2.png" alt="Signup Page" width="400"/> |
 
| 🏠 Dashboard | 📤 Image Upload |
|:--:|:--:|
| <img src="assets/img3.png" alt="Dashboard" width="400"/> | <img src="assets/img4.png" alt="Upload Page" width="400"/> |
 
| 📊 Image Selection | 💊 Results |
|:--:|:--:|
| <img src="assets/img5.png" alt="Result Page" width="400"/> | <img src="assets/img6.png" alt="Prevention Suggestions" width="400"/> |

</div>

---

##  Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**📚 Frameworks & Libraries**

![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Pillow](https://img.shields.io/badge/Pillow-3776AB?style=flat-square&logo=python&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)

| Technology | Role |
|:--|:--|
| **Python** | Backend logic and AI integration |
| **Flask** | Web framework and routing |
| **TensorFlow / Keras** | Building and running the CNN model |
| **NumPy** | Numerical computations |
| **OpenCV** | Image processing |
| **Pillow (PIL)** | Image handling |
| **Matplotlib** | Visualization of training results |
| **HTML / CSS / JavaScript** | Frontend structure, styling and interactivity |

---

##  Model Details

**Model Type:** Convolutional Neural Network (CNN)

###  Architecture

```mermaid
flowchart LR
    A["🖼️ Input<br/>150×150×3"] --> B["Conv2D"]
    B --> C["MaxPooling"]
    C --> D["Conv2D"]
    D --> E["MaxPooling"]
    E --> F["Flatten"]
    F --> G["Dense"]
    G --> H["🎯 Softmax<br/>Output"]
```

###  How It Works

```mermaid
flowchart TD
    A["📸 User uploads leaf image"] --> B["⚙️ Image preprocessing<br/>(resize + normalize)"]
    B --> C["🧠 CNN extracts features"]
    C --> D["🏷️ Model predicts disease"]
    D --> E["💊 Prevention & care suggestions shown"]
```

---

## 📁 Project Structure

```
📦 plant-disease-detection
 ┣ 📂 assets/
 ┣ 📜 LISCENSE
 ┗ 📜 README.md
```

---

### Usage

1. **Sign up** or **log in** to your account
2. **Upload** a clear image of a plant leaf
3. Click **Predict** and let the AI do its magic 
4. View the **disease name** along with **prevention tips**

---

## Roadmap

- [x] User authentication system
- [x] CNN model for multi-class disease classification
- [x] Image upload and real-time prediction
- [x] Prevention and crop-care suggestions
- [ ] Expand dataset with more crops and diseases
- [ ] Improve model accuracy with transfer learning
- [ ] Show prediction confidence scores
- [ ] Multi-language support for farmers 
- [ ] Mobile-friendly / responsive design 
- [ ] Cloud deployment 

---
