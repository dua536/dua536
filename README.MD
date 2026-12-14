<h1 align="center">Dua Izhar Memon</h1>
<h3 align="center">Software Engineering Student · NED University · Karachi, Pakistan 🇵🇰</h3>

<p align="center">
  Building secure, well-structured full-stack software, from ML-powered threat detection to e-commerce and exam platforms.
</p>

<p align="center">
  <a href="https://dua536.github.io/MY-Website-Protoflio/">
    <img src="https://img.shields.io/badge/Portfolio-View%20My%20Website-8A2BE2?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <img src="https://img.shields.io/badge/Focus-Full--Stack%20Development-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Interest-AI%20%26%20Cybersecurity-critical?style=for-the-badge" />
  <img src="https://komarev.com/ghpvc/?username=dua536&label=Profile%20Views&color=0e75b6&style=for-the-badge" />
</p>

---

## 👩‍💻 About Me

I am a Software Engineering student at **NED University** focused on **full-stack development, machine learning, and cybersecurity**. I build projects where security is part of the design from the start: input validation, rate limiting, authentication, and abuse resistance.

- 🎓 Studying **Software Engineering** at NED University
- 🔐 Building **AI-based threat detection** with machine learning
- 🛒 Developing **full-stack web platforms** with REST APIs and databases
- 🧪 Writing **unit tests and attack simulations** to verify defenses
- 🏅 **Google AI Essentials** certified
- 🤝 Open to collaboration and open-source contributions

---

## 🚀 Featured Projects

### ⚙️ NEXORA: Intelligent Automation Suite
A Windows desktop automation and file-management platform that organizes files, renames them in bulk, runs rules on new files, schedules tasks and creates verified backups, all offline and with one-click undo.

<p align="center">
  <img src="https://raw.githubusercontent.com/dua536/Nexora/main/docs/screenshots/nexora-dashboard.png" alt="NEXORA dashboard" width="90%" />
</p>

- 🗂️ **File Organizer and Bulk Renamer** with a preview before anything changes
- 👁️ **Folder Monitor and Rule Builder** that apply rules the moment new files arrive
- ⏰ **Scheduler** for daily, weekly or custom tasks
- 💾 **Backup Manager** with verified backups
- ↩️ **Operation journal** with one-click undo for moves and renames
- 🛡️ **Safe by design:** no overwriting, no deleting, protected system folders, path-traversal blocking
- 🤖 **Optional AI assistant** (Groq LLM) that turns plain language into rules you review before saving, with keys kept in the Windows Credential Manager
- 🧪 **150+ automated tests** covering backend and headless GUI

**Stack:** Python 3.12 · PySide6 · SQLAlchemy · SQLite · watchdog · APScheduler · pytest

