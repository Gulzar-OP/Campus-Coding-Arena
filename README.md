
# 💻 Campus Coding Arena

<p align="center">
  <strong>A Full-Stack Coding Assessment Platform for Educational Institutions</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/BullMQ-FF4438?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://campus-coding-arena.vercel.app/">
    <strong>🌐 Live Demo</strong>
  </a>
  ·
  <a href="https://github.com/Gulzar-OP/Campus-Coding-Arena/issues">
    Report Bug
  </a>
</p>

---

## 📖 Overview

Campus Coding Arena is a full-stack platform designed to simplify programming assessments in colleges and educational institutions.

It enables teachers to organize coding examinations, manage students, create programming challenges, and evaluate submissions automatically.

Students can participate in timed assessments, execute programs, receive AI-assisted hints, and track their performance.

The platform features an independent Docker-based execution engine instead of relying on third-party code execution APIs.

## 🎯 Project Objectives

- Digitize college programming examinations.
- Automate code evaluation and scoring.
- Reduce manual assessment workload.
- Provide a realistic coding examination environment.
- Manage execution requests efficiently using asynchronous queues.
- Support controlled AI-assisted learning.

## ✨ Key Features

### 👨‍🏫 Teacher Dashboard

- Student account verification and management.
- Programming problem creation and editing.
- Custom coding assessment creation.
- Configurable assessment schedules and duration.
- Unique assessment access codes.
- Problem-wise marks allocation.
- Student submission inspection.
- Assessment results and performance monitoring.

### 👨‍🎓 Student Dashboard

- Student registration and authentication.
- Access-code-based assessment participation.
- Individual assessment countdown timer.
- Integrated coding environment.
- C++ and Java programming support.
- Sample test case execution.
- Automated submission evaluation.
- Limited AI-generated programming hints.
- Personal assessment results.

### ⚙️ Custom Code Execution Engine

- Docker-based compilation and execution.
- Redis-backed request rate limiting.
- Asynchronous job processing with BullMQ.
- Standard input and output handling.
- Public and private test case evaluation.
- Compilation and execution timeouts.
- Source code and output size restrictions.
- Automatic verdict generation.

## 🛠️ Technology Stack

| Layer | Technologies |
|-------|-------------|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, HTTP-only Cookies |
| Queue Management | BullMQ |
| Rate Limiting | Redis |
| Execution Engine | Docker |
| Programming Languages | C++, Java |
| HTTP Client | Axios |
| Routing | React Router |
| UI Components | Lucide React, React Hot Toast |
| Frontend Hosting | Vercel |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Teacher] --> C[React Frontend]
    B[Student] --> C
    C --> D[Express REST API]
    D --> E[(MongoDB)]
    D --> F[Redis Rate Limiter]
    F --> G[BullMQ Job Queue]
    G --> H[Execution Worker]
    H --> I[Docker Code Runner]
    I --> J[C++ / Java Compiler]
    J --> K[Execution Result]
    K --> H
    H --> D
    D --> C
```

The application separates assessment management from program execution, allowing execution workloads to be processed independently through a job queue.

## 🔄 Assessment Workflow

```mermaid
flowchart TD
    A[Teacher Creates Problems] --> B[Create Assessment]
    B --> C[Publish Assessment]
    C --> D[Generate Access Code]
    D --> E[Verified Student Joins]
    E --> F[Start Timed Attempt]
    F --> G[Solve Problems]
    G --> H[Run Sample Tests]
    H --> I[Submit Solution]
    I --> J[Automated Evaluation]
    J --> K[Finish Assessment]
    K --> L[Store Final Result]
