<div align="center">

<img src="docs/brand/mark.svg" alt="" width="72">

# loan-desk

🏦 **A back office for loan applications, from the first draft to the final decision**

`Django 5.2` · `DRF` · `PostgreSQL` · `Redis` · `Celery` · `Vue 3` · `TypeScript`

</div>

<br>

> [!NOTE]
> **Planned.** This is the capstone of my learning path. First I build smaller projects:
> a todo API that grows from JSON-file storage to PostgreSQL, Redis and Celery, plus a Vue client.
> Then I build loan-desk from scratch. The design is ready, the backend isn't started yet.

<br>

## 📑 Contents

- [💡 What it does](#-what-it-does)
- [👥 Roles](#-roles)
- [📏 Domain rules](#-domain-rules)
- [🖥️ Screens](#️-screens)
- [🎨 Design](#-design)
- [🛠️ Stack](#️-stack)
- [🗺️ Roadmap](#️-roadmap)
- [🚀 Getting started](#-getting-started)
- [🗂️ Project structure](#️-project-structure)

<br>

## 💡 What it does

A loan officer creates an application, an underwriter checks the client, and a head of department makes the decision.
loan-desk moves every application through these steps and records who did what and when.

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> submitted: officer submits
    draft --> cancelled: officer cancels
    submitted --> in_review: underwriter takes it
    in_review --> approved: head approves
    in_review --> rejected: head rejects, with a reason
    approved --> [*]
    rejected --> [*]
    cancelled --> [*]
```

<br>

## 👥 Roles

|                                       | Loan officer | Underwriter | Head of department | Admin |
| ------------------------------------- | :----------: | :---------: | :----------------: | :---: |
| Create and edit drafts                |      ✅      |             |                    |       |
| Submit or cancel an application       |      ✅      |             |                    |       |
| Take an application into review       |              |     ✅      |                    |       |
| See the client's income and debt load |              |     ✅      |         ✅         |       |
| Approve or reject                     |              |             |         ✅         |       |
| Manage users and roles                |              |             |                    |  ✅   |

One person can hold more than one role, for example an officer who is also acting head. The maker-checker rule below still applies.

<br>

## 📏 Domain rules

- **Maker-checker.** The person who created an application can't approve or reject it, even with the head role.
- **Permissions are checked on the server.** A hidden button in the UI is a convenience, not protection.
- **Nothing is deleted.** Applications get cancelled, not removed. Every status change is recorded with who, when, and from which status to which.
- **A rejection needs a reason.** It's saved in the history.
- **Money is never a float.** Amounts are stored as integers in tyiyn, the smallest unit of the som. The server does all final calculations with `Decimal`.
- **Debt load is visible.** The debt-to-income ratio after the new loan is shown next to the 50% limit.
- **Double-entry ledger.** Every posting debits one account and credits another for the same amount. Balances are calculated from postings, not stored.
- **No double charges.** A posting request carries an idempotency key. Repeating it with the same key returns the first result and posts nothing new.

<br>

## 🖥️ Screens

| Screen              | What's on it                                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Applications**    | The queue with status tabs, search and role-based actions: "Take into review" for an underwriter, "Make a decision" for a head |
| **Application**     | The loan terms, client and debt load, payment schedule, decision panel and an audit log that can't be edited                   |
| **New application** | Client lookup, product, amount, term and a preliminary estimate. The exact schedule is calculated on the server                |
| **Accounts**        | Accounts, postings with running balances, and a posting form with an idempotency key                                           |

The design switches between roles in the header, so every screen can be seen as an officer, an underwriter, a head, or an acting head who is also the creator.

<br>

## 🎨 Design

A light "paper and ink" look for a tool people use all day: calm background, white cards, one green accent.

### 🔤 Fonts

| Font                                                       | Role                                                           |
| ---------------------------------------------------------- | -------------------------------------------------------------- |
| [Golos Text](https://fonts.google.com/specimen/Golos+Text) | Interface, headings, body text                                 |
| [PT Mono](https://fonts.google.com/specimen/PT+Mono)       | Amounts, application numbers, account numbers, dates in tables |

Amounts are always monospaced and right-aligned, so digits line up in columns.

### 🎨 Palette

| Token         | Hex       | Used for                         |
| ------------- | --------- | -------------------------------- |
| `bg`          | `#F4F2ED` | Page background                  |
| `surface`     | `#FFFFFF` | Cards, tables, header            |
| `surface-2`   | `#ECE9E2` | Tabs, row dividers               |
| `line`        | `#DDD8CE` | Borders                          |
| `text`        | `#191D23` | Main text                        |
| `muted`       | `#555D68` | Secondary text                   |
| `faint`       | `#6E7580` | Column headers, hints            |
| `accent`      | `#0F6B5C` | Primary buttons, links, the logo |
| `accent-soft` | `#E1F0EC` | Selected items                   |

### 🏷️ Statuses

| Status    | Text      | Background |
| --------- | --------- | ---------- |
| Draft     | `#5B6470` | `#ECEEF0`  |
| Submitted | `#2450B8` | `#E5ECFB`  |
| In review | `#8A4B00` | `#FCEFD5`  |
| Approved  | `#17663F` | `#DFF2E7`  |
| Rejected  | `#A3241C` | `#FBE3E1`  |
| Cancelled | `#6E7580` | `#EEECE7`  |

Each status is a label with a small square marker, so it doesn't rely on color alone.

<br>

## 🛠️ Stack

| Layer                     | Technologies                                                                   |
| ------------------------- | ------------------------------------------------------------------------------ |
| Backend                   | Python 3.13, Django 5.2 LTS, Django REST Framework, SimpleJWT                  |
| Database                  | PostgreSQL in Docker                                                           |
| Cache and background jobs | Redis, Celery                                                                  |
| Frontend                  | Vue 3 (Composition API, `<script setup>`), TypeScript, Vite, Vue Router, Pinia |
| Infrastructure            | Docker, Docker Compose, nginx, gunicorn                                        |
| Tests                     | pytest-django, Vitest                                                          |

<br>

## 🗺️ Roadmap

- [x] **Design:** applications, application, new application, accounts
- [ ] **Accounts and ledger:** double-entry bookkeeping, balances from postings, transfers inside `transaction.atomic` with row locking, idempotency keys
- [ ] **Loan applications:** status workflow, roles, maker-checker, audit log, payment schedule calculated on the server with `Decimal`
- [ ] **Background jobs:** monthly payment accrual with Celery beat, notifications, caching
- [ ] **UI:** Vue interface for applications and accounts, based on roles
- [ ] **Ready to run:** tests, `docker compose up`, deployment
- [ ] **Optional:** a GraphQL API for reads (Strawberry), next to REST
- [ ] **Later:** notifications and scoring as separate services with RabbitMQ, an outbox and a gateway

<br>

## 🚀 Getting started

Requirements: Node.js 22.

```bash
git clone https://github.com/er-Bilim/loan-desk.git
cd loan-desk/frontend
npm install
npm run dev
```

Backend instructions will be added when the backend is started.

<br>

## 🗂️ Project structure

```
loan-desk/
├── backend/    Django + DRF API
├── frontend/   Vue app
└── docs/       logo and design notes
```

<br>

---

<div align="center">

Bilim Erkinbekov · [@er-Bilim](https://github.com/er-Bilim)

</div>
