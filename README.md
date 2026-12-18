# 🌾 AgriManage — Agricultural Farmer & Crop Management System

A full-stack web application for managing farmers, fields, crops, inventory, expenses and harvest sales, with email OTP verification and automatic crop-wise profit and loss reports.

![Node.js](https://img.shields.io/badge/Node.js-22.13+-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)

## ✨ Features

- **Two-step login** — email + password, then a 6-digit OTP sent to the user's own email
- **Role-based access** — separate User and Admin permissions
- **Farmer, field and crop management** — full create / read / update / delete with search
- **Inventory** — stock levels with low-stock alerts
- **Expenses & harvest sales** — crop-wise costs, yield and revenue
- **Dashboard** — totals, net profit, expense breakdown, upcoming harvests
- **Reports** — crop-wise profit and loss, printable, with CSV export
- **Admin panel** — disable or delete user accounts
- **Responsive UI** — works on desktop and mobile

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js (REST API) |
| Database | SQLite (`node:sqlite`) |
| Authentication | JSON Web Tokens, bcryptjs, email OTP |
| Email | Nodemailer (Gmail SMTP) |
| Security | Helmet, express-rate-limit |

## 🚀 Getting Started

**Prerequisite:** [Node.js](https://nodejs.org) 22.13 or newer

```bash
git clone https://github.com/YOUR_USERNAME/agri-farm-management.git
cd agri-farm-management
npm install
cp .env.example .env      # Windows: copy .env.example .env
npm start
```

Open **http://localhost:3000**. The database and sample data are created automatically on the first run.

> Always start the app with `npm start`. Opening the HTML files directly or with Live Server will not work because the app needs its backend.

### 📧 Email OTP setup

The app sends the OTP **to the email address of the person logging in**. Your Gmail account is only the sender.

1. Turn on **2-Step Verification** in your Google account.
2. Create an **App password** at https://myaccount.google.com/apppasswords
3. Put them in the `.env` file:
   ```
   EMAIL_USER=yourgmail@gmail.com
   EMAIL_PASS=your 16 character app password
   ```
4. Restart the server.

If `.env` is left empty, OTPs are printed in the terminal instead, which is handy for local development.

### Demo accounts

| Role | Email | Password |
|---|---|---|
| User | `farmer@farm.com` | `Farmer@123` |
| Admin | `admin@farm.com` | `Admin@123` |

The OTP for these two demo accounts is always printed in the terminal, because they have no real inbox.

> For local demonstration only. Remove them or change their passwords before any public deployment.

## 🔐 Login Flow

```
Email + password ──► password correct? ──► 6-digit OTP emailed
                                                  │
                                    OTP correct (within 5 minutes)
                                                  │
                                    secure session cookie issued ──► Dashboard
```

- OTP is random, expires in **5 minutes**, works **once**, and allows **5 attempts**
- Only a hash of the OTP is stored in the database
- No session exists until the OTP is verified
- 30-second cooldown between OTP requests

## 🗄️ Database Schema

```mermaid
erDiagram
    users ||--o{ farmers : owns
    users ||--o{ fields : owns
    users ||--o{ crops : owns
    users ||--o{ inventory : owns
    users ||--o{ expenses : owns
    users ||--o{ harvests : owns
    users ||--o| login_otps : verifies
    farmers ||--o{ fields : has
    fields ||--o{ crops : grows
    crops ||--o{ expenses : incurs
    crops ||--o{ harvests : produces
```

## 🔌 API Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/health` | Server status | Public |
| `POST` | `/api/auth/register` | Create account and send OTP | Public |
| `POST` | `/api/auth/login` | Check password and send OTP | Public |
| `POST` | `/api/auth/verify-otp` | Verify OTP and start session | Public |
| `POST` | `/api/auth/resend-otp` | Send a new OTP | Public |
| `POST` | `/api/auth/logout` | Log out | Public |
| `GET` | `/api/auth/me` | Current user | User |
| `PUT` | `/api/auth/profile` | Update profile | User |
| `PUT` | `/api/auth/password` | Change password | User |
| `GET` `POST` | `/api/{resource}` | List or create records | User |
| `PUT` `DELETE` | `/api/{resource}/:id` | Update or delete a record | User |
| `GET` | `/api/dashboard` | Dashboard statistics | User |
| `GET` | `/api/reports` | Profit and loss report | User |
| `GET` | `/api/users` | List users | Admin |
| `PATCH` | `/api/users/:id/toggle` | Enable or disable a user | Admin |
| `DELETE` | `/api/users/:id` | Delete a user | Admin |

`{resource}` is one of: `farmers`, `fields`, `crops`, `inventory`, `expenses`, `harvests`

## 🔒 Security

- Passwords hashed with bcrypt
- Email OTP verification on every login
- JWT stored in `httpOnly`, `SameSite=Strict` cookies
- Parameterized queries against SQL injection
- Output escaping and Content Security Policy against XSS
- Server-side input validation
- Rate limiting on login and OTP attempts
- Per-user data isolation
- Sessions invalidated on password change

## 📁 Project Structure

```
agri-farm-management/
├── server.js               # Application entry point
├── package.json
├── .env.example            # Email settings template
├── src/
│   ├── db.js               # Schema and seed data
│   ├── otp.js              # OTP generation and verification
│   ├── mailer.js           # Sends OTP emails
│   ├── validate.js         # Input validation
│   ├── middleware/
│   │   └── auth.js         # JWT and role checks
│   └── routes/
│       ├── auth.js         # Authentication
│       ├── crud.js         # CRUD for all resources
│       ├── reports.js      # Dashboard and reports
│       └── users.js        # Admin user management
├── public/                 # Frontend (13 pages)
│   ├── *.html
│   ├── css/style.css
│   └── js/
└── data/                   # SQLite database (created at runtime, git-ignored)
```

## 🔮 Future Improvements

- [ ] Weather forecast integration
- [ ] Live mandi (market) prices
- [ ] Email-based password reset
- [ ] Multi-language support
- [ ] Pagination for large datasets
- [ ] Cloud deployment

