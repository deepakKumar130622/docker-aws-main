# Collaborative Real-Time Code Editor

A professional, containerized real-time collaborative code editor application. This project enables multiple users to join a shared workspace, see active participants, and write/edit code simultaneously with conflict-free replication (CRDTs). 

It is designed with a modern Node.js/Express backend, a React/Tailwind frontend, Monaco Editor integration, and is fully containerized using Docker for production-ready deployment (e.g., to AWS ECS, EC2, or App Runner).

---

## 🚀 Key Features

- **Real-Time Collaboration:** Conflict-free collaborative text editing using **Yjs** (CRDT library) and Monaco editor bindings.
- **WebSocket Synchronization:** Low-latency networking and real-time state synchronization powered by **Socket.IO**.
- **User Presence Tracking:** Live user list displaying active collaborators currently connected to the workspace.
- **Rich Editor Experience:** Features syntax highlighting, auto-completion, and code formatting powered by Microsoft's **Monaco Editor** (the engine behind VS Code).
- **Multi-Stage Dockerization:** Fully containerized setup featuring a multi-stage Docker build that builds the Vite frontend assets, serves them statically via the Express backend, and configures built-in health checks.
- **AWS Ready:** Architected to run on cloud platforms (AWS) with clean environment segregation and optimized container configurations.

---

## 🛠️ Tech Stack

### Frontend
- **React (v19)** — Single-page application framework.
- **Vite** — High-performance frontend bundler.
- **Monaco Editor** (`@monaco-editor/react`) — Core code editor UI.
- **Yjs & y-monaco** — CRDT implementation for editor bindings.
- **Tailwind CSS** — Modern utility-first CSS styling.

### Backend
- **Node.js & Express** — Web server framework hosting the API and static frontend build.
- **Socket.IO & y-socket.io** — Real-time bidirectional event-based communication and collaborative synchronization provider.

### DevOps & Infrastructure
- **Docker** — Containerization platform (configured with a lightweight Alpine-based multi-stage build).
- **AWS** — Targeted deployment platform for cloud scaling.

---

## ⚙️ Project Architecture

The application uses a unified client-server architecture designed for simple scaling:

```mermaid
graph TD
    subgraph Client [Client Browser]
        React[React UI]
        Monaco[Monaco Editor]
        YDoc[Y.Doc Local CRDT]
        React --> Monaco
        Monaco <-->|y-monaco| YDoc
    end

    subgraph Server [Backend Container]
        Express[Express Server]
        SocketIO[Socket.IO Server]
        YSocket[y-socket.io Server]
        Express --- SocketIO
        SocketIO <-->|Sync Events| YSocket
    end

    YDoc <-->|WebSocket Connection| SocketIO
    Client -->|Serves Static Files| Express
```

---

## 📦 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v20+ recommended)
- [Docker](https://www.docker.com/) (optional, for running containerized)

### Local Development Setup

#### 1. Run the Backend Server
```bash
# Navigate to the Backend directory
cd Backend

# Install dependencies
npm install

# Start the backend server (runs on port 3000)
node server.js
```

#### 2. Run the Frontend Development Server
```bash
# Navigate to the Frontend directory
cd Frontend

# Install dependencies
npm install

# Start Vite dev server (runs on port 5173 by default)
npm run dev
```

### Docker Deployment (Production Build)

You can run the entire unified stack in a single container using the root `dockerfile`:

```bash
# Build the Docker image from the root directory
docker build -t collab-editor .

# Run the container mapping port 3000
docker run -p 3000:3000 collab-editor
```
Once running, the application will be available at `http://localhost:3000`.

---

## 📋 Roadmap & Future Improvements
- [ ] Add support for multiple rooms/workspaces.
- [ ] Implement language selection dropdown dynamically updating Monaco language settings.
- [ ] Add persistence (database integration like MongoDB/PostgreSQL) to save document states.
- [ ] Integrate JWT authentication for secure workspace access.
- [ ] Configure CI/CD pipeline via GitHub Actions to deploy to AWS (EC2/ECS).
