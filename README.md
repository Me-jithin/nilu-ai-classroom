# 🐘 Nilu's AI Classroom — Interactive AI & Pattern Recognition for Kids

> **Fun, Interactive Machine Learning & Computer Vision Educational Platform Powered by React 18 & TensorFlow.js**

---

## 📌 Executive Overview

**Nilu's AI Classroom** is an interactive, gamified AI learning web application hosted by **Nilu the Baby Elephant**. Designed to introduce children and students to machine learning, pattern recognition, computer vision, and neural networks, Nilu guides users through real-time interactive AI activities—from drawing numbers on a canvas to classifying objects using their webcam.

---

## ✨ Educational Modules & AI Features

- 🐘 **Nilu the Elephant Guide**: Animated mascot providing step-by-step interactive instructions and encouragement.
- ✍️ **Handwritten Digit Recognizer**:
  - Live drawing canvas where students write digits `0–9`.
  - Real-time neural network inference predicting handwritten numbers with probability confidence meters.
- 📷 **Webcam Object Detector & Classifier**:
  - Uses **TensorFlow.js & MobileNet** to detect real-world objects in real time (bicycles, buses, cars, cats, dogs, flowers, laptops, trees).
  - KNN Classifier allowing students to train their own custom camera gestures and object classes.
- 🎨 **Image & Pattern Recognition Quizzes**:
  - Interactive categorization challenges for animals (cats vs. dogs vs. birds), fruits, books, and household items.
- 🎉 **Gamified Reward System**: Integrated particle celebration engine (`canvas-confetti`) rewarding correct AI predictions.
- 📱 **Progressive Web App (PWA)**: Full offline support via Service Worker (`sw.js`) and W3C Web Manifest (`manifest.json`) for iPad, tablet, and mobile usage.

---

## 🏗️ Technical Architecture & AI Engine

```mermaid
flowchart TD
    A[User Input: Webcam Feed / Canvas Drawing] --> B[React 18 Component State Engine]
    
    B --> C{Activity Type}
    
    C -- Digit Drawing --> D[MNIST Convolutional Neural Network\nTensorFlow.js Pixel Preprocessing]
    C -- Camera Classification --> E[MobileNet / KNN Classifier\nFeature Extraction Vector]
    C -- Image Quiz --> F[Pattern Matching Rule Engine]
    
    D --> G[Real-Time Confidence Score Calculation]
    E --> G
    F --> G
    
    G --> H[Nilu Speech Bubble & Confetti Celebration]
```

### AI Component Stack

| Subsystem | Engine / Library | Function |
| :--- | :--- | :--- |
| **Frontend Framework** | React 18 | Declarative UI, state management, and component architecture |
| **Deep Learning** | TensorFlow.js (`@tensorflow/tfjs`) | On-device browser neural network execution |
| **Vision Model** | MobileNet & KNN Classifier | Feature extraction and instant camera classification |
| **Build System** | Vite | Ultra-fast ES Module bundler and CSS optimizer |
| **Particle Effects** | Canvas Confetti | Gamified celebration feedback on correct predictions |

---

## 🚀 Quickstart: Running Locally

To run Nilu's AI Classroom locally:

### Option 1: Python Built-In HTTP Server (Recommended)
```bash
# 1. Clone the repository
git clone https://github.com/Me-jithin/nilu-ai-classroom.git
cd nilu-ai-classroom

# 2. Start local server
python -m http.server 8000
```
👉 Open **`http://localhost:8000`** in Chrome, Edge, Safari, or Firefox.

### Option 2: Node.js / NPM HTTP Server
```bash
npx http-server -p 8000
```

---

## 🐙 Git Workflow & Deployment

### Initializing & Pushing Code
```bash
# 1. Initialize Git
git init
git remote add origin https://github.com/Me-jithin/nilu-ai-classroom.git

# 2. Stage & Commit
git add .
git commit -m "feat: Add React 18 Nilu AI Classroom with TensorFlow.js and PWA support"

# 3. Push to GitHub
git push -u origin main
```

---

## 📁 Repository Directory Structure

```
nilu-ai-classroom/
├── index.html              # React application entry point & root container
├── sw.js                   # Progressive Web App Service Worker
├── manifest.json           # PWA Web App Manifest
├── icon-192.png            # App launcher icon (192x192)
├── icon-512.png            # High-res app launcher icon (512x512)
├── assets/                 # Bundled React application code & styles
│   ├── index-c2oe9yz5.js   # React 18 + TensorFlow.js AI engine bundle
│   ├── index-bukp3emc.css  # Vibrant educational UI theme
│   └── confetti.module.js  # Celebration particle module
├── images/                 # Educational graphics & dataset images
│   ├── detect_cat.png      # Object detection samples
│   ├── detect_dog.png
│   ├── hw_0.png...hw_5.png # Digit recognition training samples
│   └── cats_dogs.png
├── README.md               # Documentation & System Overview
└── .gitignore              # Git exclusion manifest
```

---

## 📜 License
MIT License — Open Source for educational technology, schools, and AI learning programs.
