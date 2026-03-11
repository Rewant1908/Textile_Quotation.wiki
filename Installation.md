# Installation & Setup

This page contains the complete step by step guide to set up the Textile Quotation System on your local machine.

---

## Prerequisites

Before starting make sure you have the following installed:

| Tool | Purpose | Download |
|---|---|---|
| Node.js v18+ | Runs the backend server | https://nodejs.org |
| MariaDB | Database server | https://mariadb.org |
| Git | Version control | https://git-scm.com |
| WSL (Linux) | Linux environment on Windows | Windows Store |

---
## install Intellij IDEA Version 2025.2.6
- **[Link to download intellij IDEA](https://www.jetbrains.com/idea/download/?section=windows)**
### Use university email id to get licence of idea Ultimate

## Install wsl on windows
- **[use the following command-line to install wsl](https://learn.microsoft.com/en-us/windows/wsl/install)**

## create GitHub repository 
-**[GitHub link for Textile Quotation System](https://github.com/Rewant1908/CSE250-TextileQuotation)**

## Install node.js
- **[node.js](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-22-04)**


## Step 1 — Clone the Repository
```bash
git clone https://github.com/Rewant1908/CSE250-TextileQuotation.git
cd CSE250-TextileQuotation
```

This downloads the project to your local machine and moves into the project folder.

---

## Step 2 — Install Dependencies
```bash
cd backend
npm install
```

This reads `package.json` and installs all required packages — `express`, `cors`, `mariadb`, and `dotenv` — into a `node_modules` folder.

---

## Step 3 — Set Up the Database

Start your MariaDB server and run:
```bash
mariadb -u root -p -e "CREATE DATABASE kt_impex;"
mariadb -u root -p kt_impex < database/schema.sql
```

The first command creates the database. The second runs the schema file which creates all 4 tables — `customers`, `products`, `quotations`, `quotation_items`.

---

## Step 4 — Configure Environment Variables
```bash
cp backend/.env.example backend/.env
```

Open `backend/.env` and fill in your actual credentials:
```env
DB_HOST=localhost
DB_USER=root
DB_PASS=your_mariadb_password
DB_NAME=kt_impex
PORT=5000
```

> Never commit your real `.env` file to GitHub. It is listed in `.gitignore` for this reason.

---

## Step 5 — Start the Server
```bash
cd backend
npm start
```

You should see:
```
🚀 Dealer Server running on port 5000
✅ MariaDB Connected to you database Engine
```

If you see these two lines the backend is fully running.

---

## Step 6 — Open the Frontend

Open `frontend/index.html` directly in your browser. The frontend connects to the backend at `http://localhost:5000`.

---

## Common Errors & Fixes

| Error | Cause | Fix |
|---|---|---|
| `DB Connection Error` | Wrong password in `.env` | Check `DB_PASS` in `.env` |
| `Unknown database kt_impex` | Database not created | Run Step 3 again |
| `Cannot find module` | Dependencies not installed | Run `npm install` in backend folder |
| `Port 5000 already in use` | Another process using port 5000 | Change `PORT` in `.env` to 5001 |