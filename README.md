<div align="center">

# Lavendra Finance

**A premium personal finance tracker for managing expenses, budgets, and spending insights.**

</div>

---

## ✨ Features

- 🔐 **Authentication** — secure register/login with JWT and bcrypt-hashed passwords
- 📊 **Dashboard** — at-a-glance overview of spending, balances, and trends
- 💸 **Expense Tracking** — add, edit, delete, and categorize expenses with payment methods
- 🎯 **Budgets** — set monthly budgets per category and track progress
- 📈 **Analytics** — interactive charts breaking down spending by category and time
- 🧾 **Reports** — generate monthly summary reports
- 🛡️ **Admin Panel** — role-based access for managing users
- 👤 **Profile & Settings** — manage account details and preferences

---

## 🛠 Tech Stack

| Layer        | Technology |
|--------------|------------|
| **Frontend** | Vite, React 19, React Router DOM, Tailwind CSS v4, Framer Motion, Recharts |
| **Backend**  | Node.js, Express, JWT, bcrypt |
| **Database** | Microsoft SQL Server (managed via SSMS) |

---

## 📁 Project Structure

```
.
├── database/
│   ├── 01_schema.sql              Tables, constraints, indexes
│   ├── 02_functions.sql           User-defined functions
│   ├── 03_triggers.sql            Triggers
│   ├── 04_views.sql               Views
│   ├── 05_procedures.sql          Stored procedures
│   ├── 06_advanced_queries.sql    JOINs, HAVING, UNION, CTE, CURSOR
│   └── 07_seed.sql                Demo data
│
├── server/
│   └── index.js                   Express API (auth, expenses, budgets, reports)
│
├── src/
│   ├── components/
│   │   ├── app-shell.tsx          Main app layout/shell
│   │   └── ui/                    Reusable UI components (button, card, dialog, table, etc.)
│   ├── hooks/
│   │   └── use-mobile.tsx
│   ├── integrations/
│   │   └── supabase/client.ts     Supabase-compatible client shim → talks to /api
│   ├── lib/
│   │   ├── auth.tsx               Auth context/provider
│   │   ├── expenses.ts            Expense helpers/types
│   │   └── utils.ts
│   ├── routes/
│   │   ├── index.tsx              Landing page
│   │   ├── login.tsx
│   │   ├── register.tsx
│   │   └── _app/
│   │       ├── dashboard.tsx
│   │       ├── expenses.tsx
│   │       ├── budgets.tsx
│   │       ├── analytics.tsx
│   │       ├── reports.tsx
│   │       ├── settings.tsx
│   │       ├── profile.tsx
│   │       └── admin.tsx
│   ├── main.tsx                   App entry point
│   └── styles.css
│
├── .env.example
├── package.json
└── vite.config.ts
```

---

<div align="center">

Built by the Lavendra Finance team

</div>