🔗 [View Repository](https://github.com/dua536/Nexora)

### 🛡️ CyberSentrix: AI-Based Intrusion & Threat Detection System
A full-stack security platform that detects malicious network traffic and dangerous files using machine learning, explains each verdict in plain language, and gives admins a live console to spot compromised accounts.

- 🤖 **RandomForest classifier** trained on the **NSL-KDD** dataset to label connections as clean, suspicious, or malicious
- 📁 **Static file analyzer** that catches fake or double extensions, Office macros, reverse shells, obfuscated JavaScript, zip-slip, and more
- 🧠 **AI-written threat briefs** per file (optional Groq LLM) and quarantine of malicious uploads
- 👤 **Account behavior analysis** from failed logins, distinct IPs, off-hours activity, and upload bursts
- 🔒 **Hardened API:** bcrypt, JWT with server-side role checks, brute-force lockout, rate limiting, strict CORS
- 🧪 **114-request Postman attack kit** to test the defenses

**Stack:** React 19 · Vite · FastAPI · PostgreSQL · Prisma · scikit-learn · Docker

🔗 [View Repository](https://github.com/dua536/AI-BASED-INTRUSION-SYSTEM)

### 🛒 CARTZEN: Full-Stack E-Commerce Platform
An e-commerce platform with a customer storefront and a powerful admin dashboard.

- 🛍️ **Storefront:** product browsing by category and brand, wishlist, cart, checkout, and reviews
- 💳 **Payments:** multiple payment methods with an in-app wallet and coupon support
- 🚚 **Order tracking** through delivery stages, with delivery partner management
- 🛠️ **Admin dashboard:** manage products, brands, images, coupons, payments, wallets, and orders
- 🔐 **JWT authentication** with role-based access (admin-only routes protected by middleware)
- 🏗️ **Clean MVC-style backend** (routes → controllers → models) with Redux state management

**Stack:** React · Redux Toolkit · Node.js · Express · PostgreSQL · JWT

🔗 [View Repository](https://github.com/dua536/CARTZEN)

### 🎓 CampusCert: Secure Online Examination Platform *(Team Project)*
A SaaS examination platform for universities, covering exam creation, question banks, live exam attempts, automatic grading, and integrity monitoring.

- 🏢 **Multi-organization** support with JWT authentication and role-based access
- 📝 **Exam management:** creation, configuration, and scheduling
- 🗂️ **Question bank** with bulk CSV/Excel import and random selection
- 🤖 **AI-assisted question generation** (Groq LLM) with an examiner approval workflow
- ✍️ **Student portal:** timed exams with autosave and a results view
- ✅ **Automatic grading** and result computation, with CSV export for admins
- 🛡️ **Integrity monitoring:** security event detection, with freeze, resume, and terminate controls
- 📊 **Examiner control room** with analytics and audit trail

**Stack:** React 18 · Vite · FastAPI · SQLAlchemy · PostgreSQL · Alembic · JWT · Docker

🔗 [View Repository](https://github.com/dua536/CAMPUS-CERT)

### 🧩 Widget Platform
Define a widget, get a one-line `<script>` snippet, embed it on any external site, and have submissions flow back captured, enriched, spam-filtered, and shown on a dashboard.

- 🌍 **CORS origin allowlists** for requests from sites I don't control
- ✅ **Boundary validation** with zod and honest HTTP status codes
- 🚦 **Sliding-window rate limiting** per IP and per widget
- 🕵️ **Spam defense** with a honeypot and heuristic scoring
- 📍 **Geo-enrichment** with a provider fallback chain that degrades gracefully
- 🏢 **Tenant-isolated** admin CRUD enforced at the SQL layer
- 🧪 **32 unit tests** covering the hardening logic

**Stack:** Next.js 14 · TypeScript · PostgreSQL · JWT · esbuild · Jest

🔗 [View Repository](https://github.com/dua536/WIDGET-PLATFORM)

### 🌐 Personal Portfolio
A hand-coded developer portfolio with a 3D avatar (Three.js), animated particle canvas, and a glassmorphism UI, built with no frameworks.

**Stack:** HTML · CSS · Vanilla JavaScript · Three.js

🔗 [Live Site](https://dua536.github.io/MY-Website-Protoflio/) · [Repository](https://github.com/dua536/MY-Website-Protoflio)

---

## 🛠️ Technical Skills

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Backend & Databases**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

**AI, Automation & Data**

![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![UiPath](https://img.shields.io/badge/UiPath-FA4616?style=flat-square&logo=uipath&logoColor=white)

**Testing & Tools**

![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

**Core Concepts**

`Machine Learning` · `REST APIs` · `API Security` · `JWT Authentication` · `Rate Limiting` · `Input Validation` · `Data Structures` · `Algorithms` · `RPA` · `Version Control`

---

---

## 📈 Learning Roadmap

- [x] Programming fundamentals
- [x] Git & GitHub
- [x] Full-stack projects with databases
- [x] Machine learning for security (RandomForest, NSL-KDD)
- [x] API hardening and security testing
- [x] Team project with CI and Docker (CampusCert)
- [x] Personal portfolio website
- [ ] Deep learning for intrusion detection
- [ ] Cloud deployment & CI/CD
- [ ] Open-source contributions

---

## 📊 GitHub Statistics

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=dua536&show_icons=true&hide_border=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dua536&layout=compact&hide_border=true" />
</p>

---

## 📫 Let's Connect

I'm happy to connect with developers, learn from others, and collaborate on projects.

<p align="left">
  <a href="https://dua536.github.io/MY-Website-Protoflio/">
    <img src="https://img.shields.io/badge/Portfolio-8A2BE2?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/dua-memon-706106219/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:hafsamemon920@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

---

<p align="center">
  <i>Secure code. Smart systems. Continuous learning.</i> ⭐
</p>
