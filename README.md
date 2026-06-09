# CollabEdit: Real-Time Collaborative Code Editor 🚀

A high-performance, containerized, real-time collaborative code editor built for developers. This project features a React frontend powered by the Monaco Editor, syncing edit sessions instantly via Yjs and WebSockets with an Express/Socket.io backend. The entire application is fully dockerized with optimized multi-stage builds, ready for deployment to AWS (Amazon EC2, ECS, or App Runner).

---

## 🌟 Features

- **Real-Time Collaborative Editing**: Seamless sync of text and code edits between multiple connected users using CRDTs (Conflict-free Replicated Data Types) via [Yjs](https://yjs.dev/).
- **Monaco Editor Integration**: Provides a rich developer experience with syntax highlighting, auto-completions, and code formatting (matching the VS Code editor experience).
- **Active User Tracking**: Dynamic sidebar showcasing all connected users in real time.
- **Dockerized Architecture**: Standardized, production-grade multi-stage Dockerfile that builds the React static assets, copies them to the Node.js public folder, and runs the entire app inside a lightweight container.
- **Built-in Health Checks**: Configured Docker health check endpoints to ensure high availability and seamless load balancer target status.

---

## 🛠️ Technology Stack

### Frontend
- **Framework**: React 19 (Vite-powered for rapid development)
- **Editor**: Monaco Editor (`@monaco-editor/react`)
- **Styling**: Tailwind CSS v4 (configured with the Vite plugin)
- **State Collaboration**: `yjs` & `y-monaco`
- **Real-time Provider**: `y-socket.io`

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **WebSockets**: Socket.io
- **State Synchronization**: `y-socket.io` (handles yjs documents over socket.io connection)

### DevOps & Deployment
- **Containerization**: Docker (Multi-stage build)
- **Cloud Infrastructure**: Ready for AWS (EC2, ECS / Fargate, App Runner)

---

## 📂 Project Structure

```text
docker-aws-main/
├── Frontend/           # React 19 Client Code
│   ├── src/            # Source components (App.jsx, main.jsx)
│   ├── public/         # Static assets
│   ├── package.json    # Frontend dependencies and scripts
│   └── vite.config.js  # Vite bundler configuration
│
├── Backend/            # Node.js + Express WebSocket Server
│   ├── public/         # Served client build (in container)
│   ├── server.js       # Express & Socket.io server logic
│   └── package.json    # Backend dependencies and scripts
│
├── dockerfile          # Multi-stage production Docker build
├── .dockerignore       # Docker ignore configuration
├── .gitignore          # Git ignore files
└── README.md           # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
Make sure you have the following installed:
- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [Docker](https://www.docker.com/)

---

### 1. Running Locally (Development Mode)

To run the client and server separately in development mode with hot-reloading:

#### Step 1: Start the Backend Server
Navigate to the `Backend` directory:
```bash
cd Backend
npm install
npm run dev
```
The backend server will start running on port `3000`.

#### Step 2: Start the Frontend App
Navigate to the `Frontend` directory:
```bash
cd Frontend
npm install
npm run dev
```
The frontend application will boot up at `http://localhost:5173`. Open this URL in multiple browser windows with different username queries (e.g. `?username=Alice` and `?username=Bob`) to test real-time collaboration.

---

### 2. Running with Docker (Production Mode)

In production, the frontend is pre-built and served directly by the backend Node.js server. This allows you to deploy a single, self-contained container.

#### Step 1: Build the Docker Image
From the root directory of the project, run:
```bash
docker build -t collab-edit .
```
This multi-stage build will:
1. Boot up a temporary Node environment.
2. Compile and build the Frontend into static production assets (`dist/`).
3. Copy those assets to the Backend’s `public/` directory.
4. Install backend dependencies and spin up the production-ready Node/Express app.

#### Step 2: Run the Docker Container
```bash
docker run -d -p 3000:3000 --name collab-edit-instance collab-edit
```
Open `http://localhost:3000` in your browser to interact with the full app.

#### Step 3: Verify Health Check
The Dockerfile includes an internal health check command:
```bash
docker ps
```
Look for `(healthy)` under the `STATUS` column to verify that the container is fully active and passing its health checks.

---

## ☁️ Cloud Deployment (AWS)

This application is designed to be easily deployed on AWS:

1. **Amazon ECR (Elastic Container Registry)**: Push your built Docker image to ECR.
2. **Amazon ECS (Elastic Container Service) with AWS Fargate**: Run the container serverless. Ensure sticky sessions are enabled if using a load balancer (due to WebSockets/Socket.io).
3. **AWS App Runner**: For a simpler CI/CD deployment, configure App Runner to auto-deploy changes from your ECR image or GitHub repository.
4. **AWS EC2**: Run the Docker container directly on a standard EC2 instance behind an Application Load Balancer.
