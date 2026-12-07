
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E3A8A,100:2563EB&height=220&section=header&text=CampusVote&fontSize=65&fontColor=ffffff&fontAlignY=38&desc=Campus%20Presidential%20Election%20Platform&descAlignY=58&animation=fadeIn" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3000&pause=1000&color=60A5FA&center=true&vCenter=true&width=650&lines=Making+Campus+Elections+Digital;Transparent.+Accessible.+Efficient.;A+Smarter+Way+to+Vote+on+Campus." alt="Typing SVG" />

<br/>

[![Project](https://img.shields.io/badge/Project-CampusVote-2563EB?style=for-the-badge&logo=github&logoColor=white)](https://github.com/)
![Status](https://img.shields.io/badge/Status-Developed-success?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)

<br/>

**A modern, full-stack digital voting platform designed to transform campus presidential elections.**

[Features](#-key-features) • [Technology](#-technology-stack) • [Architecture](#-system-architecture) • [Installation](#-getting-started) • [Future Plans](#-future-improvements)

</div>

---

## 🚀 About CampusVote

**CampusVote** is a digital campus presidential election platform built to modernize the traditional university election process.

The platform provides students with a convenient way to participate in campus elections while giving administrators the tools to organize and manage the entire election process.

Rather than building just another voting interface, CampusVote focuses on connecting frontend interactions, authentication, database architecture, and backend voting logic into one integrated system.

The goal is simple:

> **Make campus elections more accessible, organized, and digitally managed.**

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🗳️ Digital Voting
- Interactive voting interface.
- Candidate selection.
- Voting confirmation workflow.
- One-vote-per-student enforcement.

</td>
<td width="50%">

### 🔐 Authentication
- Student registration.
- Secure login.
- Session management.
- Supabase authentication integration.

</td>
</tr>
<tr>
<td width="50%">

### 👤 Candidate Profiles
- Candidate profile cards.
- Candidate information.
- Organized candidate presentation.
- Easy candidate selection.

</td>
<td width="50%">

### ⚙️ Admin Dashboard
- Create and manage elections.
- Add and manage candidates.
- Open and close elections.
- Manage election activities.

</td>
</tr>
<tr>
<td width="50%">

### 🗄️ Database Management
- PostgreSQL database.
- Structured election records.
- Student profile management.
- Database-side voting functions.

</td>
<td width="50%">

### 🎨 Modern User Interface
- Responsive design.
- Glassmorphism UI.
- Animated backgrounds.
- Interactive visual elements.
- Smooth hover transitions.

</td>
</tr>
</table>

---

## 🛠️ Technology Stack

The project combines modern frontend development with a PostgreSQL-powered backend.

<div align="center">

| Technology | Purpose |
|:---:|:---|
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) | Frontend logic and interactivity |
| ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white) | Application structure |
| ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white) | Styling, animations and responsive UI |
| ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white) | Backend services and authentication |
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) | Relational database |
| ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white) | Database queries and functions |

</div>

---

## 🏗️ System Architecture

CampusVote connects the frontend application with Supabase services to manage authentication, election data, and voting operations.

```mermaid
flowchart TD
    A["👨‍🎓 Students / Administrators"] --> B["Frontend Application"]
    
    B --> C["Supabase Authentication"]
    B --> D["Supabase Client"]
    
    D --> E["PostgreSQL Database"]
    D --> F["Database Functions"]
    
    E --> G["Student Profiles"]
    E --> H["Elections"]
    E --> I["Candidates"]
    E --> J["Voting Records"]
    
    F --> K["Vote Validation"]
    K --> L["One-Vote Enforcement"]
    
    L --> J
    
    style A fill:#1e3a8a,color:#fff
    style B fill:#2563eb,color:#fff
    style E fill:#0f766e,color:#fff
    style F fill:#7c3aed,color:#fff
```

### 🔄 How Voting Works

1. A student registers or logs into the platform.
2. The system authenticates the student through Supabase.
3. The student accesses the available election.
4. Candidate profiles are displayed.
5. The student selects a preferred candidate.
6. The voting request is processed through database-side logic.
7. The database enforces the one-vote-per-student rule.
8. The voting record is stored in PostgreSQL.

---

## 🗄️ Database Architecture

CampusVote uses **Supabase PostgreSQL** to organize and manage its election-related information.

The database is responsible for maintaining structured records and supporting the application's backend operations.

