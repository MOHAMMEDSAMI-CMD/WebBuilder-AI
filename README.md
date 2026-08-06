# 🚀 WebBuilder AI

An AI-powered website builder that transforms natural-language prompts into beautiful, functional React websites.

Simply describe the website you want, and WebBuilder AI plans the project structure, generates the code, lets you edit it, and provides a live preview.

## ✨ Features

* 🤖 **AI Website Generation** — Generate complete React websites from simple prompts.
* 🧠 **AI Project Planning** — Automatically plans the required files and project structure.
* ⚡ **Progressive Code Generation** — Files are generated and updated progressively.
* 💬 **AI Code Revisions** — Ask the AI to modify or improve your generated website.
* 📝 **Live Code Editor** — Edit generated files manually.
* 👀 **Live Preview** — See website changes instantly.
* 💾 **Auto Save** — Automatically saves code modifications.
* 📁 **File Explorer** — Browse and manage generated project files.
* 🔐 **Authentication** — Secure user authentication and project ownership.
* 📦 **Project Management** — Create, view, update, and delete projects.
* 🌐 **Publish Projects** — Publish generated websites for public viewing.
* 📱 **Responsive Websites** — Generated websites are designed for desktop and mobile.

## 🛠️ Tech Stack

### Frontend

* React.js
* Vite
* Tailwind CSS
* React Router
* Axios
* React Hot Toast
* Lucide React
* Sandpack

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication
* Cookie Parser
* CORS

### AI

* OpenRouter
* AI SDK
* Zod
* Structured AI Generation
* AI-powered code validation and revision

## 📂 Project Structure

```text
WebBuilder-AI/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── api/
│   │   └── App.jsx
│   └── package.json
│
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── middleware/
│   ├── config/
│   └── package.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/MOHAMMEDSAMI-CMD/WebBuilder-AI.git
cd WebBuilder-AI
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
```

### 3. Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

## 🔐 Environment Variables

Create a `.env` file inside the `server` directory.

```env
PORT=3000

MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

ORIGINS=http://localhost:5173

OPENROUTER_API_KEY=your_openrouter_api_key

OPENROUTER_MODEL=openrouter/free

AI_MAX_CONCURRENCY=6
```

> ⚠️ Never commit your `.env` file or API keys to GitHub.

## ▶️ Run the Project

### Start Backend

```bash
cd server
npm run dev
```

Backend will run on:

```text
http://localhost:3000
```

### Start Frontend

Open another terminal:

```bash
cd client
npm run dev
```

Frontend will run on:

```text
http://localhost:5173
```

## 🔄 How It Works

```text
User Prompt
     ↓
AI Project Planner
     ↓
File Structure Generated
     ↓
AI Code Generation
     ↓
Code Validation
     ↓
Files Saved to MongoDB
     ↓
Live Preview
     ↓
User Revision
     ↓
AI Applies Changes
     ↓
Publish Website
```

## 🧠 Example Prompt

```text
Create a modern SaaS landing page for an AI productivity platform
with a hero section, features, pricing, testimonials and a CTA.
```

WebBuilder AI automatically creates the required React project structure and generates the code.

## 📸 Screenshots

Add screenshots of your project here:

```text
Coming soon...
```

## 🚧 Future Improvements

* [ ] One-click deployment
* [ ] GitHub integration
* [ ] More AI models
* [ ] Custom domains
* [ ] Version history
* [ ] Collaborative editing
* [ ] Image generation
* [ ] Advanced code editor
* [ ] Project templates

## 👨‍💻 Author

**Mohammed Sami**

MCA Student | Full Stack Developer | AI & Web Development Enthusiast

GitHub:
https://github.com/MOHAMMEDSAMI-CMD

## ⭐ Support

If you find this project useful, consider giving it a ⭐ on GitHub!

---

**Built with React, Node.js, MongoDB & AI 🚀**
