# 💣 Modern Minesweeper — DevSecOps Application Repository

<p align="center">
  <strong>English</strong> | <a href="./README.id.md">Bahasa Indonesia</a>
</p>

<p align="center">
  <img src="./assets/preview.png" alt="Minesweeper Modern Preview" width="650" style="border-radius: 12px; box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.4);" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Application%20Repo-blue?style=flat-square" alt="Project" />
  <img src="https://img.shields.io/badge/Architecture-Two--Repo%20GitOps-purple?style=flat-square" alt="Architecture" />
  <img src="https://img.shields.io/badge/Orchestrator-K3s%20Kubernetes-326ce5?logo=kubernetes&style=flat-square" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/GitOps-Argo%20CD-ef6b48?logo=argo&style=flat-square" alt="Argo CD" />
  <img src="https://img.shields.io/badge/CI%2FCD-Jenkins-d33833?logo=jenkins&style=flat-square" alt="Jenkins" />
  <br />
  <img src="https://img.shields.io/badge/React-18.3-61dafb?logo=react&style=flat-square" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5.7-3178c6?logo=typescript&style=flat-square" alt="TypeScript" />
  <img src="https://img.shields.io/badge/TailwindCSS-3.4-38bdf8?logo=tailwindcss&style=flat-square" alt="Tailwind" />
  <img src="https://img.shields.io/badge/Docker-Multi--Stage-2496ed?logo=docker&style=flat-square" alt="Docker" />
  <img src="https://img.shields.io/badge/Nginx-Alpine-009639?logo=nginx&style=flat-square" alt="Nginx" />
  <img src="https://img.shields.io/badge/Tests-Vitest-6e9f18?logo=vitest&style=flat-square" alt="Vitest" />
</p>

