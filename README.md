
# Todo Application (Firebase + Gemini AI)

A modern, real-time Todo application built with **Firebase** and **Gemini AI**.  
This project demonstrates how to build a full-stack web app using Firebase's modular SDK and integrate AI capabilities directly from the client side using **Firebase AI Logic**.

---

## ✨ Features

- **🔐 Authentication**: Secure Email/Password sign-up and sign-in.
- **🔥 Real-time Database**: Create, Read, Update, and Delete (CRUD) todos instantly with **Cloud Firestore**.
- **🤖 AI Summarization**: Summarize your open and completed tasks using **Gemini (via Firebase AI Logic)**.
- **🎨 Modern UI**: Clean, responsive design with dark mode aesthetics.
- **⚡ Fast & Lightweight**: Built with **Vite** and Vanilla JavaScript modules.

---

## 🛠 Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES Modules)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Backend & Services (Firebase)**:
  - **Authentication**: User management
  - **Cloud Firestore**: NoSQL Database
  - **Firebase AI Logic**: Client-side AI integration
  - **Hosting**: Fast and secure web hosting

---

## 🚀 Prerequisites

Before you begin, ensure you have the following:

1.  **Node.js** (v18 or higher) installed.
2.  A **Google Account**.
3.  A **Firebase Project** created in the [Firebase Console](https://console.firebase.google.com/).

---

## ⚙️ Setup & Configuration

### 1. Clone the Repository
```bash
git clone <repository-url>
cd web-firebase-todo
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Firebase Configuration
1.  Go to your Firebase Project Console.
2.  Register a new **Web App**.
3.  Copy the `firebaseConfig` object.
4.  Open `src/firebase.js` and replace the placeholder content with your config:

```javascript
export const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.firebasestorage.app",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID",
  measurementId: "YOUR_MEASUREMENT_ID"
};
```

### 4. Enable Firebase Services
In your Firebase Console, enable the following:
*   **Authentication**: Enable **Email/Password** provider.
*   **Firestore Database**: Create a database (test mode is fine for development).
*   **Firebase AI Logic (Gemini)**:
    1.  Go to **Build > Vertex AI in Firebase** (or search for "AI").
    2.  Enable the API and follow the setup instructions.
    3.  Ensure your API Key has access to the **Vertex AI API**.

---

## 🏃‍♂️ Running Locally

Start the development server:

```bash
npm run dev
```

Open your browser and navigate to `http://localhost:5173` (or the URL shown in the terminal).

---

## 📦 Building for Production

To build the project for deployment:

```bash
npm run build
```

The output will be in the `dist/` directory.

---

## ☁️ Deployment

This project is configured for **Firebase Hosting**.

1.  Login to Firebase CLI:
    ```bash
    firebase login
    ```

2.  Initialize (if not already done):
    ```bash
    firebase init hosting
    ```
    *   Select your project.
    *   Public directory: `dist`
    *   Configure as a single-page app (rewrite all urls to /index.html)?: **Yes**

3.  Deploy:
    ```bash
    npm run build
    firebase deploy
    ```

---

## 📄 License
This project is open-source and available for educational purposes. 
Created during the **KitaHack Online Workshop**.
