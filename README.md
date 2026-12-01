# Class to Career — AI Smart Placement & Skill-Gap Portal

<p align="center">
  <strong>From classroom learning to career-ready opportunities.</strong><br />
  A campus placement platform for students, recruiters, and placement officers.
</p>

<p align="center">
  <a href="https://github.com/RAMU098/Class2Career-AI-Placement-Portal"><strong>💻 GitHub Repository</strong></a>
  &nbsp;•&nbsp;
  <a href="https://class2career-ai-placement-portal-production.up.railway.app"><strong>🌐 Upstream Demo</strong></a>
</p>

<p align="center">
  <img alt="Java 17" src="https://img.shields.io/badge/Java-17-orange?logo=openjdk&logoColor=white" />
  <img alt="Spring Boot 3.4" src="https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F?logo=springboot&logoColor=white" />
  <img alt="React 18" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" />
  <img alt="MySQL 8" src="https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white" />
</p>

---

## 📌 Overview

**Class to Career** is a full-stack campus placement and career-readiness portal. Students can find internships and full-time openings, compare their verified skills with job requirements, improve their resumes, and track applications. Recruiters can manage openings and review candidates, while placement officers can coordinate drives and monitor placement activity.

The application uses **Java 17, Spring Boot, Spring Security, MySQL, React, and TypeScript**. With Google Gemini configured, students can generate preparation roadmaps based on missing skills and upcoming job deadlines.

---

## ✨ Features

### 🎓 1. Student Workspace

| Feature | What it does |
| --- | --- |
| **Skill-gap analysis** | Compares verified student skills with job requirements and identifies matched and missing skills. |
| **Academic eligibility** | Checks requirements such as CGPA, branch, and graduation year. |
| **ATS resume checker** | Analyses resumes and provides an ATS score, section-level feedback, and suggestions. |
| **Resume preview and application eligibility** | Lets students preview an uploaded resume. The ATS score must be above 80% to meet the resume requirement for applying. |
| **Skill verification tests** | Uses 20-question assessments with a passing score of 75%. |
| **Proctored assessment interface** | Provides a timed quiz with full-screen mode, webcam and microphone checks, and question navigation. |
| **Attempt history** | Shows previous assessment results and links to learning resources. |
| **AI preparation roadmap** | Generates a study plan based on missing skills and the application deadline when Gemini is configured. |
| **Application tracker** | Shows application milestones, recruiter feedback, and upcoming drives. |
| **Placement notifications and calendar** | Displays application updates and drive dates, with calendar export options. |

### 🧑‍💼 2. Recruiter Portal

- Create and manage internship and full-time job postings.
- Review candidate profiles, resumes, skill matches, and academic eligibility.
- Filter applicants by application status.
- Shortlist, select, or reject candidates and add feedback.
- Export applicant data to CSV.
- Schedule technical assessments and interview drives.

### 🏫 3. Placement Officer Portal

- Coordinate and schedule campus placement drives.
- Monitor placement activity and application outcomes.
- Review commonly missing student skills.
- Access the verified company directory.

### 🔐 4. Security, Performance & Accessibility

- Email and password authentication, with optional Google Sign-In.
- Spring Security, HttpOnly JWT cookies, and CSRF protection.
- Route-based frontend code splitting and compressed assets.
- Keyboard navigation, accessible form labels, and reduced-motion support.

---

## 🧰 Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, TypeScript, Vite |
| **Styling and UI** | Tailwind CSS, Motion, Lucide |
| **Charts** | Recharts |
| **Backend** | Java 17, Spring Boot 3.4, Maven |
| **Security** | Spring Security, JWT, CSRF |
| **Persistence** | Spring Data JPA, Hibernate |
| **Database** | MySQL 8.0 |
| **Database migrations** | Flyway |
| **Resume processing** | Apache PDFBox |
| **AI integration** | Google Gemini |
| **Packaging and deployment** | Docker, Docker Compose, Railway configuration |

---

## 🏗️ Application Architecture

```mermaid
flowchart LR
    UI["React frontend"] -->|REST API| API["Spring Boot backend"]
    API -->|JPA and Hibernate| DB["MySQL database"]
    API -->|Preparation roadmaps| AI["Google Gemini"]
```

The React frontend provides separate workspaces for students, recruiters, and placement officers. Spring Boot applies the placement rules and handles authentication, resume analysis, skills, applications, and database access. Flyway manages MySQL schema changes.

---

## 📂 Project Structure

