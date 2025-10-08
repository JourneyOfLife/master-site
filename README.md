
# Journey of Life – Master Site

Welcome to the **master-site** repository. This is the central hub codebase for the Journey Of Life master website, powering global layouts, shared components, and the tenant-onboarding dashboard for our multi-tenant civic and religious platform.

---

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Features](#features)  
3. [Architecture & Tech Stack](#architecture--tech-stack)  
4. [Getting Started](#getting-started)  
   - [Prerequisites](#prerequisites)  
   - [Installation](#installation)  
   - [Configuration](#configuration)  
   - [Running Locally](#running-locally)  
5. [Deployment](#deployment)  
   - [Linux Home Server](#linux-home-server)  
   - [Google Cloud](#google-cloud)  
6. [Directory Structure](#directory-structure)  
7. [Contributing](#contributing)  
8. [Security & Compliance](#security--compliance)  
9. [License](#license)  
10. [Contact & Support](#contact--support)  

---

## Project Overview

The **Master Site** is the primary entry point for Journey Of Life’s digital ecosystem. It provides:

- A polished homepage with hero value propositions and CTAs  
- Centralized tenant-onboarding dashboard  
- Shared UI components, styles, and utilities  
- Global navigation, multilingual switcher, and compliance pages  

This repository underpins all subdomain templates (parishes, basilicas, cathedrals, funeral services, cemetery cleaning) via uniform layouts and shared modules.

---

## Features

- Multi-tenant readiness via 1C-Bitrix multi-site configuration  
- Tenant onboarding workflow integrated with Bitrix24 CRM  
- Language switcher (LT / EN / RU) and localized routing  
- GDPR-compliant pages (Privacy Policy, Cookie Consent)  
- Centralized analytics dashboard  
- Shared UI library (buttons, forms, grids, modals)  
- Automated CI/CD pipelines for Linux home servers and Google Cloud  

---

## Architecture & Tech Stack

| Layer                | Technology                                          |
|----------------------|-----------------------------------------------------|
| Frontend             | Bitrix24 Site Builder, Semantic HTML5, CSS Grid     |
| Shared Components    | SASS, SVG icon library, Montserrat & Roboto fonts   |
| Backend Middleware   | Django REST Framework, API Gateway                  |
| CMS                  | 1C-Bitrix Multi-Site                                |
| CRM                  | Bitrix24 Cloud & On-Premise                         |
| Database             | PostgreSQL (structured); MongoDB (unstructured)     |
| Infrastructure       | Linux Home Server (80%); Google Cloud (20%)         |
| Containerization     | Kubernetes (optional for scaling microservices)     |
| Integrations         | Bitrix24 API, Blockchain Donation Ledger            |
| CI/CD                | GitHub Actions, Docker                               |

---

## Getting Started

### Prerequisites

- Git 2.28+  
- Python 3.9+ & `venv`  
- Node.js 14+ & npm/Yarn  
- Access to Bitrix24 Sites & CRM workspace  
- Docker (for local containers)  

### Installation

1. Clone the repository  
   ```bash
   git clone https://github.com/gyvenimo-kelias/gyvenimo-kelias-master-site.git
   cd gyvenimo-kelias-master-site
   ```

2. Create and activate a Python virtual environment  
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install Python dependencies  
   ```bash
   pip install -r requirements.txt
   ```

4. Install frontend dependencies  
   ```bash
   npm install
   # or
   yarn install
   ```

### Configuration

1. Copy `.env.example` to `.env` and populate credentials  
   ```bash
   cp .env.example .env
   ```

2. Configure Bitrix24 API credentials:  
   ```
   BITRIX24_CLIENT_ID=
   BITRIX24_CLIENT_SECRET=
   BITRIX24_WEBHOOK_URL=
   ```

3. Set database URLs and secret keys:  
   ```
   DATABASE_URL=postgres://user:pass@host:5432/dbname
   MONGO_URL=mongodb://user:pass@host:27017/dbname
   SECRET_KEY=your_django_secret
   ```

### Running Locally

```bash
# Start backend
python manage.py migrate
python manage.py runserver

# Start frontend dev server (if applicable)
npm run dev
```

Access the site at `http://localhost:8000`.

---

## Deployment

### Linux Home Server

1. Build Docker images via GitHub Actions  
2. SSH deploy to home server  
3. Use `docker-compose` to bring up services  
4. Configure Nginx as reverse proxy with TLS  

### Google Cloud

1. Push Docker images to Container Registry  
2. Deploy to GKE cluster (optionally via Helm)  
3. Use Cloud SQL & Memorystore for databases  
4. Configure Load Balancer with HTTPS  

---

## Directory Structure

```
/
├─ .github/             # CI/CD workflows
├─ backend/             # Django REST API
│  ├─ apps/
│  ├─ settings/
│  └─ requirements.txt
├─ frontend/            # Shared SASS, SVGs, components
│  ├─ src/
│  └─ package.json
├─ templates/           # Bitrix24 layout templates
├─ .env.example
├─ docker-compose.yml
└─ README.md
```

---

## Contributing

1. Fork the repo  
2. Create a feature branch: `git checkout -b feature/XYZ`  
3. Commit changes with clear messages  
4. Push branch and open a Pull Request  
5. Ensure all tests pass and CI checks are green  

Please follow our [Code of Conduct](CODE_OF_CONDUCT.md) and review [CONTRIBUTING.md](/CONTRIBUTING.md) for detailed guidelines.

---

## Security & Compliance

- All data collection follows GDPR and Lithuanian data-protection standards.  
- Cookie banners and Privacy Policy are auto-generated via Bitrix modules.  
- Role-based access control (RBAC) is enforced in both frontend and backend.  
- Third-party dependencies are scanned regularly for vulnerabilities.

---

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

## Contact & Support

For questions, issues, or support, reach out to:

- **Project Owner:** Gintaras Kazlauskas  
- **Email:** gintaras.kazlauskas@gyvenimo-kelias.lt  
- **Bitrix24 Support Chat:** [Internal Workspace]  
- **GitHub Issues:** https://github.com/JourneyOfLife/master-site/edit/main/README.md
```
