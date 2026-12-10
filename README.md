
# MoneyWise

A personal finance management platform for tracking income, expenses, financial goals, and cash flow through interactive dashboards.

## Overview

MoneyWise is a web application designed to simplify personal financial management.

The platform allows users to register financial transactions, monitor their balance, analyze spending patterns, and track financial goals through a personalized dashboard.

The project combines full-stack web development, secure authentication, relational databases, interactive data visualization, automated testing, and containerized deployment.

## Features

### Authentication and User Management

- User registration and login.
- JWT-based authentication through headers or cookies.
- Personalized user profiles.
- Profile avatars and date of birth.
- User-specific financial data filtering.

### Financial Transactions

- Create, read, update, and delete transactions.
- Income and expense tracking.
- Recurring transactions, from daily to yearly intervals.
- Dynamic financial calculations without page reloads.
- Transaction filtering by authenticated user.

### Dashboard and Analytics

- Monthly overview of income, expenses, and balance.
- Interactive financial charts.
- Historical analysis across 1, 3, 6, and 12-month periods.
- Daily, weekly, monthly, and yearly financial trends.
- Configurable financial goals and alerts.

### Custom Categories

- Create personalized transaction categories.
- Edit and delete existing categories.
- Organize income and expenses according to individual preferences.

## Tech Stack

| Component | Technology |
| --- | --- |
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript, Jinja2 |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Database driver | psycopg2 |
| Authentication | Flask-JWT-Extended |
| Data visualization | Plotly.py |
| End-to-end testing | Playwright |
| Interface design | Figma |
| Containerization | Docker, Docker Compose |
| Reverse proxy | Nginx |
| Deployment | Hostinger VPS |
| HTTPS | Let's Encrypt |

The repository also contains TypeScript, Shell, and Mako files.

## Architecture

MoneyWise uses a Flask-based web application with server-rendered templates, a PostgreSQL database, and interactive frontend components.

```mermaid
flowchart TD
    U[User] --> N[Nginx]
    N --> F[Flask Application]
    F --> A[JWT Authentication]
    F --> T[Jinja2 Templates]
    F --> S[SQLAlchemy]
    F --> P[Plotly]
    S <--> D[(PostgreSQL)]
    T --> B[Interactive Dashboard]
    P --> B
```

The containerized deployment consists of three main components:

| Service | Responsibility |
| --- | --- |
| Application | Backend logic, authentication, templates, and financial operations |
| PostgreSQL | Persistent financial and user data storage |
| Nginx | Reverse proxy and incoming request management |

## Getting Started

### Prerequisites

For local execution:

- Git
- Python 3
- PostgreSQL
- pip

For containerized execution:

- Docker
- Docker Compose

### Installation

Clone the repository:

```bash
git clone https://github.com/thmsVDC/moneywise.git
cd moneywise
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on Linux and macOS:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### Environment Configuration

Create a `.env` file in the project root:

```ini
FLASK_APP=app
FLASK_ENV=development
DATABASE_URL=postgresql://user:password@localhost:5432/moneywise
JWT_SECRET_KEY=replace-with-a-secure-secret
```

Replace the example database credentials and JWT secret with your own values.

| Variable | Description |
| --- | --- |
| `FLASK_APP` | Flask application entry point |
| `FLASK_ENV` | Application environment |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET_KEY` | Secret used to sign JWT tokens |

Environment files containing credentials should never be committed to version control.

Ensure that PostgreSQL is running and the configured database exists before applying migrations.

### Database Migrations

Apply the database migrations:

```bash
flask db upgrade
```

### Run the Application

Start the Flask development server:

```bash
flask run
```

Access the application at:

http://localhost:5000

## Docker Deployment

The project supports containerized execution using Docker Compose.

Build and start the services:

```bash
docker-compose up --build
```

To run the services in the background:

```bash
docker-compose up -d --build
```

Stop the services:

```bash
docker-compose down
```

## Financial Dashboard

The financial dashboard provides a consolidated view of the user's financial activity.

Its main components include:

- Total income.
- Total expenses.
- Available balance.
- Historical financial activity.
- Interactive Plotly charts.
- Financial goals and alerts.

Historical charts support the following analysis periods:

| Period | Purpose |
| --- | --- |
| 1 month | Short-term financial monitoring |
| 3 months | Quarterly financial analysis |
| 6 months | Medium-term financial trends |
| 12 months | Annual financial overview |

## Authentication and Security

MoneyWise uses Flask-JWT-Extended to manage JWT-based authentication.

The application supports authentication through HTTP headers or cookies and filters financial transactions according to the authenticated user's identifier.

The deployment also incorporates HTTPS through Let's Encrypt.

Security considerations for production environments include:

- Using strong and unique JWT secrets.
- Protecting database credentials.
- Enforcing HTTPS.
- Reviewing cookie security settings.
- Validating user input.
- Ensuring user-specific authorization for financial operations.

## Testing

MoneyWise includes automated end-to-end tests using Playwright.

The tests cover the main application flows:

| Area | Scope |
| --- | --- |
| Home | Home page functionality |
| Authentication | Registration and login |
| Profile | User profile functionality |
| Transactions | Financial transaction workflows |

These tests help validate application behavior from the user's perspective and reduce regressions during development.

## Project Evolution

MoneyWise was developed incrementally, with each development milestone introducing new functionality and architectural improvements.

### Demo 3 — Backend Integration and Authentication

- JWT-based authentication.
- Dynamic frontend and backend integration.
- Financial transaction management.
- User-specific transaction filtering.

### Demo 4 — User Experience and Testing

- Figma-driven interface development.
- Interactive financial charts using Plotly.py.
- Automated end-to-end testing with Playwright.

### Demo 5 — Containerization and Deployment

- Docker-based application deployment.
- PostgreSQL container integration.
- Nginx reverse proxy.
- Deployment on a Hostinger VPS.
- HTTPS configuration using Let's Encrypt.

## Academic Context

MoneyWise was developed as an academic software engineering project at the National Institute of Telecommunications (Inatel).

The project explores practical software development concepts, including:

- Full-stack web development.
- Relational database integration.
- Authentication and authorization.
- User interface design.
- Automated software testing.
- Data visualization.
- Containerization and deployment.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/new-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "feat: add new feature"
   ```

4. Push the branch:

   ```bash
   git push origin feature/new-feature
   ```

5. Open a pull request.