Core data includes:

| Data | Description |
|---|---|
| Students / Profiles | Student information and account records |
| Elections | Election details and status |
| Candidates | Candidate information and profiles |
| Votes | Submitted voting records |

### Database Responsibilities

- Managing relational data.
- Processing SQL queries.
- Handling database-side voting functions.
- Enforcing voting restrictions.
- Maintaining relationships between students, elections, and candidates.

---

## 🔐 Authentication & Data Integrity

Authentication and data integrity are essential parts of any voting platform.

CampusVote integrates Supabase Authentication to manage student accounts and application sessions.

The database-side voting logic helps enforce important restrictions, including:

- Only authenticated users can participate in protected voting operations.
- A student cannot submit multiple votes in the same election.
- Voting operations are handled through database-side functions.
- Election management is available through administrative functionality.

**Note:** Production deployment should additionally verify Row Level Security (RLS) policies, administrator authorization, and database constraints before handling real elections.

---

## 🎨 User Interface & Experience

CampusVote features a modern visual experience designed to make the election process intuitive and engaging.

Some of its UI elements include:

- Dark navy and gold visual styling.
- Glassmorphism-inspired interface.
- Animated gradient backgrounds.
- Floating visual elements.
- Frosted-glass cards.
- Interactive navigation.
- Candidate profile cards.
- Responsive layouts.

The design aims to combine functionality with a clean, modern user experience.

---

## 📸 Application Preview

Add your actual project screenshots here.

<div align="center">

<!-- Replace these placeholders with screenshots from your project -->

| Student Interface | Candidate Profiles |
|:---:|:---:|
| Add student dashboard screenshot | Add candidate screenshot |

| Voting Interface | Admin Dashboard |
|:---:|:---:|
| Add voting screenshot | Add admin dashboard screenshot |

</div>

---

## ⚙️ Getting Started

Want to explore the project locally?

Follow these steps.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### 2. Navigate to the Project

```bash
cd YOUR_REPOSITORY
```

### 3. Configure Supabase

Create a project on [Supabase](https://supabase.com/).

Obtain your project URL and public anon/publishable key from your Supabase project settings.

Configure the credentials in your application:

```javascript
const SUPABASE_URL = "YOUR_SUPABASE_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_PUBLIC_KEY";
```

### 4. Configure the Database

Set up the required PostgreSQL tables, relationships, authentication integration, database functions, and security policies.

### 5. Run the Application

Open the frontend using your preferred local development environment or local server.

---

## 📁 Project Structure

The project is organized around its frontend application and Supabase backend.

```text
CampusVote/
│
├── index.html
├── style.css
├── script.js
│
├── assets/
│   ├── images/
│   └── icons/
│
├── database/
│   └── schema.sql
│
└── README.md
```

*Note: Adjust this example to match the actual structure of your repository.*

---

## 🔮 Future Improvements

CampusVote provides a foundation for further development.

Potential improvements include:

- 📊 Advanced election analytics and visual reports.
- 📱 Improved mobile experience.
- 📢 Election announcements and notifications.
- 📈 More comprehensive election result visualization.
- 🔍 Enhanced auditability and election monitoring.
- 🛡️ Additional security testing and access controls.

---

## 💡 What I Learned

Building CampusVote gave me practical experience with several important software engineering concepts.

Through this project, I worked on:

- Integrating frontend applications with backend services.
- Designing and managing relational databases.
- Writing SQL queries and database functions.
- Implementing authentication and session management.
- Understanding how data flows between different application layers.
- Handling application workflows through database-side logic.
- Building responsive and interactive user interfaces.

One important lesson stood out:

**Building software is not just about writing code or creating beautiful interfaces. It's about understanding how different components communicate and designing systems that work together reliably.**

---

## 👨‍💻 Developer

<div align="center">

### Dagmawi Zelelew

**Software Engineering Student | Frontend Developer | Aspiring Software Engineer**

Building, learning, and exploring technologies that solve real-world problems.

[![GitHub](https://img.shields.io/badge/GitHub-DagmawiZelelew-181717?style=for-the-badge&logo=github)](https://github.com/DagmawiZelelew)

</div>

---

<div align="center">

### ⭐ If you find this project interesting, consider giving it a star!

**CampusVote — Bringing Campus Elections Into the Digital Era.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,50:1E3A8A,100:0F172A&height=120&section=footer" width="100%" />

</div>