```text
Class2Career-AI-Placement-Portal/
└── Class2Career-AI-Placement-Portal-main/
    ├── backend/
    │   ├── pom.xml
    │   ├── mvnw
    │   ├── mvnw.cmd
    │   └── src/
    │       ├── main/
    │       │   ├── java/
    │       │   └── resources/
    │       └── test/
    ├── frontend/
    │   ├── src/
    │   ├── public/
    │   └── package.json
    ├── scripts/
    ├── .env.example
    ├── Dockerfile
    ├── docker-compose.yml
    ├── railway.toml
    └── README.md
```

Run the application commands from `Class2Career-AI-Placement-Portal-main/`, the folder that contains `docker-compose.yml`.

---

## 🚀 Getting Started

### Prerequisites

| Tool | When you need it |
| --- | --- |
| **Git** | To clone the repository |
| **Docker Desktop** | To run the application and MySQL together |
| **JDK 17** | To run the backend locally |
| **Node.js 20** | To run the frontend locally |
| **MySQL 8.0** | To run the backend with a local database |
| **IntelliJ IDEA** | Optional IDE for running the Java backend |

### Clone the repository

```powershell
git clone https://github.com/RAMU098/Class2Career-AI-Placement-Portal.git
Set-Location .\Class2Career-AI-Placement-Portal\Class2Career-AI-Placement-Portal-main
```

If you downloaded a ZIP, extract it and open PowerShell in the folder containing `docker-compose.yml`.

### Option 1 — Run with Docker

**1. Create the local environment file.** If `.env` already exists, open it and keep your existing settings.

```powershell
Copy-Item .env.example .env
notepad .env
```

Set `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD`, and `JWT_SECRET`. If local MySQL already uses port `3306`, add `MYSQL_PORT=3307` to `.env`.

**2. Start Docker Desktop, then build and start the containers.**

```powershell
docker compose up --build -d
docker compose ps
```

**3. Open the application.** Visit the [local site](http://localhost:8080) and use the [health endpoint](http://localhost:8080/api/health) to check the backend.

To follow logs or stop the containers, run the commands separately.

```powershell
docker compose logs -f app
```

```powershell
docker compose down
```

### Option 2 — Run the Backend and Frontend Separately

**1. Configure MySQL.** In MySQL Workbench, create the `placement_path` schema and give your database user access to it. Set `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` in the application folder’s `.env` file. Flyway manages table creation.

**2. Start the Spring Boot backend.** In IntelliJ, open `backend/pom.xml`, select **JDK 17**, and run `com.placementportal.PlacementPortalApplication`. Use `backend` as the run configuration’s working directory. To start from PowerShell, run these commands from the application folder.

```powershell
Set-Location backend
.\mvnw.cmd spring-boot:run
```

**3. Start the React frontend.** Open a second PowerShell terminal in the application folder.

```powershell
Set-Location frontend
npm ci
npm run dev
```

**4. Open the frontend.** Visit [http://localhost:5173](http://localhost:5173). Vite forwards `/api` requests to the backend on port `8080`.

---

## ⚙️ Configuration & Security Notes

| Setting | Purpose |
| --- | --- |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Connect Spring Boot to MySQL. Docker Compose supplies its own database URL. |
| `JWT_SECRET` | Signs session tokens. Set a long random value. |
| `SPRING_PROFILES_ACTIVE` | Use `demo` to seed sample accounts for local testing. |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Enable and configure Gemini preparation roadmaps. |
| `GOOGLE_CLIENT_ID` | Enables Google Sign-In with a Google OAuth web client ID. |

Keep real passwords, API keys, and signing secrets in your local `.env` file.

---

## 🧪 Main User Workflows

**For students**

1. Sign in and complete your profile and academic details.
2. Browse published opportunities and review your eligibility and skill gaps.
3. Upload a resume, review the ATS feedback, and take skill assessments.
4. Apply for suitable roles and track application updates and placement drives.

**For recruiters**

1. Publish an internship or full-time opening.
2. Review applicants, resumes, skill matches, and eligibility.
3. Update application statuses, share feedback, and schedule interviews.

**For placement officers**

1. Coordinate and publish campus placement drives.
2. Monitor the placement funnel and review skill-gap trends.

---

## 🌱 Future Scope

- Expand the skill assessment question bank.
- Add more learning resources for missing skills.
- Provide department-level placement reports and semester comparisons.

---

## 👨‍💻 Project Repository

- [RAMU098/Class2Career-AI-Placement-Portal](https://github.com/RAMU098/Class2Career-AI-Placement-Portal)
- [Upstream project by tharungutta](https://github.com/tharungutta/Class2Career-AI-Placement-Portal)
