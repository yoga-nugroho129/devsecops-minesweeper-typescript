# 💣 Modern Minesweeper — Repository Aplikasi DevSecOps

<p align="center">
  <a href="./README.md">English</a> | <strong>Bahasa Indonesia</strong>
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

> **Repository Infrastruktur:** [`yoga-nugroho129/devsecops-minesweeper-infrastructure`](https://github.com/yoga-nugroho129/devsecops-minesweeper-infrastructure)

---

## 📌 Ringkasan Project

Repository ini menyimpan **source code aplikasi, automated testing, konfigurasi containerization, dan pipeline CI/CD Jenkins** untuk project portfolio **DevSecOps Minesweeper**.

Aplikasi ini adalah game web Minesweeper modern yang responsif berbasis **React 18, TypeScript, Vite, dan Tailwind CSS**. Selain berfungsi sebagai aplikasi frontend, repository ini menjadi workload utama untuk mempraktikkan workflow DevSecOps end-to-end: automated testing beserta coverage, static code analysis (SAST), multi-stage container build, vulnerability scanning, deployment berbasis GitOps ke Kubernetes, dan monitoring infrastruktur.

---

## 📂 Arsitektur Dua Repository

Project memisahkan source code aplikasi dari konfigurasi infrastruktur dan desired state deployment ke dalam dua repository GitHub yang independen:

| Repository | Fungsi | Isi Utama |
| :--- | :--- | :--- |
| **`devsecops-minesweeper-typescript`** *(repository ini)* | Source code aplikasi & pipeline CI | Source React + TypeScript, unit test Vitest, `Dockerfile`, `nginx/default.conf`, `sonar-project.properties`, `Jenkinsfile` |
| [**`devsecops-minesweeper-infrastructure`**](https://github.com/yoga-nugroho129/devsecops-minesweeper-infrastructure) | Infrastruktur & desired state GitOps | Ansible playbooks, CI Compose (SonarQube + PostgreSQL), Kubernetes manifests (`kubernetes/minesweeper/`), monitoring Prometheus/Grafana |

---

## 🏗️ Topologi 3 VPS

Ekosistem DevSecOps berjalan di atas **3 node VPS** (masing-masing **2 vCPU**, **4 GB RAM**, **60 GB storage**, **Ubuntu 24.04.5 LTS**):

| Node / Alias | Peran | Layanan & Tools |
| :--- | :--- | :--- |
| **`vps1-cicd`** | CI/CD Server | Jenkins (native + Docker Agent Plugin), Docker Engine, SonarQube + PostgreSQL (Docker Compose), Trivy |
| **`vps2-control`** | Kubernetes Control Plane | K3s Server, Argo CD, Monitoring Stack (`kube-prometheus-stack`) |
| **`vps3-worker`** | Kubernetes Worker | K3s Agent, Pod Minesweeper (3 replicas), Node Exporter |

---

## 🔄 Pipeline CI/CD & GitOps (`Jenkinsfile`)

Setiap push ke GitHub memicu Jenkins Declarative Pipeline melalui **GitHub Webhook** (tanpa Poll SCM). Jenkins tidak menjalankan `kubectl apply` secara langsung—melainkan memperbarui image tag di Infrastructure Repository, lalu **Argo CD** menyinkronkan perubahan ke cluster K3s.

```mermaid
flowchart LR
  subgraph AppRepo["📦 Application Repo (Repository Ini)"]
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
    Push --> UpdateTag["9. Update Image Tag di deployment.yaml"]
    UpdateTag --> Argo["10. Argo CD Automatic Sync (prune & selfHeal)"]
    Argo --> K3s["☸️ K3s Cluster (3 Replicas + Traefik Ingress)"]
  end
```

### Tahapan Pipeline
1. **Checkout**: Mengambil source code melalui `checkout scm`.
2. **Install Dependencies**: Menjalankan `npm ci` di dalam container Docker agent `node:24-alpine3.22`.
3. **Test & Coverage**: Menjalankan `npm run test:coverage` (Vitest dengan provider `v8`) dan menghasilkan `coverage/lcov.info`.
4. **Build**: Melakukan kompilasi TypeScript dan bundling aplikasi (`tsc && vite build`).
5. **SonarQube Analysis & Quality Gate**: Menjalankan `sonar-scanner` (berdasarkan `sonar-project.properties`) dan menunggu hasil Quality Gate (`abortPipeline: true`).
6. **Docker Build**: Membangun image `linux/amd64` dengan tag `devsecops-minesweeper:${BUILD_NUMBER}`.
7. **Trivy Scan**: Memindai kerentanan `HIGH,CRITICAL` pada image menggunakan `--exit-code 0` (mode informatif).
8. **Push Docker Hub**: Mempublikasikan `docker.io/<username>/devsecops-minesweeper:${BUILD_NUMBER}` dan `:latest` menggunakan credential `dockerhub-credentials`.
9. **Test Infrastructure SSH & Update Infrastructure Repository**: Memverifikasi akses SSH (`github-infrastructure-ssh`), memperbarui image tag pada `kubernetes/minesweeper/deployment.yaml`, lalu commit dan push ke branch `main` di `devsecops-minesweeper-infrastructure`.
10. **Argo CD Sync**: Argo CD otomatis menyinkronkan image terbaru ke namespace `minesweeper`, yang terekspos melalui Traefik Ingress pada `minesweeper.cycylearninglab.com`.

---

## 🐳 Containerization & Nginx (`Dockerfile`)

Aplikasi dikemas menggunakan **multi-stage Docker build**:
- **Builder Stage (`node:24-alpine3.22`)**: Menginstal dependency dengan `npm ci` dan menjalankan `npm run build` untuk menghasilkan `/app/dist`.
- **Runtime Stage (`nginx:stable-alpine`)**: Hanya menyalin hasil build statis dan [nginx/default.conf](./nginx/default.conf), memvalidasi konfigurasi dengan `nginx -t`, dan mengekspos port `80`.
- **Aturan SPA & Caching**:
  - `try_files $uri $uri/ /index.html;` menangani client-side routing.
  - `/assets/` menggunakan `expires 1y` dan `Cache-Control "public, immutable"`.
  - `/index.html` menggunakan `Cache-Control "no-cache"` agar versi terbaru langsung dimuat setelah deployment.

---

## 🎮 Fitur Aplikasi Frontend

- 🌐 **Bilingual UI (EN / ID)**: Pengalih bahasa bawaan (🇬🇧 English / 🇮🇩 Indonesia).
- 🎯 **Preset Kesulitan & Custom Grid**: Beginner (8×8, 10 ranjau), Intermediate (16×16, 40 ranjau), Expert (16×30, 99 ranjau), serta Custom (4×4 hingga 40×40).
- 🛡️ **First-Click Safety**: Klik pertama dijamin aman dan membuka area awal.
- ⚡ **Chord Action**: Klik/klik ganda pada angka yang sudah terbuka jika jumlah bendera di sekitarnya sudah sesuai.
- ⏱️ **Counter LCD Retro & Audio**: Penghitung ranjau/waktu bergaya digital dan efek suara berbasis Web Audio API dengan tombol mute.
- 🧪 **Automated Testing**: Unit dan integration test menggunakan Vitest, React Testing Library, serta laporan coverage `v8`.

---

## 🚀 Pengembangan & Pengujian Lokal

### 1. Instal Dependency & Jalankan Dev Server
```bash
npm ci
npm run dev
```
Buka `http://localhost:5173` di browser.

### 2. Jalankan Test & Coverage
```bash
# Jalankan seluruh unit & integration test
npm test

# Jalankan test dalam mode watch
npm run test:watch

# Hasilkan laporan coverage (text, json, html, lcov)
npm run test:coverage
```
Lihat laporan HTML coverage di `coverage/index.html`.

### 3. Build & Jalankan Container Docker Lokal
```bash
# Build image
docker build -t devsecops-minesweeper:local .

# Jalankan container di port 8080
docker run -d -p 8080:80 --name minesweeper-app devsecops-minesweeper:local
```
Buka `http://localhost:8080` di browser.

---

## 📁 Struktur Repository

```text
devsecops-minesweeper-typescript/
├── assets/
│   └── preview.png               # Screenshot preview aplikasi saat berjalan
├── nginx/
│   └── default.conf              # Konfigurasi Nginx production untuk SPA & cache header
├── src/
│   ├── __tests__/                # Integration test aplikasi
│   ├── components/               # Komponen UI (Board, Cell, Header, Modals, LanguageToggle)
│   ├── test/                     # Setup Vitest & mock Web Audio
│   ├── types/                    # Definisi interface TypeScript
│   ├── utils/                    # Logika game, Web Audio, i18n
│   ├── App.tsx                   # Komponen root React
│   └── main.tsx                  # Entry point aplikasi
├── .dockerignore                 # File yang dikecualikan dari Docker build context
├── Dockerfile                    # Multi-stage build Node 24 -> Nginx Alpine
├── Jenkinsfile                   # Declarative CI/CD & GitOps trigger pipeline
├── package.json                  # Daftar dependency dan npm scripts
├── sonar-project.properties      # Konfigurasi SonarQube & laporan coverage lcov
├── vite.config.ts                # Konfigurasi Vite & Vitest
├── README.md                     # Dokumentasi Bahasa Inggris
└── README.id.md                  # Dokumentasi Bahasa Indonesia
```
