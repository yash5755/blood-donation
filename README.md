# Blood Donor Platform — Emergency Blood Connect, Mysore

A real-time web platform connecting blood donors, hospitals, and blood banks across Mysore city. Built by a 10-member CSE team as part of a production-level academic project.

---

## Project Overview

This platform replaces informal WhatsApp and social media appeals for emergency blood with a structured, digital system that provides:

- Real-time donor search by blood group and location
- Emergency blood request management with automated SMS alerts
- Live blood inventory dashboard for hospitals and blood banks
- Donor registration with NBTC eligibility validation
- Role-based access for donors, hospitals, blood banks, NGOs, and admins

---

## Team

| Name | Role | Responsibility |
|---|---|---|
| Yashwanth R | Team Lead / DevOps | GitHub management, server deployment, PR reviews |
| Sunil S D | DevOps / Database | MySQL setup, Nginx config, DB maintenance |
| Ullas | Backend Lead | Auth APIs, master data, API structure |
| Tejas A | Backend | OTP / SMS, forgot password, notifications |
| Syed Aadil | Backend | Donor list APIs, blood request CRUD, search |
| Varsha N | Backend | Donor registration API, eligibility logic, audit logs |
| Vibha | Frontend Lead | Login UI, forgot password UI, design system |
| Yashas M V | Frontend | Home dashboard UI, charts, API integration |
| Yashaswini I V | Frontend | Donor list UI, filter panel, pagination |
| Mathan | Frontend | Donor registration form UI, file upload |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript (Vanilla) |
| Backend | Node.js + Express.js |
| Database | MySQL |
| Server | Ubuntu + Nginx (College Server) |
| Auth | JWT + OTP via SMS |
| Notifications | MSG91 SMS API |
| Maps | Google Maps API |
| Version Control | Git + GitHub |

---

## Folder Structure

```
blood-donor-platform/
│
├── frontend/                  # All HTML, CSS, JavaScript files
│   ├── pages/                 # One folder per screen
│   │   ├── login/
│   │   ├── dashboard/
│   │   ├── donor-list/
│   │   ├── donor-register/
│   │   └── blood-request/
│   ├── components/            # Reusable UI components (navbar, sidebar, cards)
│   ├── css/                   # Global styles and design system
│   │   ├── global.css
│   │   └── variables.css
│   └── js/                    # Shared JavaScript utilities
│       ├── api.js             # All fetch/API call functions
│       └── utils.js           # Helper functions
│
├── backend/                   # Node.js + Express application
│   ├── src/
│   │   ├── routes/            # One file per module
│   │   │   ├── auth.js
│   │   │   ├── donors.js
│   │   │   ├── bloodRequests.js
│   │   │   ├── bloodBanks.js
│   │   │   └── notifications.js
│   │   ├── controllers/       # Business logic per route
│   │   ├── middleware/        # Auth middleware, error handler
│   │   ├── models/            # DB query functions per table
│   │   └── utils/             # SMS helper, JWT helper, validators
│   ├── .env.example           # Environment variable template
│   ├── app.js                 # Express app setup
│   └── server.js              # Server entry point
│
├── database/                  # All database files
│   ├── schema.sql             # Full table creation script
│   ├── seed.sql               # Test data for development
│   └── migrations/            # Future schema changes
│
├── docs/                      # Project documentation
│   ├── FSD.pdf                # Functional Specification Document
│   ├── field-visit-reports/   # Blood bank R&D reports
│   └── wireframes/            # UI wireframes
│
├── .gitignore
├── package.json
└── README.md
```

---

## Getting Started — Run the Project Locally

Follow these steps exactly. If anything fails, message Yashwanth on WhatsApp before spending more than 15 minutes stuck.

### Step 1 — Prerequisites

Make sure you have these installed on your laptop:

```bash
node --version      # Should be v18 or above
npm --version       # Should be v9 or above
mysql --version     # Should be v8 or above
git --version       # Any recent version
```

If not installed:
- Node.js → https://nodejs.org (download LTS version)
- MySQL → https://dev.mysql.com/downloads/mysql/

---

### Step 2 — Clone the Repository

```bash
git clone https://github.com/YOUR-ORG/blood-donor-platform.git
cd blood-donor-platform
```

---

### Step 3 — Set Up the Database

Open MySQL and run:

```bash
mysql -u root -p
```

Then inside MySQL:

```sql
CREATE DATABASE blood_donor_platform;
USE blood_donor_platform;
SOURCE database/schema.sql;
SOURCE database/seed.sql;
EXIT;
```

---

### Step 4 — Set Up Backend

```bash
cd backend
npm install
cp .env.example .env
```

Now open `.env` and fill in your values:

```
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=blood_donor_platform
JWT_SECRET=your_secret_key_here
MSG91_API_KEY=your_msg91_key
MSG91_SENDER_ID=BLDBNK
```

Start the backend server:

```bash
npm run dev
```

You should see: `Server running on http://localhost:5000`

---

### Step 5 — Open the Frontend

The frontend is plain HTML — no build step needed.

```bash
cd frontend
```

Open `pages/login/index.html` directly in your browser.

Or use the Live Server extension in VS Code (right-click → Open with Live Server).

---

### Step 6 — Test the API

Import the Postman collection from `docs/` into Postman and test the login endpoint:

```
POST http://localhost:5000/api/auth/login
Body: { "mobile": "9876543210", "password": "Test@1234" }
```

---

## Git Workflow — Read This Before Pushing Anything

### Branch Naming

```
main          → Production only. Never push here directly.
dev           → All features merge here first.
feature/name  → Your personal working branch.
```

Examples:
```
feature/ullas-login-api
feature/mathan-donor-form
feature/sunil-db-schema
```

### Daily Workflow

```bash
# 1. Always pull latest dev before starting work
git checkout dev
git pull origin dev

# 2. Create or switch to your feature branch
git checkout -b feature/your-name-task

# 3. Work, then commit with a clear message
git add .
git commit -m "add donor registration form validation"

# 4. Push your branch
git push origin feature/your-name-task

# 5. Open a Pull Request to dev on GitHub
# 6. Wait for Yashwanth to review and merge — do not merge your own PR
```

### Commit Message Rules

```
✅ add OTP expiry check in forgot password flow
✅ fix eligibility validation for haemoglobin field
✅ update donor list filter to include pincode search
✅ remove unused console.log from auth controller

❌ changes
❌ update
❌ fix stuff
❌ wip
```

---

## API Endpoints (Reference)

| Method | Endpoint | Description | Owner |
|---|---|---|---|
| POST | /api/auth/login | User login with JWT | Ullas |
| POST | /api/auth/forgot-password | Send OTP to mobile | Tejas |
| POST | /api/auth/reset-password | Reset password with OTP | Tejas |
| GET | /api/donors | List all donors with filters | Syed Aadil |
| POST | /api/donors | Register new donor | Varsha |
| GET | /api/donors/:id | Get donor by ID | Syed Aadil |
| PUT | /api/donors/:id | Update donor profile | Varsha |
| GET | /api/blood-requests | List all blood requests | Syed Aadil |
| POST | /api/blood-requests | Raise new blood request | Syed Aadil |
| PUT | /api/blood-requests/:id | Update request status | Syed Aadil |
| GET | /api/dashboard/stats | Dashboard summary counts | Ullas |
| GET | /api/blood-banks | List all blood banks | Ullas |

Full API documentation with request/response examples will be in the Postman collection under `docs/`.

---

## Environment Variables

Never commit your `.env` file. It is in `.gitignore`. Use `.env.example` as the template and share actual values only over WhatsApp with team leads.

---

## Deployment (College Server)

Sunil S D manages the college server. To deploy:

1. Merge feature branches to `dev`
2. Test on local — all features working
3. Merge `dev` to `main` (Yashwanth does this every Friday)
4. Sunil pulls `main` on the server and restarts the Node process with PM2

```bash
# On the server (Sunil runs this)
git pull origin main
npm install
pm2 restart blood-donor-api
```

---

## Coding Standards

- Use `camelCase` for JavaScript variables and functions
- Use `snake_case` for database column names
- Every API response must follow this format:

```json
{
  "success": true,
  "message": "Donor registered successfully",
  "data": { }
}
```

- Every error response:

```json
{
  "success": false,
  "message": "Mobile number already registered",
  "error": "DUPLICATE_MOBILE"
}
```

- Never store plain text passwords — always use `bcrypt`
- Always validate input on both frontend and backend

---

## Weekly Progress Tracking

| Week | Goal | Status |
|---|---|---|
| Week 1 | Repo setup, DB schema, server running | ⬜ |
| Week 2 | Login + auth system working end to end | ⬜ |
| Week 3 | Donor registration working | ⬜ |
| Week 4 | Donor list + search working | ⬜ |
| Week 5 | Blood request flow working | ⬜ |
| Week 6 | Dashboard + SMS alerts working | ⬜ |
| Week 7 | All features tested and bugs fixed | ⬜ |
| Week 8 | Deployed, demo-ready, presented | ⬜ |

---

## Contact

Any issues with the repo or project setup — contact **Yashwanth R** on the team WhatsApp group.

> This project is built for Mysore city with the goal of helping connect blood donors with patients in emergencies. Every line of code matters.
