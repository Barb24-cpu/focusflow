# FocusFlow - Frontend

FocusFlow is a productivity web app that brings tasks, projects, personal notes, GitHub activity and analytics into one dashboard. This repository is the **React frontend**. The API lives in the backend repository: **[https://github.com/dericknyamao50-afk/FocusFlow-backend]**.

## Features

- **Overview dashboard:** greeting, tasks due today, overdue tasks, active projects, tasks completed in the last 7 days, and a prioritised "today" list.
- **Projects and divisions:** create projects, split them into divisions (workstreams), and track issues and completion rate.
- **Task board:** add tasks with a title, priority, due date, project and division. Tabs for Today's Focus, Overdue, Upcoming and Completed.
- **Personal workspace (Notes):** write, edit, search and delete notes, with titles and quick-start templates.
- **Focus timer:** 25-minute focus sessions linked to your tasks.
- **GitHub activity:** connect a GitHub account to see repositories, commits, issues and pull requests.
- **Analytics:** focus minutes per day, tasks completed per day, story points, consistency streak, and a project and division breakdown.
- **Accounts:** register, log in and log out, with strong-password rules, change password, and forgot password using an emailed one-time code (OTP) and reset link.

## Tech stack
React, Vite, Tailwind CSS, react-router-dom, Axios, Recharts, Lucide icons

## Getting started
Requires Node.js 18+ and the backend running.

```bash
git clone <this-repo-url>
cd <repo-folder>
npm install
```

```
VITE_API_URL=http://localhost:5000
```

Start the app:

```bash
npm run dev
```

Open **http://localhost:5173** (use `localhost`, not `127.0.0.1`, or login cookies will be blocked).

## Scripts
| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build |

## Project structure
```
src/
  components/   reusable UI (layout/AppHeader, dashboard widgets, ...)
  context/      AuthContext, ThemeContext
  hooks/        useAuth, useTasks, ...
  pages/        Dashboard, Tasks, Projects, Notes, GitHubActivity, Analytics, Login, Register, ...
  services/     API calls (api.js, taskService.js, noteService.js, ...)
  utils/        constants and helpers
```

## Password rules

Registration, change password and reset password all require:

- at least 8 characters
- at least one uppercase letter
- at least one lowercase letter
- at least one number
- at least one special character

The rules are defined in `src/utils/passwordRules.js` and shown as a live checklist on each form. The backend enforces them again.


## Deployment
Build with `npm run build` and host the `dist/` folder (for example on Vercel or Netlify). Set `VITE_API_URL` to the deployed backend address.

## Team
Barbara Oktoi, Derrick Nyamao, Brian Oduor, Musa, Mohamed Issack


