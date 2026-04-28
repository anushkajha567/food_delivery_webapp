# 🍽️ Food Delivery Web App

A full-stack **AI-powered Food Delivery Web Application** built using the **MERN stack (MongoDB, Express.js, React.js, Node.js)**.  
Goes beyond standard ordering — features a KNN-based smart cart suggestion engine and an AI customer support chatbot powered by OpenAI & Claude APIs.

### 🚀 A Full-Stack AI-Powered Food Ordering Platform

![React](https://img.shields.io/badge/Frontend-React.js-blue?logo=react)
![Node](https://img.shields.io/badge/Backend-Node.js-green?logo=node.js)
![Express](https://img.shields.io/badge/Framework-Express.js-lightgrey?logo=express)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-success?logo=mongodb)
![AI Powered](https://img.shields.io/badge/AI-Powered-purple?logo=openai)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

---

## 🚀 Features

- 🔐 **JWT Authentication** – Secure role-based login for customers, delivery partners, and restaurant owners.
- 🍔 **Restaurant Browsing** – Explore multiple restaurants and view dynamically loaded menus.
- 🛒 **Smart Cart Suggestions** – KNN + Cosine Similarity model recommends items based on user order patterns and menu similarity.
- 🤖 **AI Customer Query Bot** – Integrated OpenAI (GPT) and Claude (Anthropic) APIs to handle real-time customer queries, order FAQs, and support requests.
- 📦 **Order Placement & Tracking** – Smooth end-to-end order flow with status updates.
- 📱 **Responsive UI** – Optimized for all screen sizes using React.js.
- ⚡ **RESTful APIs** – Modular, scalable backend communication via Express.js and MongoDB.

---

## 🧠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JSON Web Token (JWT) |
| ML / Recommendations | Python, Scikit-learn, KNN, Cosine Similarity |
| AI Chatbot | OpenAI GPT API, Claude (Anthropic) API |
| Tools | VS Code, Git, GitHub, Postman |

---

## 🏗️ System Architecture

- **Frontend:** Manages UI, routing, and user interaction with responsive React components.
- **Backend:** Handles API requests, authentication, order logic, and AI service integration.
- **Database:** Stores user profiles, menu data, order history, and behavioral data for ML model.
- **ML Layer:** KNN + Cosine Similarity model trained on order patterns to power smart cart suggestions.
- **AI Chatbot Layer:** Dual-API chatbot (OpenAI + Claude) handles customer queries, order status questions, and support — integrated directly into the order flow.

---

## 🤖 AI Features (Built)

| Feature | Status | Approach |
|---|---|---|
| 🛒 Smart Cart Suggestions | ✅ Built | KNN + Cosine Similarity (Scikit-learn) |
| 💬 AI Customer Query Bot | ✅ Built | OpenAI GPT + Claude (Anthropic) APIs |
| 🍽️ Personalized Menu Ranking | 🔄 Planned | Collaborative Filtering |
| ⏱️ Delivery Time Estimation | 🔄 Planned | Regression Model |
| 📈 Demand Prediction | 🔄 Planned | Time-series Forecasting |

---

## 📦 Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/anushkajha567/food-delivery-app.git
cd food-delivery-app
```
