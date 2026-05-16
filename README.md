# PlantCare AI - Plant Disease Detection System

## Introduction

PlantCare AI is an AI-powered plant disease detection system developed using FastAPI, TensorFlow, OpenCV, MySQL, and Google Gemini AI. The system is designed to help farmers and users identify plant diseases from leaf images and receive intelligent treatment recommendations. It also provides chatbot-based agricultural assistance, multilingual support, and diagnosis history management.

---

## Features

### AI-Based Disease Detection
- Detects plant diseases using TensorFlow Lite CNN models
- Uses MobileNetV2 architecture
- Supports multiple plant disease categories
- Provides confidence-based predictions

### Gemini AI Integration
- Disease verification
- Plant identification
- Treatment recommendation generation
- Multilingual AI responses

### Authentication System
- User Signup and Login
- OTP Email Verification
- Password Reset System
- SHA256 Password Hashing

### Dashboard Features
- Disease scan history
- User statistics tracking
- User profile management
- Disease library

### Agriculture AI Assistant
- Agriculture-focused chatbot
- Real-time farming guidance
- Voice input support
- Text-to-speech support

### Live Camera Support
- Capture plant images directly using camera devices

### Multilingual Support
Supported Languages:
- English
- Hindi
- Kannada
- Marathi
- Telugu
- Tamil

---

## Technologies Used

### Backend
- Python
- FastAPI
- TensorFlow
- OpenCV
- MySQL
- Google Gemini AI

### Frontend
- HTML
- CSS
- JavaScript

### Database
- MySQL (XAMPP)

---

## Model Information

- Model Type: Convolutional Neural Network (CNN)
- Architecture: MobileNetV2
- Framework: TensorFlow Lite
- Dataset: PlantVillage Dataset

---

## Project Structure

```bash
Plant_AI_Project/
│
├── plant_disease_system.py
├── plant_model.tflite
├── classes.json
├── requirements.txt
├── README.md
│
├── dataset/
│   ├── Tomato___Healthy/
│   ├── Tomato___Leaf_Blight/
│   └── ...
│
├── static/
├── templates/
├── uploads/
└── database/ed for educational and research purposes.
````
