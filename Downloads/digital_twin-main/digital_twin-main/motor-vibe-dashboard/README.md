# Motor Vibration Monitoring Dashboard

## Project Overview

This project is a **Motor Vibration Monitoring Dashboard** that displays real-time motor sensor data such as:

- Temperature
- Current
- Voltage
- Vibration

The dashboard receives **live data from Firebase Realtime Database**, which is updated by a backend service.

---

# Technologies Used

- Vite
- React
- TypeScript
- Tailwind CSS
- shadcn-ui
- Firebase Realtime Database
- Python (Backend updater)

---

# Project Structure

```
project-root
│
├── motor-vibe-dashboard     # Frontend (React Dashboard)
│   ├── src
│   ├── api
│   ├── package.json
│   └── vercel.json
│
├── motor_backend            # Python backend (updates motor data)
│   ├── live_updater.py
│   ├── test_firebase.py
│
└── FIREBASE_SCHEMA.md
```

---

# Running the Project Locally

## 1. Install Dependencies

Make sure you have:

- **Node.js**
- **npm**

Then run:

```bash
git clone <YOUR_GIT_REPOSITORY>

cd motor-vibe-dashboard

npm install
```

---

# 2. Setup Environment Variables

Create a `.env` file inside:

```
motor-vibe-dashboard/
```

Example:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_DATABASE_URL=https://your-project.firebaseio.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=xxxxx
VITE_FIREBASE_APP_ID=xxxxx
```

You can get this from:

Firebase Console → Project Settings → Web App Configuration

---

# 3. Start the Frontend

Run:

```bash
npm run dev
```

Open in browser:

```
http://localhost:5173
```

---

# Backend Setup (Motor Data Updater)

The Python backend pushes **live motor data** to Firebase.

Go to backend folder:

```bash
cd motor_backend
```

Install dependency:

```bash
pip install firebase-admin
```

Run the updater:

```bash
python live_updater.py
```

This will push new motor readings **every 10 seconds** to Firebase.

Keep this terminal running while using the dashboard.

---

# Testing Firebase Connection

Run:

```bash
python test_firebase.py
```

This checks if Firebase is connected correctly.

---

# Firebase Data Structure

Example structure in Realtime Database:

```
motor01
   │
   ├── live_reading
   │      ├── temperature
   │      ├── current
   │      ├── voltage
   │      └── vibration
   │
   └── logs
```

More details are available in:

```
FIREBASE_SCHEMA.md
```

---

# Deployment

## Deploy on Vercel

1. Push the repository to **GitHub**

2. Go to:

```
https://vercel.com
```

3. Import your GitHub repository

4. Set **Root Directory**

```
motor-vibe-dashboard
```

---

# Add Environment Variables

Add these in Vercel:

### Firebase Client

```
VITE_FIREBASE_API_KEY
VITE_FIREBASE_AUTH_DOMAIN
VITE_FIREBASE_DATABASE_URL
VITE_FIREBASE_PROJECT_ID
VITE_FIREBASE_STORAGE_BUCKET
VITE_FIREBASE_MESSAGING_SENDER_ID
VITE_FIREBASE_APP_ID
```

---

### Backend Firebase Service Account

```
FIREBASE_SERVICE_ACCOUNT_JSON
FIREBASE_DATABASE_URL
```

You can get this from:

Firebase Console → Project Settings → Service Accounts → Generate Private Key

---

# Trigger Backend Update Manually

Open:

```
https://your-app.vercel.app/api/update-motor
```

Or run:

```bash
curl https://your-app.vercel.app/api/update-motor
```

---

# Features

- Real-time motor monitoring
- Firebase Realtime Database integration
- Live dashboard updates
- Predictive maintenance support
- Serverless backend support (Vercel)

---

# License

This project is for educational and research purposes.
