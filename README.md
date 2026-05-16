PlantCare AI - Plant Disease Detection System
PlantCare AI is an advanced AI-powered plant disease detection system built using FastAPI, TensorFlow, OpenCV, MySQL, and Google Gemini AI.

The system allows farmers and users to:

Detect plant diseases from leaf images
Get AI-generated treatment suggestions
Use multilingual support
Login using password or OTP
Chat with an Agriculture AI Assistant
Store diagnosis history
Use live camera capture
Train custom CNN models
Features
AI Disease Detection
Detects plant diseases using TensorFlow Lite CNN model
Uses MobileNetV2 architecture
Supports multiple plant types
Gemini AI Verification
Uses Google Gemini API for:
Disease verification
Plant identification
Treatment generation
Multilingual responses
Authentication System
User Signup/Login
OTP Email Verification
Password Reset System
SHA256 Password Hashing
Dashboard Features
Scan history
Statistics tracking
User profile
Disease library
Smart AI Assistant
Agriculture-only chatbot
Voice input support
Text-to-speech support
Live Camera Support
Capture plant image directly from mobile or laptop camera
Multilingual Support
Supports:

English
Hindi
Kannada
Marathi
Telugu
Tamil
Technologies Used
Backend
Python
FastAPI
TensorFlow
OpenCV
MySQL
Google Gemini AI
Frontend
HTML
CSS
JavaScript
Database
MySQL (XAMPP)
Project Structure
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
