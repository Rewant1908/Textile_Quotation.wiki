# Textile Quotation System — Wiki

Welcome to the official wiki for the **Textile Quotation System**, a CSE250 – Database Management Systems project built for **KT Impex**, a textile import and export business.

This wiki contains detailed documentation explaining every part of the project in depth.

---

## Wiki Pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | Complete setup guide, package setup, troubleshooting |
| [Database](Database) | Schema design, table explanations, column decisions, relationships |
| [Node JS](Node-JS) | Backend architecture, Express, endpoints, transactions, error handling |
| [ES Modules and Vite Framework](ES-Modules-and-Vite-Framework) | What ES modules are and why they are used in this project |
| [SQL Queries and Joins](SQL-Queries-and-Joins) | All JOIN queries explained with SQL, breakdown tables, sample output, and schema relationships |
| [Frontend — React & Vite](https://github.com/Rewant1908/CSE250-TextileQuotation/wiki/Frontend-%E2%80%94-React-&-Vite) | React components, fetch() flow, folder structure, component breakdown |
| [Security](Security) | CORS, input validation, item sanitization, SQL injection prevention, transaction rollback |

---

## Project Summary

The system replaces manual textile quotation methods with a web application that:

1. Requires users to sign up and log in before accessing any feature
2. Provides role-based dashboards — admin and registered user see completely different interfaces
3. Registers customers via an enquiry form
4. Maintains a product catalogue with base prices managed by the admin
5. Generates multi-item quotations with GST calculated automatically, linked to the logged-in user
6. Stores a price snapshot at time of quote so old quotations are never affected by price changes
7. Allows admin to accept or decline quotations with a mandatory decline reason
8. Shows each user only their own quotation history, with live status updates

---

## Course Information

- **Course**: CSE250 – Database Management Systems
- **Business**: KT Impex (Textile Import & Export)
- **Database**: kt_impex
- **Repository**: [https://github.com/Rewant1908/CSE250-TextileQuotation](https://github.com/Rewant1908/CSE250-TextileQuotation)
