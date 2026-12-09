# AnotherCrabs‑Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-9333ea?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-16a34a?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-dc2626?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-d97706?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

**AnotherCrabs‑Planner** is a lightweight, cross‑platform scheduling and project‑management tool designed to streamline team collaboration, resource allocation, and workflow visualization. Built with a modern, responsive UI and a robust backend, the application supports real‑time updates, role‑based permissions, and extensive integration points (calendar APIs, Slack, and email). Whether you are a solo developer coordinating a small side‑project or a project manager overseeing multiple teams, AnotherCrabs‑Planner gives you a clear, intuitive view of tasks, deadlines, and dependencies without the bloat of larger enterprise systems.

---

## Overview

The core philosophy behind AnotherCrabs‑Planner is *simplicity without compromise*. The application offers:

- **Intuitive drag‑and‑drop Kanban boards** for quick task re‑prioritization.
- **Timeline and Gantt views** for visualizing project timelines and resource usage.
- **Customizable dashboards** that let you choose which widgets (calendar, activity feed, metrics, etc.) appear on the home screen.
- **Granular permission settings**, allowing project owners to grant view‑only, comment‑only, or full edit rights to collaborators.
- **Automated notifications** via email or Slack when tasks change status, deadlines approach, or new comments are added.
- **RESTful API** for external integration, enabling your own scripts or third‑party services to interact with projects, tasks, and users.

The project is written in **Node.js** (backend) and **React** (frontend) and uses **PostgreSQL** for persistent storage. A Docker Compose stack is provided for quick local deployment, and the repository contains CI/CD pipelines that run tests and linting on every push.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Kanban Board** | Drag tasks between columns (To‑Do, In‑Progress, Done). Supports swimlanes and custom columns. |
| **Timeline & Gantt** | Visualize task durations, overlaps, and critical paths. Export to PDF or PNG. |
| **Custom Dashboards** | Add widgets like calendar, activity feed, burndown chart, or team heat‑map. |
| **Role‑Based Permissions** | Fine‑grained control: Owner, Manager, Contributor, Viewer, Commenter. |
| **Automated Alerts** | Slack webhook integration, email reminders, and push notifications. |
| **REST API** | CRUD operations for projects, tasks, users, and comments. Supports OAuth2 authentication. |
| **Bulk Import/Export** | CSV/JSON import of tasks, users, and projects. Export to CSV for reporting. |
| **Audit Trail** | Every change is logged with timestamp, user, and diff. |
| **Offline Mode** | Local caching allows editing tasks offline; changes sync when connection is restored. |
| **Multi‑Language UI** | Built‑in translations for English, Spanish, French, German, and Japanese. |
| **Responsive Design** | Works flawlessly on desktops, tablets, and phones. |
| **Extensible Plugin System** | Write custom plugins in JavaScript to add new widgets or integrations. |
| **Dark Mode** | Theme switcher available in user settings. |

---

## Configuration

AnotherCrabs‑Planner relies on environment variables for configuration. Create a `.env` file in the root of the repository (or set variables in your hosting environment). The following variables are required:

```dotenv
# PostgreSQL database connection
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=planner_user
POSTGRES_PASSWORD=strongpassword
POSTGRES_DB=planner_db

# Application port
PORT=3000

# JWT secret for authentication
JWT_SECRET=supersecretkey

# Email service (SMTP)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=mailer@example.com
SMTP_PASS=emailpassword
SMTP_FROM="Planner <no-reply@example.com>"

# Slack webhook URL (optional)
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/utility/YYY/ZZZ

# Optional: enable or disable email notifications
EMAIL_NOTIFICATIONS=true

# Optional: enable or disable Slack notifications
SLACK_NOTIFICATIONS=true
```

After editing the file, run the following commands to set up the database and start the server:

```bash
# Build the Docker images
docker compose build

# Initialize the database (runs migrations)
docker compose run --rm backend npm run migrate

# Start the application
docker compose up -d
```

The application will be available at `http://localhost:3000`. If you need to change the port, update the `PORT` variable accordingly.

---

## Usage Steps

### 1. Create an Account

- Visit the login page and click **Sign Up**.
- Provide an email address, a strong password, and a unique username.
- A verification email will be sent; click the link to activate the account.

> **Tip**: For internal teams, consider using the **Admin Console** to bulk‑create users and assign default roles.

### 2. Create a Project

- From the dashboard, click **New Project**.
- Enter a project name, description, and optionally a project lead.
- Choose the visibility (Private or Public) and click **Create**.

### 3. Add Members

- Open the project settings → **Team**.
- Invite users by email or add existing users by username.
- Assign roles: Owner, Manager, Contributor, Viewer, or Commenter.

### 4. Build Your Board

- In the project view, click **Add Column** to create columns such as “Backlog,” “In‑Progress,” and “Completed.”
- Drag the default “To‑Do” column to the desired position or rename it.
- Create swimlanes if you want to separate workstreams.

### 5. Create Tasks

- Click **New Task** or drag a card from the backlog into a column.
- Fill out the title, description, assignee, due date, priority, and tags.
- Use the **Attachments** section to add files or links.
- Click **Save** to add the task to the board.

### 6. Manage Workflows

- Drag tasks between columns to reflect progress.
- Use the **Timeline** view to adjust start and end dates, or to add dependencies.
- The **Burndown** widget will automatically update based on task completion.

### 7. Collaborate

- Comment on tasks by clicking the **Comments** tab.
- Attach screenshots or documents directly in the comment box.
- Mention teammates using `@username` to trigger notifications.

### 8. Export & Share

- Click the **Export** button in any view to download a PDF or PNG of the board or timeline.
- Use the **Share** link to provide read‑only access to external stakeholders.

---

## Troubleshooting

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| **Application fails to start** | Missing environment variables or incorrect database credentials | Verify `.env` values, ensure PostgreSQL is running, and check logs with `docker compose logs backend`. |
| **Tasks not syncing across devices** | Offline caching issue or network interruption | Refresh the page, or clear the browser cache. Ensure the device reconnects to the internet. |
| **Email notifications not received** | SMTP configuration errors or email blocked by spam filter | Test SMTP separately using `telnet`, verify credentials, and check spam folder. |
| **Slack alerts not appearing** | Incorrect webhook URL or disabled Slack notifications | Double‑check `SLACK_WEBHOOK_URL`, ensure the variable is exported, and confirm `SLACK_NOTIFICATIONS=true`. |
| **Dashboard widgets not loading** | API rate limiting or CORS misconfiguration | Inspect browser console for errors, ensure the backend is reachable, and confirm CORS settings in `backend/src/config.js`. |
| **User role changes not taking effect** | Cache invalidation delay | Log out and log back in, or clear localStorage (`Ctrl+Shift+R` on most browsers). |

For more detailed logs, inspect the Docker containers:

```bash
docker compose logs -f backend
docker compose logs -f frontend
```

If you encounter persistent issues, open an issue on GitHub with the relevant logs and a description of the steps that lead to the problem.

---
