# FinanceFlow — Personal Finance Dashboard

A full-stack web application for organizing personal finances through a dashboard for accounts, transactions, budgets, investments, and financial summaries.

## Live Demo

[![Live Demo](https://img.shields.io/badge/Live%20Demo-View%20Website-success?style=for-the-badge)](https://webfinanceflow.vercel.app/)

## Features

- **Financial dashboard** — KPI cards, charts, and budget overview
- **Account management** — Create, edit, and track accounts
- **Transaction tracking** — Manage transactions with filtering and category breakdowns
- **Budget management** — Track monthly budgets and category progress
- **Investment portfolio** — Track investments and portfolio performance
- **Financial reports** — Visual summaries and date-range filtering
- **Notifications** — Alerts related to budgets and spending
- **Theme support** — Dark and light appearance
- **Responsive interface** — Layouts for desktop, tablet, and mobile

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Recharts, Lucide React |
| Styling | CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| HTTP Client | Axios |

## Getting Started

### Prerequisites

- Node.js
- npm
- MongoDB (local instance or MongoDB Atlas)

### Installation

Clone the repository and install its dependencies:

```bash
git clone https://github.com/raisarthak/Finance-Flow.git
cd Finance-Flow
npm install
```

Start the application using the scripts configured in the project:

```bash
npm run dev
```

If the project requires environment variables, configure them in the appropriate local `.env` file. Do not commit credentials or secret keys.

## API

The application uses an Express backend for account, transaction, budget, investment, dashboard, and notification data. Refer to the route files in the repository for the current endpoint definitions.

## License

MIT
