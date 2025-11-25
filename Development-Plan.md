## Process
The application will be implemented in multiple iterations.  
Each iteration has a duration of one week (or as agreed upon).  

At the start of each iteration:  
- Project plans and requirements are reviewed and updated.  
- An iteration plan is created.  
- A task board and GitHub Issues are used to record and track work, defects, and progress.  

---

## Timeline

| Iteration | Focus | Features / Deliverables |
|-----------|-------|--------------------------|
| **1** | Project Proposal & Research | - Prepare and submit project proposal.<br>- Draft the initial **SRS**.<br>- Create **UI mockups** for key pages (job listing, job details, login/register, dashboard).<br>- Document high-level system goals in Wiki. |
| **2** | System Analysis & Design | - Define **use cases** for target users (student, alumni, recruiter, admin).<br>- Create **domain model diagram** and refine system architecture.<br>- Discuss and finalize **tech stack** (Next.js, TypeScript, PostgreSQL, Prisma, Tailwind, ShadCN, Mantine).<br>- Update Wiki with architecture and design details. |
| **3** | Complete SRS & Initialization | - Finalize the **full SRS** document.<br>- Initialize the **web application repository** with base setup (Next.js + Tailwind + Prisma + PostgreSQL).<br>- Create **README.md** with project overview and tech stack badges.<br>- Populate **Wiki** with requirements, vision, and development plan pages. |
| **4** | Start of Development | - Begin actual development of core features (to be decided and planned in detail).<br>- Define tasks for frontend, backend, and database layers.<br>- Establish CI/CD basics (linting, formatting, unit test setup).<br>- First demo checkpoint: initial working page(s). |
| **5** | Job Posting Core + Early Backend | - Implement **Job Posting Form (#87)**.<br>- Start backend logic for job creation (#78 core prep).<br>- Connect frontend form to backend routes (basic validation).<br>- Prepare data models for job posts. |
| **6** | Job Posting System Completion | - Complete **backend job posting API (#78)**.<br>- Implement **Manage Job Posts (edit/delete) (#79)**.<br>- Implement **AllJobPost, ApplicationList, StudentInfoModal components (#166, #168, #169)**.<br>- Integrate frontend + backend for recruiter job management workflows. |
| **7** | Job Application System | - Build **Create Job Application Page (#165)** structure.<br>- Integrate AllJobPost → Application → StudentInfo modal flow.<br>- Connect to Supabase/PostgreSQL for applicant data storage.<br>- Begin applicant filtering/search features. |
| **8** | Database Utilities & Backend Foundation | - Implement **Supabase DB Integration (#77)**.<br>- Configure **Prisma models** to match finalized schema.<br>- Run **Database Setup (#36)** + migrations.<br>- Begin **Prisma Seed (Users) (#93)** (in progress). |
| **9** | Documentation Expansion | - Finalize **SRS v2.0 (#92)**.<br>- Update diagrams: **Domain Model (#30)**, **Use Case (#25)**.<br>- Add/Update **Wiki Page (#28)** and **Tech Stack Discussion (#29)**.<br>- Ensure all architecture decisions recorded. |
| **10** | Project Setup Completion | - Complete **Backend Setup (#33)**.<br>- Finalize **Frontend Setup (#35)**.<br>- Build and refine **Boilerplate (#34)** (auth, routing, UI baseline).<br>- Stabilize environment: lint, TS config, folder structures. |
| **11** | Pre-Integration Stabilization | - Prepare routes for company applicant management (#104 groundwork).<br>- Validate data flow across job posting → application → review.<br>- Internal testing for all implemented components.<br>- Demo-ready version across main flows. |

---

## Milestones

| Iteration | Milestone |
|-----------|-----------|
| **1** | Project proposal submitted and initial SRS drafted. UI mockups created. |
| **2** | Use case diagrams, domain model, and finalized tech stack documented. |
| **3** | Full SRS completed. Repo initialized with README + Wiki setup. |
| **4** | Development phase officially begins with initial implemented features. |
| **5** | Job Posting Form completed; backend creation logic initiated; data models prepared. |
| **6** | Full Job Posting System completed: posting, editing, deleting, and recruiter UI components integrated. |
| **7** | Job Application System implemented with application flow, student modal, and applicant data pipeline. |
| **8** | Database layer stabilized: Supabase integration, schema finalized, migrations executed, seeding started. |
| **9** | Documentation expanded: SRS v2.0, diagrams updated, Wiki updated with architecture and tech details. |
| **10** | Project setup finalized: backend, frontend, and boilerplate stabilized with proper tooling and structure. |
| **11** | System stabilized across all flows; applicant management prepared; internal testing ready for demo. |

Future milestones will be defined once development features are prioritized.  

---

## Technology and Tools
### 🛠️ Tech Stack

- **Frontend**: ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white), ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB), ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white), ![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss&logoColor=white), ![ShadCN](https://img.shields.io/badge/ShadCN_UI-000000?logo=radixui&logoColor=white) <!-- Radix as ShadCN depends on it -->, ![Mantine](https://img.shields.io/badge/Mantine-15c39a?logo=mantine&logoColor=white)

- **Backend**: ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white), ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white), ![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)  

- **Version Control & Project Management**: ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white), ![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white) (Repository, Issues, Wiki, Projects)

- **Documentation**: ![GitHub Wiki](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white), README.md, Diagrams

- **Development Environment**: ![VS Code](https://img.shields.io/badge/IDE-VS%20Code-0078D4?logo=visualstudiocode&logoColor=white)

- **Testing (planned)**: ![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white), ![React Testing Library](https://img.shields.io/badge/RTL-E33332?logo=testinglibrary&logoColor=white)

- **Deployment (future)**: ![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white), ![Railway](https://img.shields.io/badge/Railway-0B0D0E?logo=railway&logoColor=white)  

- **Optional: Validation**: ![Zod](https://img.shields.io/badge/Zod-000000?logo=typescript&logoColor=white)

---
