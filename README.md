# UniCore — The Unified Campus Infrastructure

[![Live App](https://img.shields.io/badge/Live%20Demo-unicore.abhinavkumarsingh.tech-10b981?style=flat-square)](https://unicore.abhinavkumarsingh.tech/)
[![Java 17](https://img.shields.io/badge/Backend-Java%2017%20%7C%20Spring%20Boot-b91c1c?style=flat-square)](backend)
[![React 19](https://img.shields.io/badge/Frontend-React%20%7C%20Vite%20%7C%20Tailwind-2563eb?style=flat-square)](frontend)

**Enterprise Web Application** · Department of Computer Science & Engineering  
**Thapar Institute of Engineering & Technology, Patiala**

UniCore is a centralized campus operating platform built on a **Java 17 + Spring Boot** REST backend (538 endpoints across `GET`, `POST`, `PUT`, `PATCH`, `DELETE`), **Spring Security** RBAC/CSRF protection, **BCNF-normalized** relational persistence, and a **Neo-Brutalist React + Vite + Tailwind CSS** SPA frontend supporting **Student**, **Faculty**, **Staff**, and **Admin** roles.

---

## Team Members

| Name | Roll Number |
| :--- | :--- |
| **Ankit Rath** | `1024030458` |
| **Manan Kapoor** | `1024030467` |
| **Abhinav Kumar Singh** | `1024030440` |

---

## Repository Structure

```text
ubiquitous-octo-barnacle/
├── frontend/                  # React + Vite + Tailwind CSS Neo-Brutalist SPA
├── backend/                   # Java 17 + Spring Boot REST API, JPA entities & Spring Security
├── database/                  # BCNF PostgreSQL DDL, migrations & seed scripts
├── docs/
│   ├── UniCore_Final_Project_Report.pdf
│   └── UniCore_Enterprise_Presentation.pptx
├── docker-compose.yml         # Local PostgreSQL & backend container orchestration
└── README.md
```

---

## Live Links & Documentation

- **Live Deployed App:** https://unicore.abhinavkumarsingh.tech/
- **Final Project Report (PDF):** [`docs/UniCore_Final_Project_Report.pdf`](docs/UniCore_Final_Project_Report.pdf)
- **Presentation Deck (PPTX):** [`docs/UniCore_Enterprise_Presentation.pptx`](docs/UniCore_Enterprise_Presentation.pptx)

---

## Running Locally

### 1. Backend (`backend/`)
```bash
cd backend
./mvnw test
./mvnw spring-boot:run -Dspring-boot.run.profiles=h2
```

### 2. Frontend (`frontend/`)
```bash
cd frontend
npm install
npm run dev
```
