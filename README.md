# 📚 StudyVault AI

AI-Powered Study Platform for GTU Students — PYQ Answers, Smart Notes, Quiz Generator, AI Tutor.

## 🚀 Deploy to Vercel (Free) — Step by Step

### Step 1: Install Git & Node.js
- Download Git: https://git-scm.com
- Download Node.js: https://nodejs.org (LTS version)

### Step 2: Create GitHub Account
- Go to https://github.com and sign up (free)

### Step 3: Create a new GitHub Repository
1. Click the **+** button → **New repository**
2. Name it `studyvault-ai`
3. Set to **Public**
4. Click **Create repository**

### Step 4: Push this project to GitHub
Open terminal / command prompt in this folder and run:

```bash
git init
git add .
git commit -m "Initial StudyVault AI commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/studyvault-ai.git
git push -u origin main
```
> Replace YOUR_USERNAME with your GitHub username

### Step 5: Deploy to Vercel
1. Go to https://vercel.com → Sign up with GitHub
2. Click **Add New Project**
3. Import your `studyvault-ai` repository
4. Click **Deploy** (Vercel auto-detects React)
5. Wait ~2 minutes → Your app is live at `studyvault-ai.vercel.app` 🎉

### Step 6: Install on Your Phone (Android)
1. Open Chrome on your phone
2. Go to your Vercel URL (e.g. `studyvault-ai.vercel.app`)
3. Tap the **⋮ menu** (top right)
4. Tap **"Add to Home screen"**
5. Tap **Add** → App appears on home screen like a Play Store app ✅

### Step 7: Install on iPhone (iOS)
1. Open Safari on iPhone
2. Go to your Vercel URL
3. Tap the **Share button** (box with arrow)
4. Scroll down → tap **"Add to Home Screen"**
5. Tap **Add** ✅

---

## 🔧 Local Development

```bash
npm install
npm start
```
Opens at http://localhost:3000

## 🔑 API Keys

Edit `src/App.jsx` and update:
```js
const USE_GEMINI = true;  // for production
const GEMINI_API_KEY = "YOUR_GEMINI_KEY_HERE";
```
Get free Gemini key at: https://aistudio.google.com/app/apikey

## 📱 Features
- 🔐 OTP Login (Student) + Password (Admin)
- 📚 Study Library with BE Notes
- 🤖 AI Tutor (RAG-powered)
- 📋 PYQ Answer Generator (3M/4M/7M format)
- 🧠 Quiz Generator
- 📝 Smart Notes (Summary, Key Points, Formulas, Exam Tips)
- ✨ Enhance My Notes (AI completes rough notes)
- 📲 PWA — installable on Android & iPhone

## 🛠 Tech Stack
- React 18
- Gemini Flash API (free tier)
- PWA (Service Worker + manifest)
- Vercel (free hosting)