> **Infrastructure Repository:** [`yoga-nugroho129/devsecops-minesweeper-infrastructure`](https://github.com/yoga-nugroho129/devsecops-minesweeper-infrastructure)

---

## 📌 Project Overview

This repository contains the **application source code, automated tests, containerization setup, and Jenkins CI/CD pipeline** for the **DevSecOps Minesweeper** portfolio project.

The application is a modern, responsive Minesweeper web game built with **React 18, TypeScript, Vite, and Tailwind CSS**. Rather than being just a standalone frontend app, it serves as the practical workload to demonstrate an end-to-end DevSecOps workflow: automated testing with coverage, static code analysis (SAST), multi-stage container packaging, vulnerability scanning, GitOps-driven deployment to Kubernetes, and infrastructure monitoring.

---

## 📂 Two-Repository Architecture

The project separates application concerns from infrastructure and deployment state across two independent GitHub repositories:

| Repository | Purpose | Key Contents |
| :--- | :--- | :--- |
| **`devsecops-minesweeper-typescript`** *(this repo)* | Application source & CI pipeline | React + TypeScript source, Vitest tests, `Dockerfile`, `nginx/default.conf`, `sonar-project.properties`, `Jenkinsfile` |
| [**`devsecops-minesweeper-infrastructure`**](https://github.com/yoga-nugroho129/devsecops-minesweeper-infrastructure) | Infrastructure & GitOps desired state | Ansible playbooks, CI Compose (SonarQube + PostgreSQL), Kubernetes manifests (`kubernetes/minesweeper/`), Prometheus/Grafana monitoring |

---

## 🏗️ 3-Node VPS Topology

The DevSecOps ecosystem runs on **3 VPS nodes** (each with **2 vCPU**, **4 GB RAM**, **60 GB storage**, **Ubuntu 24.04.5 LTS**):

| Node / Alias | Role | Services & Tools |
| :--- | :--- | :--- |
| **`vps1-cicd`** | CI/CD Server | Jenkins (native + Docker Agent Plugin), Docker Engine, SonarQube + PostgreSQL (Docker Compose), Trivy |
| **`vps2-control`** | Kubernetes Control Plane | K3s Server, Argo CD, Monitoring Stack (`kube-prometheus-stack`) |
| **`vps3-worker`** | Kubernetes Worker | K3s Agent, Minesweeper Pods (3 replicas), Node Exporter |

---

## 🔄 CI/CD & GitOps Pipeline (`Jenkinsfile`)

Every push to GitHub triggers the Jenkins Declarative Pipeline via **GitHub Webhook** (no Poll SCM). Jenkins never runs `kubectl apply` directly—instead, it updates the image tag in the Infrastructure Repository and lets **Argo CD** reconcile the K3s cluster.

```mermaid
flowchart LR
  subgraph AppRepo["📦 Application Repo (This Repo)"]
    Dev["Developer Push"] --> Git["GitHub Webhook"]
  end

  subgraph CIServer["🛠️ VPS 1: Jenkins Pipeline"]
    Git --> Checkout["1. Checkout"]
    Checkout --> Deps["2. npm ci (Docker Agent)"]
    Deps --> Test["3. Vitest & Coverage"]
    Test --> Build["4. tsc && vite build"]
    Build --> Sonar["5. SonarQube SAST & Quality Gate"]
    Sonar --> DockerBuild["6. Docker Build (linux/amd64)"]
    DockerBuild --> Trivy["7. Trivy Scan (HIGH/CRITICAL)"]
    Trivy --> Push["8. Push Image (:BUILD_NUMBER & :latest)"]
  end

  subgraph GitOps["⚙️ Infrastructure Repo & Argo CD"]
    Push --> UpdateTag["9. Update deployment.yaml Image Tag"]
    UpdateTag --> Argo["10. Argo CD Automatic Sync (prune & selfHeal)"]
    Argo --> K3s["☸️ K3s Cluster (3 Replicas + Traefik Ingress)"]
  end
```

### Pipeline Stages Summary
1. **Checkout**: Checks out source code via `checkout scm`.
2. **Install Dependencies**: Runs `npm ci` inside a `node:24-alpine3.22` Docker agent.
3. **Test & Coverage**: Runs `npm run test:coverage` (Vitest with `v8` provider) and outputs `coverage/lcov.info`.
4. **Build**: Compiles TypeScript and bundles the app (`tsc && vite build`).
5. **SonarQube Analysis & Quality Gate**: Runs `sonar-scanner` (configured in `sonar-project.properties`) and waits for the Quality Gate (`abortPipeline: true`).
6. **Docker Build**: Builds a `linux/amd64` image tagged `devsecops-minesweeper:${BUILD_NUMBER}`.
7. **Trivy Scan**: Scans the built image for `HIGH,CRITICAL` vulnerabilities with `--exit-code 0` (informative reporting mode).
8. **Push Docker Hub**: Pushes `docker.io/<username>/devsecops-minesweeper:${BUILD_NUMBER}` and `:latest` using `dockerhub-credentials`.
9. **Test Infrastructure SSH & Update Infrastructure Repository**: Verifies SSH access (`github-infrastructure-ssh`), updates the image tag in `kubernetes/minesweeper/deployment.yaml`, commits, and pushes to `main` on `devsecops-minesweeper-infrastructure`.
10. **Argo CD Sync**: Argo CD automatically syncs the new image to the `minesweeper` namespace, exposed via Traefik Ingress at `minesweeper.cycylearninglab.com`.

---

## 🐳 Containerization & Nginx (`Dockerfile`)

The application is packaged using a **multi-stage Docker build**:
- **Builder Stage (`node:24-alpine3.22`)**: Installs production/build dependencies with `npm ci` and runs `npm run build` to produce `/app/dist`.
- **Runtime Stage (`nginx:stable-alpine`)**: Copies only the compiled static assets and [nginx/default.conf](./nginx/default.conf), validates config with `nginx -t`, and exposes port `80`.
- **SPA & Caching Rules**:
  - `try_files $uri $uri/ /index.html;` handles client-side routing.
  - `/assets/` uses `expires 1y` and `Cache-Control "public, immutable"`.
  - `/index.html` uses `Cache-Control "no-cache"` so new deployments are picked up immediately.

---

## 🎮 Frontend Application Features

- 🌐 **Bilingual UI (EN / ID)**: Built-in language switcher (🇬🇧 English / 🇮🇩 Indonesia).
- 🎯 **Difficulty Presets & Custom Grid**: Beginner (8×8, 10 mines), Intermediate (16×16, 40 mines), Expert (16×30, 99 mines), and Custom (4×4 up to 40×40).
- 🛡️ **First-Click Safety**: First click is guaranteed safe and opens an initial area.
- ⚡ **Chord Action**: Click/double-click revealed numbers when matching flags are placed to reveal adjacent cells.
- ⏱️ **Retro LCD Counters & Audio**: Digital mine/timer counters and synthesized Web Audio API sound effects with mute toggle.
- 🧪 **Automated Testing**: Unit and integration tests with Vitest, React Testing Library, and `v8` coverage reporting.

---

## 🚀 Local Development & Testing

### 1. Install Dependencies & Run Dev Server
```bash
npm ci
npm run dev
```
Open `http://localhost:5173` in your browser.

### 2. Run Tests & Coverage
```bash
# Run unit & integration tests
npm test

# Run tests in watch mode
npm run test:watch

# Generate coverage report (text, json, html, lcov)
npm run test:coverage
```
View the HTML coverage report at `coverage/index.html`.

### 3. Build & Run Docker Container Locally
```bash
# Build image
docker build -t devsecops-minesweeper:local .

# Run container on port 8080
docker run -d -p 8080:80 --name minesweeper-app devsecops-minesweeper:local
```
Open `http://localhost:8080` in your browser.

---

## 📁 Repository Structure

```text
devsecops-minesweeper-typescript/
├── assets/
│   └── preview.png               # Running application preview screenshot
├── nginx/
│   └── default.conf              # Production Nginx SPA routing & cache headers
├── src/
│   ├── __tests__/                # App integration tests
│   ├── components/               # UI components (Board, Cell, Header, Modals, LanguageToggle)
│   ├── test/                     # Vitest setup & Web Audio mocks
│   ├── types/                    # TypeScript interfaces
│   ├── utils/                    # Game logic, Web Audio, i18n
│   ├── App.tsx                   # Root React component
│   └── main.tsx                  # Application entry point
├── .dockerignore                 # Files excluded from Docker build context
├── Dockerfile                    # Multi-stage Node 24 -> Nginx Alpine build
├── Jenkinsfile                   # Declarative CI/CD & GitOps trigger pipeline
├── package.json                  # Dependencies and npm scripts
├── sonar-project.properties      # SonarQube project & lcov coverage config
├── vite.config.ts                # Vite & Vitest configuration
├── README.md                     # English documentation
└── README.id.md                  # Bahasa Indonesia documentation
```
