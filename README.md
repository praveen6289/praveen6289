# Kuthadi Praveen Kumar

**Backend-focused Full-Stack Developer · Node.js · Express.js · React.js · MongoDB · PostgreSQL**

📍 Hyderabad, India · 🟢 Open to work — immediate joiner · [LinkedIn](https://www.linkedin.com/in/kuthadipraveen/)

I build and maintain REST APIs and full-stack web applications with Node.js, Express.js, React.js and SQL/NoSQL databases. I have **2.5 years of software development experience** (ScriptBees, 2023–2025), covering API design, authentication, database optimisation, legacy refactoring and production support. Before that, I worked in technical support at Genpact (2017–2021).

---

## 🛠️ Tech stack

| Area | Technologies |
|---|---|
| **Backend** | Node.js, Express.js, REST APIs, JWT authentication, input validation, error handling |
| **Databases** | MongoDB (schema design, indexing, Atlas), PostgreSQL, MySQL |
| **Frontend** | JavaScript (ES6+), React.js (Hooks, Context API, React Router), HTML5, CSS3, Bootstrap |
| **Testing** | Automated API tests with the Node.js test runner and Supertest |
| **DevOps & Cloud** | Docker, Docker Compose, Nginx, CI/CD, GCP (Cloud Run, Cloud Build, Artifact Registry, Secret Manager) |
| **Tools** | Git, GitHub, Git Flow, Webpack, Babel |

---

## 💼 Experience

### Consultant, Software Engineer — ScriptBees IT Pvt Ltd, Hyderabad
*Feb 2023 – Aug 2025*

- Built and maintained REST APIs in Node.js and Express.js with authentication, validation, error handling and database integration.
- Cut average API response times by about **30%** through query analysis, schema refactoring and indexing.
- Wrote automated API tests with the Node.js test runner and Supertest.
- Refactored legacy code for maintainability and clearer separation of concerns.
- Took part in code reviews, QA, deployments, production troubleshooting and hotfixes.

**Client project — VolunteerMark (volunteer management platform)**
A platform for nonprofits and event coordinators to handle volunteer registration, event scheduling, attendance and service hours.
- Developed REST APIs in Node.js and Express.js.
- Designed MongoDB schemas for volunteers, events, positions and attendance, supporting one-time, scheduled and recurring opportunities.
- Worked on the CanJS front end and its migration to React.js.

*Client work — the source code is private.*

---

## 📂 Projects

### [TaskHubly](https://github.com/praveen6289/TaskHubly) — full-stack task manager
A task management app built as an npm-workspaces monorepo, with a Node.js/Express REST API, a React front end and a containerised deployment setup.

- **REST API (Express 5 + MongoDB):** create, list, fetch, update and delete tasks, with a health-check endpoint.
- **Validation:** strict input checks on create and update, with a whitelist of updatable fields, so clients can't overwrite IDs or timestamps.
- **Error handling:** central error handler that hides internal messages in production, plus JSON 404 handling for unknown routes.
- **Request tracing:** middleware that gives every request a unique `X-Request-Id` and uses it in logs.
- **Testing:** automated API tests with the Node.js test runner and Supertest, covering validation, error and routing cases.
- **Docker:** multi-stage client build served by Nginx, a server image, and Docker Compose with MongoDB, a health check and a persistent volume.
- **CI:** GitHub Actions runs the backend tests and the front-end build on every push.

**Stack:** Node.js 22, Express 5, MongoDB, React 19, React Router 7, Webpack, Babel, Docker, Docker Compose, Nginx, GitHub Actions

---

## 📚 Currently working on

- Backend architecture and system design for scalable Node.js services
- API security and testing practices
- MongoDB and PostgreSQL performance tuning

---

📫 Reach me on [LinkedIn](https://www.linkedin.com/in/kuthadipraveen/).