```

## ⚡ Run Code vs Submit Code

| Feature | Run Code | Submit Code |
|---------|----------|-------------|
| Purpose | Debugging | Final evaluation |
| Sample test cases | Yes | Yes |
| Hidden test cases | No | Yes |
| Database persistence | No | Yes |
| Marks calculation | No | Yes |
| Execution queue | BullMQ | BullMQ |

Temporary debugging executions are not stored in MongoDB, reducing unnecessary database writes.

## 🤖 AI-Assisted Hints

The assessment environment includes a controlled AI assistance feature that helps students understand programming problems.

- Available during active student assessments.
- Configurable usage limit.
- Default allowance of three prompts per assessment.
- Designed to provide guidance rather than complete solutions.

## 🔐 Security and Resource Management

The platform's protection mechanisms include:

- JWT-based authentication.
- Role-based access control.
- Teacher-approved student accounts.
- Server-side assessment deadline validation.
- Protection against repeated final submissions.
- Restricted access to hidden test cases.
- API key authentication between services.
- Redis-based request throttling.
- Compilation and execution resource limits.

Production-grade isolation and security hardening remain important before deploying the runner for untrusted workloads.

## 📊 Automated Evaluation

Submitted programs are evaluated against the problem's test cases.

Supported verdicts include:

| Verdict | Meaning |
|---------|---------|
| Accepted | All required tests passed |
| Wrong Answer | Output differs from expected result |
| Compilation Error | Program failed to compile |
| Runtime Error | Program failed during execution |
| Time Limit Exceeded | Execution exceeded its deadline |

Marks are calculated on the backend using the configured problem scores and evaluation results.

## 📂 Project Structure

```text
Campus-Coding-Arena/
│
├── frontend/
│   └── React application
│
├── backend/
│   └── Express API and assessment logic
│
├── code-runner-service/
│   └── Docker-based execution engine
│
├── docker-compose.yml
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- MongoDB
- Redis
- Docker and Docker Compose
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Gulzar-OP/Campus-Coding-Arena.git

cd Campus-Coding-Arena
```

### 2. Install Backend Dependencies

```bash
cd backend
npm install
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory.

Example configuration:

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secure_jwt_secret
JWT_EXPIRES_IN=7d

REDIS_HOST=localhost
REDIS_PORT=6379

CODE_RUNNER_URL=http://localhost:10000
CODE_RUNNER_API_KEY=your_runner_api_key
```

Configure the runner with the matching API key and required execution limits.

Additional variables may be required by the current service configuration.

### 4. Configure Docker Services

From the project root, review the Docker Compose configuration and start the configured services.

```bash
docker compose up --build -d
```

### 5. Install Frontend Dependencies

```bash
cd frontend
npm install
npm run dev
```

Configure the frontend API URL and start the backend using its package.json start or development script.

Open the local URL displayed by Vite.

> Never commit environment files, API keys, database credentials, or JWT secrets to GitHub.

## 📈 Scalability Design

The application is designed for small institutional deployments, targeting approximately 200 students.

Its architecture uses:

- Asynchronous execution queues.
- Configurable execution concurrency.
- Request throttling.
- Independent execution services.
- Reduced database writes during debugging.
- Persistent final assessment records.

The target capacity has not been presented as a verified load-testing benchmark.

## 🗺️ Future Roadmap

- [ ] Advanced teacher analytics
- [ ] Plagiarism detection
- [ ] Code similarity analysis
- [ ] Contest mode and leaderboards
- [ ] CSV result export
- [ ] Bulk student registration
- [ ] Email notifications
- [ ] Additional programming languages
- [ ] Queue monitoring and health checks
- [ ] Production security hardening


## 👨‍💻 Project Team

Campus Coding Arena is a collaborative project developed to simplify coding assessments and automate programming evaluations in educational institutions.

| Team Member | Role |
|-------------|------|
| Gulzar Hussain | Co-Developer |
| Gouranga Bhunai | Co-Developer |

### 🏫 Institution

Haldia Institute of Technology

## 🤝 Acknowledgements

This project is the result of collaborative development, problem-solving, research, and a shared interest in building scalable educational technology solutions.

---

<p align="center">
  Developed with ❤️ by <strong>Gulzar Hussain & Gouranga Bhunai</strong>
</p>

<p align="center">
  ⭐ Star this repository if you find it useful!
</p>

## 👨‍💻 Developer

### Gulzar Hussain

B.Tech in Computer Science and Engineering  
Artificial Intelligence & Machine Learning  
Haldia Institute of Technology

Interested in Full-Stack Development, Artificial Intelligence, Machine Learning, and Software Engineering.

- GitHub: [Gulzar-OP](https://github.com/Gulzar-OP)
- Portfolio: [Visit Portfolio](https://portfolio-zeta-eosin-38.vercel.app/)
- LinkedIn: [Gulzar Hussain](https://www.linkedin.com/in/gulzarhussain-ai/)

---

