# Talent IQ

> A full-stack real-time technical interview platform with 1-on-1 video interviews, collaborative coding, live chat, and isolated code execution.

<div align="center">

**[🎥 Watch Project Demo](YOUR_GOOGLE_DRIVE_VIDEO_LINK)** · **[💻 GitHub Repository](https://github.com/varad-2003/talent-iq)**

</div>

---

## 🚀 Overview

**Talent IQ** is a full-stack interview platform designed to simulate a real technical interview environment inside a single application.

Interviewers can create coding interview sessions, candidates can join them, and both participants can communicate through a **1-on-1 video call and real-time chat** while solving programming problems inside a **VS Code-powered Monaco editor**.

The platform combines authentication, session management, real-time communication, collaborative interview workflows, and remote code execution into one application.

## ✨ Key Features

- 🔐 **Authentication with Clerk** — Secure login and user management.
- 🎥 **1-on-1 Video Interviews** — Real-time video rooms powered by Stream Video.
- 💬 **Real-Time Chat** — Interviewer and candidate can communicate through Stream Chat.
- 🧑‍💻 **VS Code-Powered Editor** — Monaco Editor provides a familiar coding experience.
- 🧪 **Multi-Language Code Execution** — Execute JavaScript, Python, and Java using the Piston API.
- 📝 **Coding Problems** — Built-in problems with descriptions, examples, constraints, difficulty, and starter code.
- 📊 **Interview Dashboard** — View statistics, active sessions, and recent sessions.
- 🚪 **Session Management** — Hosts can create, join, and end interview sessions.
- 🔒 **Two-Person Room Locking** — A session is designed for a host and one participant.
- 📹 **Screen Sharing & Recording** — Stream Video capabilities are integrated into interview rooms.
- ⚡ **Background Jobs with Inngest** — Handles asynchronous user synchronization tasks.
- 🔔 **Real-Time Notifications** — Toast notifications and interview state feedback.
- 🎉 **Success Feedback** — Confetti feedback is used for successful coding outcomes.
- 📱 **Responsive Interview Workspace** — Resizable panels for problem statement, code editor, output, and communication.
- ⚛️ **TanStack Query** — Server-state fetching, caching, and mutations on the frontend.
- 🧩 **REST API** — Node.js + Express backend with separated routes/controllers.
- 🔄 **Git/GitHub Workflow** — Structured development workflow with branches, PRs, and code review.

---

## 🏗️ Architecture

```mermaid
flowchart TB
    U[Interviewer / Candidate]

    U --> F[React + Vite Frontend]
    F --> A[Clerk Authentication]
    F --> API[Express REST API]

    API --> DB[(MongoDB)]
    API --> S[Stream Video + Stream Chat]
    API --> I[Inngest]

    F --> M[Monaco Code Editor]
    M --> P[Piston Code Execution API]

    S --> V[1-on-1 Video Call]
    S --> C[Real-Time Chat]
```

### Application Flow

```text
User
  │
  ├── Authenticate with Clerk
  │
  ├── Open Dashboard
  │
  ├── Create / Join Interview Session
  │
  └── Enter Interview Room
          │
          ├── Problem Description
          ├── Monaco Code Editor
          ├── Code Execution → Piston API
          ├── Stream Video Call
          ├── Stream Chat
          └── Session Management
```

---

## 🎯 Core Workflow

### 1. Authentication

Users authenticate through **Clerk**. The backend uses Clerk middleware to validate requests and map the authenticated Clerk user to the corresponding MongoDB user.

```text
Clerk
  ↓
Authenticated Request
  ↓
Express Middleware
  ↓
MongoDB User
  ↓
Protected API Route
```

### 2. Interview Session

A host creates a session by selecting a coding problem and difficulty.

The session stores:

- Problem
- Difficulty
- Host
- Participant
- Session status
- Stream call ID
- Timestamps

A session remains active until the host ends it.

### 3. Joining an Interview

When another user opens an active session, the application checks whether they are already the host or participant.

If not, they are automatically added as the participant.

The session is intentionally restricted to **two users**.

### 4. Video + Chat

Once the session is loaded, the frontend requests a Stream token from the backend.

The client then initializes:

- Stream Video
- Stream Chat
- Session-specific video call
- Session-specific messaging channel

```text
Session
   ↓
Backend Stream Token
   ↓
Stream Client
   ├── Video Call
   └── Chat Channel
```

### 5. Coding

The interview workspace uses **Monaco Editor**, giving candidates a VS Code-like coding experience.

Available execution languages currently include:

| Language | Version |
| --- | --- |
| JavaScript | 18.15.0 |
| Python | 3.10.0 |
| Java | 15.0.2 |

Code is sent to the Piston execution service and the resulting output/error is displayed in the output panel.

```text
Monaco Editor
      ↓
Selected Language + Source Code
      ↓
Piston API
      ↓
Execution Result
      ↓
Output Panel
```

---

## 🧩 Main Application Modules

### Dashboard

The dashboard provides an overview of the user's interview activity, including:

- Interview statistics
- Active sessions
- Recent sessions
- Session creation
- Navigation to coding problems

### Interview Session

The main interview workspace contains:

- Problem description
- Examples
- Constraints
- Difficulty indicator
- Monaco code editor
- Language selector
- Code execution
- Output panel
- Video call
- Chat
- Session controls

### Practice Problems

Users can browse available coding problems and practice without requiring a live interview session.

### Video Calling

Stream Video powers the interview room with capabilities such as:

- Camera
- Microphone
- Screen sharing
- Video controls
- Call state management

### Real-Time Messaging

Stream Chat provides session-specific messaging between participants.

Each interview session gets its own chat channel based on the session call ID.

---

## 🛠️ Tech Stack

### Frontend

- React 19
- Vite
- JavaScript
- React Router
- TanStack React Query
- Monaco Editor
- Tailwind CSS
- DaisyUI
- Lucide React
- React Hot Toast

### Backend

- Node.js
- Express 5
- MongoDB
- Mongoose
- REST API

### Authentication

- Clerk

### Real-Time Communication

- Stream Video
- Stream Chat

### Code Execution

- Piston API

### Background Processing

- Inngest

### Deployment

- Vercel / Node-compatible hosting

---

## 📂 Project Structure

```text
talent-IQ/
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── chatController.js
│   │   │   └── sessionController.js
│   │   │
│   │   ├── lib/
│   │   │   ├── db.js
│   │   │   ├── env.js
│   │   │   ├── inngest.js
│   │   │   └── stream.js
│   │   │
│   │   ├── middleware/
│   │   │   └── protectRoute.js
│   │   │
│   │   ├── models/
│   │   │   ├── Session.js
│   │   │   └── User.js
│   │   │
│   │   ├── routes/
│   │   │   ├── chatRoutes.js
│   │   │   └── sessionRoute.js
│   │   │
│   │   └── server.js
│   │
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── data/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
└── package.json
```

---

## ⚙️ Getting Started

### Prerequisites

Make sure you have:

- Node.js 18+
- npm
- MongoDB
- Clerk account
- Stream account
- Inngest account

### 1. Clone the Repository

```bash
git clone https://github.com/varad-2003/talent-iq.git
cd talent-iq
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file:

```env
PORT=3000
NODE_ENV=development

DB_URL=your_mongodb_connection_url

INNGEST_EVENT_KEY=your_inngest_event_key
INNGEST_SIGNING_KEY=your_inngest_signing_key

STREAM_API_KEY=your_stream_api_key
STREAM_API_SECRET=your_stream_api_secret

CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

CLIENT_URL=http://localhost:5173
```

Start the backend:

```bash
npm run dev
```

The API will run on:

```text
http://localhost:3000
```

### 3. Frontend Setup

Open a second terminal:

```bash
cd frontend
npm install
```

Create a `.env` file:

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

VITE_API_URL=http://localhost:3000/api

VITE_STREAM_API_KEY=your_stream_api_key
```

Start the frontend:

```bash
npm run dev
```

The Vite development server will normally run on:

```text
http://localhost:5173
```

---

## 🔑 Environment Variables

### Backend

| Variable | Purpose |
| --- | --- |
| `PORT` | Express server port |
| `NODE_ENV` | Application environment |
| `DB_URL` | MongoDB connection string |
| `INNGEST_EVENT_KEY` | Inngest event authentication |
| `INNGEST_SIGNING_KEY` | Inngest request verification |
| `STREAM_API_KEY` | Stream public API key |
| `STREAM_API_SECRET` | Stream server-side secret |
| `CLERK_PUBLISHABLE_KEY` | Clerk public configuration |
| `CLERK_SECRET_KEY` | Clerk server secret |
| `CLIENT_URL` | Frontend origin used by CORS |

### Frontend

| Variable | Purpose |
| --- | --- |
| `VITE_CLERK_PUBLISHABLE_KEY` | Clerk frontend authentication |
| `VITE_API_URL` | Backend API base URL |
| `VITE_STREAM_API_KEY` | Stream frontend API key |

> Never commit real secrets, API keys, database credentials, or `.env` files to GitHub.

---

## 🔐 Authentication & Authorization

The backend uses Clerk Express middleware to protect authenticated routes.

The request flow is:

```text
Client Request
      ↓
Clerk Middleware
      ↓
Authenticated Clerk User ID
      ↓
MongoDB User Lookup
      ↓
req.user
      ↓
Protected Controller
```

This allows application-level data such as sessions to be associated with the authenticated MongoDB user.

---

## ⚡ Background Jobs with Inngest

Inngest handles asynchronous user synchronization.

When a user is created in Clerk:

```text
Clerk User Created
       ↓
Inngest Event
       ↓
Sync User Function
       ↓
MongoDB User
       ↓
Stream User
```

When a user is deleted:

```text
Clerk User Deleted
       ↓
Inngest Event
       ↓
Delete MongoDB User
       ↓
Delete Stream User
```

This keeps the application's database and Stream user records synchronized with Clerk.

---

## 🎥 Stream Integration

The backend initializes both Stream Chat and Stream Video using server-side credentials.

The client receives a short-lived Stream token through an authenticated API endpoint rather than receiving the Stream secret.

```text
Frontend
   ↓
Authenticated API Request
   ↓
Backend
   ↓
Create Stream Token
   ↓
Frontend
   ↓
Connect Video + Chat
```

This keeps the Stream API secret on the server.

---

## 🧪 Code Execution

Talent IQ uses the **Piston API** for remote code execution.

Currently supported languages:

```text
JavaScript
Python
Java
```

The editor sends source code and the selected language to the execution API.

The application then separates:

- Standard output
- Standard error
- Unsupported language errors
- HTTP/API failures

This provides a simple execution environment for interview coding problems without executing arbitrary code directly on the application server.

---

## 📊 Data Models

### User

The user model stores application-level information associated with Clerk authentication.

```text
User
├── clerkId
├── email
├── name
├── image
└── timestamps
```

### Session

The interview session model contains:

```text
Session
├── problem
├── difficulty
├── host
├── participant
├── status
├── callId
└── timestamps
```

The session status can be:

```text
active
completed
```

---

## 🔄 API Overview

### Session Routes

The backend exposes session APIs for operations such as:

- Creating interview sessions
- Fetching sessions
- Fetching a session by ID
- Joining sessions
- Ending sessions

### Chat Routes

The chat API provides the authenticated user with the Stream token required to initialize Stream Chat and Video on the client.

---

## 📸 Screenshots

The project contains application preview assets under:

```text
frontend/public/
```

You can add screenshots here:

```md
![Talent IQ Dashboard](frontend/public/screenshot-for-readme.png)
```

---

## 🎥 Project Demo

This project is not currently deployed as a public live application.

A walkthrough/demo video can be added here:

**[▶️ Watch Talent IQ Demo](YOUR_GOOGLE_DRIVE_VIDEO_LINK)**

> Replace `YOUR_GOOGLE_DRIVE_VIDEO_LINK` with the Google Drive video URL before publishing the README.

For a Google Drive video to work for viewers, make sure its sharing permission allows the intended audience to access it.

---

## 🧠 Engineering Highlights

- Built a complete full-stack MERN-style application from frontend to backend.
- Implemented authenticated REST APIs using Clerk + Express.
- Designed session-based interview rooms with host/participant roles.
- Integrated Stream Video and Stream Chat for real-time communication.
- Built a VS Code-like coding interface using Monaco Editor.
- Integrated external code execution through the Piston API.
- Used React Query for API caching and server-state management.
- Implemented background user synchronization with Inngest.
- Separated backend concerns into controllers, routes, middleware, models, and service utilities.
- Added session lifecycle management from creation through completion.
- Implemented protected resources and user-scoped session access.

---

## 🧪 Development Commands

### Run Backend

```bash
cd backend
npm run dev
```

### Run Frontend

```bash
cd frontend
npm run dev
```

### Build Frontend

```bash
cd frontend
npm run build
```

### Preview Frontend Build

```bash
cd frontend
npm run preview
```

### Lint Frontend

```bash
cd frontend
npm run lint
```

---

## 🔮 Future Improvements

Potential improvements for future versions:

- Automated interview scoring and AI-generated feedback.
- More programming languages.
- Persistent code submissions and execution history.
- Interview scheduling and calendar integration.
- Recruiter/admin role management.
- Candidate performance analytics.
- Problem/test-case authoring dashboard.
- Automated test-case evaluation.
- Interview recording storage and playback.
- Collaborative real-time code editing.
- Resume-based interview generation.
- AI interviewer mode.

---

## 📌 Project Status

**Status:** Portfolio / Learning Project

The current implementation focuses on the core real-time technical interview experience: authentication, session management, video communication, chat, coding, and code execution.

---

## 👨‍💻 Author

**Varad**

GitHub: **[@varad-2003](https://github.com/varad-2003)**

---

⭐ If you find the project useful or interesting, consider giving the repository a star.
