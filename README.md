# Advance Learning System Platform

An intelligent learning system designed to assess users' IQ and tailor their learning experience based on their capabilities.  
This project is developed with **Next.js** and integrates with the **Gemini API** for generating dynamic assessment questions.  
User data, IQ results, and assessments are stored in **Firebase**.

---

## 🚀 Features
- 🧠 Adaptive IQ assessment system
- 📊 Easy, medium, and hard difficulty question generation
- 🔄 Retest system to re-evaluate user IQ levels
- 🌍 Universal access (not region-specific)
- ⚡ Fast, responsive Next.js front-end
- 🤖 LLM integration with Gemini API + fallback dataset
- 🔥 Firebase integration for authentication & database

---

## 🛠️ Tech Stack
- **Frontend:** Next.js  
- **Database:** Firebase (Firestore)  
- **Authentication:** Firebase Auth  
- **AI Integration:** Gemini API  
- **Hosting:** Vercel (Frontend), Firebase (Database)  

---

## 📂 Project Structure
project-root/  
├── components/ # Reusable UI components  
├── pages/ # Next.js pages  
├── public/ # Static assets  
├── styles/ # CSS / Tailwind files  
├── firebase/ # Firebase export files (JSON)  
├── data/ # Fallback dataset (JSON files)  
├── .env.example # Sample environment variables  
└── README.md # Project documentation  

---

## ⚡ Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/)  
- [Git](https://git-scm.com/)  
- A text editor like [VS Code](https://code.visualstudio.com/)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/JerryBioseh/Advance-Learning-System-Platform.git

2. Navigate into the folder:
   ```
   cd Advance-Learning-System-Platform

4. Install dependencies:
   ```
   npm install

6. Run the development server:
   ```
   npm run dev

7. Open in browser.
   ```
   http://localhost:3000

 ---

## 🤖 LLM Integration

This project integrates with Google Gemini API to dynamically generate assessment questions.

**Primary Source:** Gemini API  
**Fallback:** Local JSON dataset in /data directory (ensures availability during evaluations).

---

## 🌍 Live Deployment

The project is deployed and accessible online:

👉 [Live Demo Link](https://ai-iq-test-learning-platform.vercel.app/) 

### Hosting details:

**Frontend:** Vercel  
**Database:** Firebase (Firestore + Auth)


