# 🦾 Accessible Campus Services

A comprehensive web application designed to provide essential services for physically challenged individuals on campus. This project combines modern web technologies with AI-powered assistance to create an inclusive and accessible digital platform.

## 🌟 Features

### 🤖 AI-Powered Assistant

* Smart Chat Bot powered by Google Gemini AI
* Voice Recognition for hands-free interaction
* Image Analysis for equipment maintenance and medical assistance
* Text-to-Speech support for visually impaired users

### 🚌 Mobility Services

* Buggy Booking System for campus transportation
* Location-Based Routing between campus blocks
* Automatic Distance Calculation
* Real-time Email Notifications

### 🍽️ Canteen Services

* Online Food Ordering
* Location-Based Delivery
* Order Tracking and Billing

### 📋 Task Management

* Maintenance Request Submission
* Priority-Based Task Categorization
* Automated Email Notifications

### 🏥 Health & Safety

* Accessibility Equipment Monitoring
* Medical Assistance and Symptom Analysis
* Emergency Service Support

---

# 🛠️ Technology Stack

## Frontend

* React
* TypeScript
* Tailwind CSS
* Vite
* React Router
* Lucide React

## Backend

* Flask
* Flask-CORS
* Google Gemini AI API
* OpenCV
* SpeechRecognition
* pyttsx3

## Database & Authentication

* Supabase
* PostgreSQL

## Communication

* SMTP
* Gmail Integration

---

# 🚀 Getting Started

## Prerequisites

* Node.js (v16 or higher)
* Python 3.8+
* Git
* Gmail Account with App Password
* Google Gemini API Key
* Supabase Account

## Frontend Setup

```bash
git clone https://github.com/YOUR_USERNAME/accessible-campus-services.git

cd accessible-campus-services

npm install

npm run dev
```

## Backend Setup

```bash
pip install flask flask-cors pillow opencv-python pyttsx3 google-generativeai speechrecognition python-dotenv

copy .env.example .env

python app.py
```

---

# 🔐 Environment Variables

Create a `.env` file and configure:

```env
VITE_SUPABASE_URL=your_supabase_url

VITE_SUPABASE_ANON_KEY=your_supabase_key

VITE_API_KEY=your_gemini_api_key

SENDER_EMAIL=gnpranesh2@gmail.com

SENDER_PASSWORD=your_gmail_app_password

RECIPIENT_EMAIL=gnpranesh2@gmail.com
```

---

# 📁 Project Structure

```text
src/
 ├── components/
 ├── pages/
 ├── contexts/
 └── lib/

supabase/
 └── migrations/

app.py
package.json
README.md
```

---

# 🎯 Main Modules

## AI Assistant

* Chat with Gemini AI
* Voice Commands
* Text-to-Speech
* Image-Based Assistance

## Buggy Service

* Transportation Booking
* Route Management
* Distance Calculation

## Canteen Service

* Menu Browsing
* Food Ordering
* Delivery Tracking

## Task Desk

* Maintenance Requests
* Priority Management

## Mobility Service

* Accessibility Support Requests

---

# 🏢 Campus Integration

The system supports predefined campus blocks:

* A Block
* B Block
* C Block
* D Block
* E Block
* F Block
* G Block
* H Block

with automated distance mapping and route optimization.

---

# 🔧 Build & Deployment

```bash
npm run build

npm run preview
```

---

# 🐛 Troubleshooting

### Email Service Issues

* Enable Gmail 2FA
* Generate an App Password
* Verify email credentials

### Gemini API Issues

* Check API Key
* Verify API Quota

### Camera Issues

* Allow Browser Camera Permission
* Ensure OpenCV is Installed

---

# 👨‍💻 Project Contribution

This repository represents my contribution and implementation work as part of a team project focused on creating accessible campus solutions for physically challenged individuals.

Key areas contributed:

* Frontend Development
* Backend Integration
* AI Assistant Features
* Service Management Modules
* Testing and Deployment

---

# 📧 Contact

Pranesh G

Email: [gnpranesh2@gmail.com](mailto:gnpranesh2@gmail.com)

GitHub: https://github.com/GNPranesh-5

---

# 📜 License

This project was developed as part of an academic innovation initiative focused on accessibility and inclusive campus services.

Built with ❤️ for accessibility and inclusion.
