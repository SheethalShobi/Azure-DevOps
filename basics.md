### Azure DevOps
(ADO) is a SaaS platform by Microsoft that integrates tools, practices, and processes to implement DevOps across the software development lifecycle.

----

#### 🔹 1. Azure Boards – Planning & Tracking

Purpose: Plan work items, track progress, and manage sprints.
Supports: Agile, Scrum, and Kanban methodologies.
Key Features:

- Work item tracking (Epics, Features, User Stories, Bugs)
- Sprint planning and backlog management
- Developer communication and collaboration

---


#### 🔹 2. Azure Repos – Source Code Management

Purpose: Host and manage source code in private Git repositories.
Key Features:

- Branching strategies
- Pull requests and code reviews
- Collaboration among developers

-----


#### 🔹 3. Azure Pipelines – CI/CD Automation

Purpose: Build, test, and deploy applications automatically.
Stages:

Test → Build Image → Push to Repo → Deploy to Dev → Test → Deploy to Production


- Templates:

Reusable YAML templates for jobs, steps, and workflows


Supports:

- Multi-platform (Windows, Linux, macOS)
- Containerized deployments (Docker, Kubernetes)

-----


#### 🔹 4. Azure Artifacts – Package Management

- Purpose: Store and share packages (Maven, npm, NuGet, etc.)
- Note: For containerized apps, Container Registries (like ACR) are preferred over traditional artifacts.

-----

 #### 🔹 5. Azure Test Plans – Testing & Quality Assurance

Purpose: Manual and exploratory testing
Key Features:

- Test case management
- Test suites and plans
- Rich reporting and traceability
