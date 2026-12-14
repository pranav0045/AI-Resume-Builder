# AI Resume Builder & Optimizer 🚀

An AI-powered resume builder that helps users create professional resumes, optimize existing resumes, and share their resumes online.

## 📌 About the Project

AI Resume Builder & Optimizer is a full-stack web application designed to simplify the resume creation process. Users can create multiple resumes, choose from different professional templates, preview their resumes in real time, and improve their resume content using Google's Gemini AI.

The application also provides resume management, profile image uploads with background removal, and shareable public resume links.

## ✨ Features

- **User Authentication:** User sign-up and sign-in.
- **Create Resume:** Create professional resumes with personal and career information.
- **AI-Generated Summary:** Generate professional resume summaries using Gemini AI.
- **AI Resume Optimization:** Upload existing resumes and optimize their content using AI.
- **Live Preview:** View resume changes instantly.
- **Multiple Templates:** Choose from different professional resume templates.
- **Resume Management:** Add, edit, and delete resumes.
- **Live Resume Sharing:** Generate and share public resume links.
- **Image Upload:** Upload profile images to resumes.
- **Background Removal:** Remove backgrounds from profile images.

## 🛠️ Tech Stack

**Frontend**
- React.js
- JavaScript
- CSS

**Backend**
- Node.js
- Express.js

**Database**
- MongoDB

**Services & APIs**
- Google Gemini API
- ImageKit

## 📂 Project Structure

```text
AI-Resume-Builder/
│
├── client/
│   ├── src/
│   └── package.json
│
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── package.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/pranav0045/ai_resume_builder.git
```

### 2. Navigate to the project

```bash
cd ai_resume_builder
```

### 3. Setup the backend

```bash
cd server
npm install
```

Create a `.env` file inside the server directory and configure the required environment variables.

### 4. Setup the frontend

Open another terminal:

```bash
cd client
npm install
```

Configure frontend environment variables if required.

## 🔑 Environment Configuration

The application requires the following credentials:

- MongoDB connection URI
- Gemini API key
- ImageKit credentials
- JWT secret (if required by the authentication implementation)

Keep all credentials in environment variables. Never upload your actual `.env` files or API keys to GitHub.

## ▶️ Run the Application

**Start the backend:**

```bash
cd server
npm run server
```

**Start the frontend in a separate terminal:**

```bash
cd client
npm run dev
```

Open the local URL displayed in your frontend terminal to access the application.

## 🤖 AI Integration

Google Gemini API is integrated to provide AI-powered resume assistance, including:

- Professional resume summary generation.
- Existing resume content optimization.
- Improving the presentation of professional information.

## 🎯 Project Objective

To make resume creation easier and more efficient by combining a user-friendly resume-building platform with AI-powered content generation and optimization.

## 👨‍💻 Developer

**Pranav Dharkar**

Computer Engineering Student | Aspiring Full Stack Developer

- GitHub: [@pranav0045](https://github.com/pranav0045)

