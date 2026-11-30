<div align="center">

# ☸️ AI-Powered Kubernetes Deployment Assistant

**An AI-driven DevOps automation platform that analyzes GitHub repositories, generates Dockerfiles, builds & pushes container images, and deploys workloads to an AWS Kops Kubernetes cluster via Model Context Protocol (MCP) servers.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Llama%203.1%20(8B)-000000?style=for-the-badge&logo=ollama&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-FastMCP%20(stdio)-6366F1?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Container%20Engine-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Kops%20on%20AWS-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)

[Overview](#-overview) •
[Architecture](#-architecture) •
[Key Features](#-key-features) •
[MCP Servers](#-mcp-servers--tools) •
[Getting Started](#-getting-started) •
[Screenshots](#-screenshots) •
[Testing](#-verification--testing)

</div>

---

## 📖 Overview

Deploying applications from source code to Kubernetes typically requires switching across multiple tools—inspecting repositories, writing Dockerfiles, building and pushing images, crafting Kubernetes manifests, and checking LoadBalancer provisioning.

The **AI-Powered Kubernetes Deployment Assistant** unifies this entire lifecycle behind an interactive **Streamlit** dashboard powered by **Ollama (`llama3.1:8b`)** and modular **FastMCP** servers communicating over `stdio`:

1. **Select** any accessible GitHub repository and branch directly from the UI.
2. **Analyze** the codebase using deterministic stack detection combined with local LLM insights.
3. **Containerize & Push** by cloning the repository, auto-generating a production-ready `Dockerfile` (when absent), building the Docker image, and pushing it to Docker Hub.
4. **Deploy to Kubernetes** by provisioning the target namespace, Deployment, replica count, resource limits, and AWS LoadBalancer Service, then inspecting live pod status and the public application URL.

---

## 🏗 Architecture

<div align="center">
  <img src="Architecture-new.png" alt="AI Kubernetes Deployment Assistant Architecture" width="100%" />
</div>

### End-to-End Pipeline Flow

```mermaid
flowchart LR
    A["👤 User<br/>(Streamlit UI)"] --> B["1️⃣ GitHub MCP<br/>List Repos & Branches"]
    B --> C["2️⃣ Repository Analyzer<br/>Deterministic + Ollama LLM"]
    C --> D["3️⃣ Git MCP<br/>Clone Branch to Workspace"]
    D --> E["4️⃣ Dockerfile Generator<br/>Template or Ollama Fallback"]
    E --> F["5️⃣ Docker MCP<br/>Build & Push to Docker Hub"]
    F --> G["6️⃣ Kubernetes MCP<br/>Namespace + Deployment + LoadBalancer"]
    G --> H["🌐 Live Application<br/>AWS ELB / Cluster Endpoint"]
```

### Architectural Layers

| Layer | Component | Responsibility |
| :--- | :--- | :--- |
| **Presentation** | [`frontend/app.py`](frontend/app.py) | 4-step Streamlit dashboard with repository/branch selectors, AI analysis JSON viewer, build pipeline controls, and tabbed Kubernetes deployment status. |
| **Orchestration** | [`services/deployment_orchestrator.py`](services/deployment_orchestrator.py), [`services/deployment_service.py`](services/deployment_service.py) | Coordinates Git cloning, workspace inspection, Dockerfile generation, Docker image build/push, and Kubernetes rollout monitoring. |
| **AI & Analysis** | [`services/repository_analyzer.py`](services/repository_analyzer.py), [`services/ai_analyzer.py`](services/ai_analyzer.py), [`services/ollama_service.py`](services/ollama_service.py), [`services/dockerfile_generator.py`](services/dockerfile_generator.py) | Combines rule-based stack detection with Ollama (`llama3.1:8b`) for architecture recommendations and fallback Dockerfile generation. |
| **MCP Tooling** | [`mcp_servers/`](mcp_servers) | Independent **FastMCP** servers wrapping PyGithub, Git, Docker CLI, and `kubectl` over `stdio` transport. |
| **Infrastructure** | Docker Hub, AWS EC2, Kops Kubernetes Cluster | Hosts pushed container images and runs Pod workloads exposed via Kubernetes `LoadBalancer` services. |

---

## ✨ Key Features

- **Unified 4-Step Deployment GUI**: Guided Streamlit workflow (`Select Repository` → `Repository Analysis` → `Clone, Build & Push` → `Kubernetes Deployment`).
- **Modular MCP Architecture**: Clean separation of concerns across dedicated GitHub, Git, Docker, and Kubernetes FastMCP servers (`stdio` transport).
- **Hybrid Repository Intelligence**:
  - **Deterministic detection** inspects root files (`package.json`, `requirements.txt`, `pyproject.toml`, `pom.xml`, `build.gradle`, `go.mod`, `Cargo.toml`, `Dockerfile`, `docker-compose.yml`, Kubernetes manifests).
  - **AI analysis** via Ollama (`llama3.1:8b`) outputs structured JSON covering language, framework, likely application port, Docker strategy, Kubernetes strategy, and DevOps recommendations.
- **Smart Dockerfile Generation**: Automatically generates a `Dockerfile` if one is missing in the repository using optimized templates or Ollama LLM fallback.
- **Automated Docker Registry Pipeline**: Sanitizes repository names into valid image tags (`<DOCKER_USERNAME>/<repo>:latest`), builds the context, and pushes to Docker Hub.
- **One-Click Kubernetes Rollout**: Creates the target namespace, applies a `Deployment` (with configurable replicas, container port, and CPU/memory requests & limits), creates a `LoadBalancer` `Service`, checks pod health, and retrieves the external LoadBalancer URL.

---

## 🔌 MCP Servers & Tools

All MCP servers are built with **FastMCP** and invoked asynchronously via `mcp.ClientSession` over `stdio`:

| Server File | MCP Server Name | Exposed Tools | Underlying Integration |
| :--- | :--- | :--- | :--- |
| [`mcp_servers/github_server.py`](mcp_servers/github_server.py) | `GitHub MCP Server` | `list_repositories`, `get_repository`, `list_branches`, `list_files`, `get_file` | `PyGithub` (`GITHUB_TOKEN`) |
| [`mcp_servers/git_server.py`](mcp_servers/git_server.py) | `Git MCP Server` | `clone_repository`, `repository_status`, `current_branch` | `git` CLI (`/root/ai-k8s-workspaces`) |
| [`mcp_servers/docker_server.py`](mcp_servers/docker_server.py) | `Docker MCP Server` | `docker_version`, `list_images`, `list_containers`, `build_image`, `push_image` | `docker` CLI |
| [`mcp_servers/kubernetes_server.py`](mcp_servers/kubernetes_server.py) | `kubernetes-mcp` | `list_namespaces`, `deploy_application`, `get_deployment_status`, `get_pods`, `create_loadbalancer`, `get_service`, `get_application_url` | `kubectl` CLI |
| [`mcp_servers/test_server.py`](mcp_servers/test_server.py) | `AI Kubernetes Deployment Assistant` | `hello`, `add_numbers` | FastMCP health/sanity check |

---

## 🐳 Dockerfile Generation Strategy

When a target repository does not contain a `Dockerfile`, [`services/dockerfile_generator.py`](services/dockerfile_generator.py) automatically generates one:

| Detected Stack | Detection Trigger | Base Image / Strategy | Default Exposed Port |
| :--- | :--- | :--- | :---: |
| **Static Web** | `index.html` or `*.html` | `nginx:alpine` serving `/usr/share/nginx/html` | `80` |
| **Node.js** | `package.json` | `node:20-alpine` (`npm install --production`, `npm start`) | `3000` |
| **Python** | `requirements.txt` / `pyproject.toml` | `python:3.12-slim` (`pip install -r requirements.txt`, `python app.py`) | `8000` |
| **Java (Maven)** | `pom.xml` | Multi-stage `maven:3.9-eclipse-temurin-17` → `eclipse-temurin:17-jre` | `8080` |
| **Other / Custom** | Fallback | Prompted via local **Ollama (`llama3.1:8b`)** to produce a valid `FROM ...` Dockerfile | AI-inferred |

---

## 📁 Project Structure

```text
AI-powered-kubernetes-deployment-assistant/
├── config/
│   ├── __init__.py
│   └── settings.py                      # Environment variable loading & defaults
├── frontend/
│   ├── __init__.py
│   └── app.py                           # Primary Streamlit GUI (4-step deployment workflow)
├── mcp_servers/
│   ├── __init__.py
│   ├── github_server.py                 # FastMCP server for GitHub API operations
│   ├── git_server.py                    # FastMCP server for Git clone & repo inspection
│   ├── docker_server.py                 # FastMCP server for Docker build, push & listing
│   ├── kubernetes_server.py             # FastMCP server for kubectl deployments & LoadBalancer
│   └── test_server.py                   # Minimal FastMCP verification server
├── services/
│   ├── __init__.py
│   ├── mcp_client.py                    # Async stdio MCP client for GitHub tools
│   ├── github_service.py                # Sync service wrappers for GitHub MCP tools
│   ├── repository_analyzer.py           # Deterministic tech-stack & manifest detector
│   ├── ollama_service.py                # Ollama REST API client (/api/generate)
│   ├── ai_analyzer.py                   # LLM prompt builder for structured DevOps JSON analysis
│   ├── repository_analysis_service.py   # Orchestrates GitHub listing + deterministic + AI analysis
│   ├── dockerfile_generator.py          # Template + Ollama fallback Dockerfile generator
│   ├── deployment_orchestrator.py       # Git clone → Dockerfile gen → Docker build & push
│   ├── kubernetes_service.py            # Sync MCP client wrapper for Kubernetes tools
│   └── deployment_service.py            # End-to-end Kubernetes rollout & URL retrieval
├── tests/
│   ├── test_environment.py              # CLI & SDK environment diagnostics
│   ├── test_github.py                   # GitHub token & repo listing check
│   ├── test_github_mcp.py               # GitHub MCP server integration test
│   ├── test_git_mcp.py                  # Git MCP server integration test
│   ├── test_docker_mcp.py               # Docker MCP server integration test
│   ├── test_mcp_client.py               # FastMCP stdio client test
│   ├── test_repository_analysis.py      # AI repository analysis pipeline test
│   ├── test_kubernetes_service.py       # Kubernetes namespace & pod query test
│   └── test_deployment_service.py       # Full Kubernetes deployment test
├── Screenshots/                         # UI, Docker Hub, FastMCP & live app screenshots
├── Architecture-new.png                 # System architecture diagram
├── requirements.txt                     # Python dependencies
└── README.md
```

---

## 🚀 Getting Started

### 1. Prerequisites

Ensure the host machine (recommended: Linux / AWS EC2 controller with `kubectl` configured for your Kops cluster) has the following installed and running:

- **Python** `3.10+`
- **Git** CLI
- **Docker Engine** (running & authenticated via `docker login` for pushing images)
- **Ollama** running locally with the Llama 3.1 model pulled:
  ```bash
  ollama pull llama3.1:8b
  ```
- **kubectl** configured (`~/.kube/config`) with access to your Kubernetes / AWS Kops cluster

### 2. Clone & Install Dependencies

```bash
git clone https://github.com/devkunaljadhav/AI-powered-kubernetes-deployment-assistant.git
cd AI-powered-kubernetes-deployment-assistant

python3 -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate

pip install -r requirements.txt
pip install fastmcp
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
# GitHub Authentication
GITHUB_TOKEN=ghp_your_github_personal_access_token
GITHUB_USERNAME=your_github_username

# Docker Registry (used by deployment_orchestrator.py)
DOCKER_USERNAME=your_dockerhub_username
DOCKER_REGISTRY=docker.io

# Optional aliases used by config/settings.py
DOCKERHUB_USERNAME=your_dockerhub_username
DOCKERHUB_TOKEN=your_dockerhub_token

# Ollama Configuration
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=llama3.1:8b

# Kubernetes Configuration
KUBECONFIG=~/.kube/config
K8S_NAMESPACE=ai-deployments
```

> [!NOTE]
> `mcp_servers/git_server.py` and `services/deployment_orchestrator.py` clone repositories into `/root/ai-k8s-workspaces` by default. Ensure the process has write permissions to that directory (or update the `WORKSPACE` constant for non-root/Windows environments).

### 4. Launch the Application

Run the primary Streamlit application from the project root:

```bash
streamlit run frontend/app.py
```

Access the UI in your browser at `http://localhost:8501` (or `http://<EC2-PUBLIC-IP>:8501`).

---

## 📸 Screenshots

### 1. Streamlit Dashboard & Repository Selection
<img src="Screenshots/application-ui.png" alt="Streamlit Dashboard UI" width="100%" />

### 2. AI Repository Analysis (Ollama Llama 3.1)
<img src="Screenshots/repository-analysis.png" alt="AI Repository Analysis Output" width="100%" />

### 3. Build, Push & Kubernetes Deployment Form
<img src="Screenshots/generate-dockerhub.png" alt="Docker Build and Kubernetes Deployment UI" width="100%" />

### 4. Docker Hub Image Verification & FastMCP Execution
<p align="center">
  <img src="Screenshots/dockerhub-image.png" alt="Docker Hub Repository" width="49%" />
  <img src="Screenshots/fastmcp-running.png" alt="FastMCP Server Running" width="49%" />
</p>

### 5. Live Deployed Application (AWS Kops LoadBalancer)
<img src="Screenshots/website.png" alt="Live Website on AWS ELB" width="100%" />

---

## 🧪 Verification & Testing

Run the diagnostic and integration scripts in [`tests/`](tests) to verify your environment and each MCP server independently:

```bash
# 1. Verify Python, Git, Docker, kubectl, K8s cluster, Ollama & MCP SDK
python tests/test_environment.py

# 2. Verify GitHub authentication & accessible repositories
python tests/test_github.py

# 3. Verify individual FastMCP servers
python tests/test_mcp_client.py
python tests/test_github_mcp.py
python tests/test_git_mcp.py
python tests/test_docker_mcp.py

# 4. Verify end-to-end services
python tests/test_repository_analysis.py
python tests/test_kubernetes_service.py
python tests/test_deployment_service.py
```

---

## ⚙ Default Kubernetes Deployment Spec

When deploying through [`mcp_servers/kubernetes_server.py`](mcp_servers/kubernetes_server.py), workloads are provisioned with:

- **Namespace**: Auto-created if absent (UI default: `ai-deployments`)
- **Replicas**: Configurable in UI (default: `2`)
- **Image Pull Policy**: `Always`
- **Container Resources**:
  - Requests: `100m` CPU / `128Mi` Memory
  - Limits: `500m` CPU / `256Mi` Memory
- **Service Exposure**: `type: LoadBalancer` mapping external port `80` → `targetPort: <container_port>`

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit a pull request.
