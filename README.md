# RTCT (Real-Time Collaboration Tool)

A comprehensive, unified platform for remote teamwork, seamlessly combining real-time code collaboration, project management, and communication.

---

## 📖 Overview

RTCT is designed to streamline remote teamwork by eliminating the need to context-switch between multiple platforms (like GitHub, WhatsApp, and Google Meet). It provides a unified, web-based environment where teams can collaborate on code, manage tasks, document ideas, and communicate in real-time.

## ✨ Key Features

### 🔐 Authentication & Security
- **Multi-Provider Auth:** Secure login and signup via Email, Google, and GitHub using **Kinde Auth**.
- **Data Persistence:** User profiles and relational data stored in PostgreSQL via **Supabase**.
- **2FA Support:** Built-in two-factor authentication for enhanced security.
- **Route Protection:** Strict backend validation and middleware to secure private project routes.

### 📊 Project & Team Management
- **User Dashboard:** Centralized view of owned and shared projects.
- **Kanban Board:** Interactive drag-and-drop task management.
- **Team Management:** Role-based access control to add/remove members.
- **GitHub Integration:** Track daily repository commits directly within the project dashboard via the GitHub API.
- **Invite System:** Secure invite links for projects and meetings with admin approval workflows.

### 💬 Real-Time Communication
- **Community Chat:** Project-specific group chats and direct messaging powered by **Socket.IO** and **ExpressJS**.
- **Persistent History:** Chat logs securely stored in **MongoDB**.
- **Rich Media:** Support for file and image uploads within chats.

### 📹 Video Conferencing
- **In-App Meetings:** High-quality audio/video calls powered by **LiveKit SDK**.
- **Meeting Controls:** Toggle mic/camera, screen sharing, and participant management.
- **In-Meet Chat:** Synchronized chat during active meetings.

### 💻 Codespace & Workspace
- **Cloud IDE:** Online collaborative environment using an open VS Code server.
- **Containerized Execution:** Powered by Docker, Docker Python SDK, and Nginx reverse proxy.
- **Interactive Workspace:** Real-time document editing and whiteboarding using **Editor.js** and **Excalidraw**.

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS, shadcn/ui, NextUI, Framer Motion
- **State/Real-time:** Socket.IO Client, LiveKit Components
- **Editors:** Editor.js, Excalidraw

### Backend (`/RTCT_BACKEND-main`)
- **Runtime:** Node.js
- **Framework:** Express.js
- **Language:** TypeScript
- **Real-time:** Socket.IO
- **Database ORM:** Prisma
- **Databases:** PostgreSQL (Relational), MongoDB (Chat History), Redis (PubSub for Codespace)

---

## 🚀 Getting Started

### Prerequisites
Make sure you have the following installed on your machine:
- [Node.js](https://nodejs.org/) (v18 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- Docker (for Codespace features)
- PostgreSQL & MongoDB instances (or cloud URIs)

### 1. Clone the Repository
```bash
git clone https://github.com/MaanasSehgal/RTCT.git
cd RTCT
```

### 2. Frontend Setup
Install dependencies for the Next.js frontend:
```bash
npm install
```

Create a `.env` file in the root directory based on `.env.example` and populate your keys:
```env
# Kinde Auth
KINDE_CLIENT_ID=your_client_id
KINDE_CLIENT_SECRET=your_client_secret
KINDE_ISSUER_URL=your_issuer_url
KINDE_SITE_URL=http://localhost:3000
KINDE_POST_LOGOUT_REDIRECT_URL=http://localhost:3000
KINDE_POST_LOGIN_REDIRECT_URL=http://localhost:3000/dashboard

# LiveKit
LIVEKIT_API_KEY=your_livekit_key
LIVEKIT_API_SECRET=your_livekit_secret
NEXT_PUBLIC_LIVEKIT_URL=your_livekit_url
```

Start the frontend development server:
```bash
npm run dev
```

### 3. Backend Setup
Navigate to the backend directory and install dependencies:
```bash
cd RTCT_BACKEND-main
npm install
```

Configure your backend environment variables (Database URIs, Socket ports, etc.).

Run Prisma migrations to set up your PostgreSQL schema:
```bash
npx prisma generate
npx prisma db push
```

Start the backend server:
```bash
npm run start
```

---
