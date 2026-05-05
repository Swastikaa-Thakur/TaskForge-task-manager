# TaskForge — Team Task Manager

> A full-stack-style web app for team collaboration, task tracking, and project management with role-based access control.

🔗 **Live Demo:** [your-netlify-url.netlify.app](#) *(replace after deployment)*
📁 **GitHub Repo:** [github.com/your-username/taskforge](#) *(replace after upload)*

---

## 📸 Preview

A dark-themed, modern task management dashboard featuring:
- Real-time project progress tracking
- Role-based views (Admin vs Member)
- Overdue task alerts
- Team member management

---

## 🚀 Features

### Authentication
- Signup and Login with email/password validation
- Session persistence across page reloads (localStorage)
- Role selection on signup (Admin or Member)

### Role-Based Access Control
| Feature | Admin | Member |
|---|---|---|
| Create Projects | ✅ | ❌ |
| Delete Projects | ✅ | ❌ |
| View All Tasks | ✅ | ❌ |
| Manage Team Roles | ✅ | ❌ |
| Create Tasks | ✅ | ✅ |
| Update Task Status | ✅ | ✅ (own tasks) |
| View Dashboard | ✅ | ✅ |

### Projects
- Create projects with name, description, and color tag
- Assign team members to projects
- View per-project task progress with a live progress bar
- Delete projects (removes all associated tasks)

### Tasks
- Create tasks with title, description, project, assignee, priority, and due date
- Three status levels: To Do → In Progress → Done
- Priority levels: High / Medium / Low
- Filter tasks by project, status, and priority
- Overdue detection (tasks past due date that aren't done)
- Edit or delete tasks inline

### Dashboard
- Stats: Total Tasks, Completed, Overdue, In Progress, Projects, Team Members
- Recent tasks list
- Overdue tasks panel
- Projects overview with completion percentages

### Team Management *(Admin only)*
- View all registered members
- See how many tasks each member has assigned
- Toggle member roles between Admin and Member

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| UI Framework | React (CDN) — no build step |
| Fonts | Syne + DM Sans (Google Fonts) |
| Data Layer | localStorage (client-side persistence) |
| Deployment | Netlify (static hosting) |

> **Note:** This project uses `localStorage` as the database, making it a fully self-contained single-file application — no backend server or database setup required. This makes it ideal for static hosting on Netlify.

---

## 📦 Project Structure

```
taskforge/
├── index.html       # Entire application (HTML + CSS + JS)
└── README.md        # This file
```

---

## 🌐 Deployment — Netlify

### Option 1: Drag & Drop (Fastest)
1. Go to [netlify.com](https://netlify.com) and sign in
2. Click **"Add new site" → "Deploy manually"**
3. Drag and drop the `index.html` file onto the upload zone
4. Your app is live in seconds ✅

### Option 2: GitHub Integration
1. Push this repo to GitHub
2. Go to Netlify → **"Add new site" → "Import from Git"**
3. Connect your GitHub repo
4. Set **Publish directory** to `/` (root)
5. Click **Deploy** ✅

---

## 🔑 Demo Credentials

| Role | Email | Password |
|---|---|---|
| Admin | admin@demo.com | admin123 |
| Member | member@demo.com | member123 |
| Member | jordan@demo.com | pass123 |

---

## ⚙️ Running Locally

No installation needed. Just open the file:

```bash
# Clone the repo
git clone https://github.com/your-username/taskforge.git
cd taskforge

# Open directly in browser
open index.html
# or double-click index.html in your file explorer
```

---

## 🧩 API Design (Logical REST Structure)

Even though this app uses localStorage, the data operations follow REST API conventions:

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | /auth/signup | Register new user | Public |
| POST | /auth/login | Authenticate user | Public |
| GET | /projects | List all projects | Admin |
| POST | /projects | Create project | Admin |
| DELETE | /projects/:id | Delete project | Admin |
| GET | /tasks | List tasks (filtered) | Auth |
| POST | /tasks | Create task | Auth |
| PATCH | /tasks/:id | Update task | Auth (owner/admin) |
| DELETE | /tasks/:id | Delete task | Auth (owner/admin) |
| GET | /users | List team members | Admin |
| PATCH | /users/:id/role | Toggle role | Admin |

---

## 🔐 Validations

- All form fields validated before submission
- Password minimum 6 characters
- Duplicate email prevention on signup
- Permission checks on all destructive actions (delete)
- Members can only edit tasks assigned to them or created by them

---

## 📋 Assignment Checklist

- [x] User Authentication (Signup/Login)
- [x] Project & Team Management
- [x] Task Creation, Assignment & Status Tracking
- [x] Dashboard (tasks, status, overdue)
- [x] REST API structure & proper validations
- [x] Role-Based Access Control (Admin/Member)
- [x] Deployed on Netlify

---

## 👤 Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)
- Email: your@email.com

---

## 📄 License

MIT License — free to use and modify.
