# Task Manager

The frontend of a task manager for teams and organizations, inspired by Plane and Jira. It covers the whole path of a task: someone assigns it, someone does it, and someone checks the result.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/board-dark.png">
<img src="docs/screenshots/board-light.png" alt="A project board with columns for backlog, to do, in progress, in review and done">
</picture>

<sub>The interface is in Russian. The people and tasks in the screenshot are made up.</sub>

## What it does

**Work on tasks**

- Four views of a project: board with drag and drop, list, calendar and timeline
- Subtasks, checklists, comments, attachments and links between tasks
- Templates, recurring tasks, bulk actions, drafts and a trash bin
- Filters you can save as views, and search from anywhere with `Ctrl+K`

**Keep work under control**

- Assignments with a controller who accepts the result or sends it back
- Requests to move a deadline, and a mark that the assignee has read the task
- One assignment sent to several departments, with shared progress

**See the big picture**

- Cycles and modules with burndown charts
- Analytics by project and department, plus scheduled reports
- Org structure, roles, guest access and an audit log

**Stay up to date**

- Boards and notifications update live
- Notifications on the site, in Telegram and by email
- An AI assistant that answers questions and drafts tasks from meeting notes, when the server has it turned on

## Built with

|                 |                                            |
| :-------------- | :----------------------------------------- |
| Core            | React 19, TypeScript, Vite, React Router   |
| Interface       | Tailwind CSS 4, Radix UI, Lucide, Recharts |
| State and forms | Zustand, React Hook Form, Zod              |
| Data            | Axios, Server-Sent Events                  |
| Deployment      | Docker, Caddy                              |

Pages load on demand, and long lists are virtualized, so only the visible rows are drawn.

## Run it locally

You need Node.js 20.19 or newer, or 22.12 or newer.

```bash
git clone https://github.com/theAbuumar/managment-front.git
cd managment-front
npm install
cp .env.example .env
npm run dev
```

`VITE_API_URL` in `.env` is the address of the API. The backend lives in a separate repository: [task-management-backend](https://github.com/theAbuumar/task-management-backend).

| Command          | What it does                           |
| :--------------- | :------------------------------------- |
| `npm run dev`    | Starts the dev server                  |
| `npm run build`  | Checks types and builds for production |
| `npm run lint`   | Runs ESLint                            |
| `npm run format` | Formats the code with Prettier         |

## Project structure

```
src/
  api/          HTTP client and one file per API resource
  components/   shared interface parts
  features/     one folder per section: issues, cycles, analytics, AI...
  lib/          dates, drafts, live updates, helpers
  routes/       route table and error pages
  stores/       Zustand stores
```

The [changelog](CHANGELOG.md) (in Russian) records every change to the app.
