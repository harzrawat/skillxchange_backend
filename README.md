# SkillXchange Backend

Welcome to the backend repository for **SkillXchange**, a platform designed for exchanging skills, managing user profiles, matching learners with experts, handling credit transactions, payments, and subscriptions.

## Table of Contents

- [Architecture & Modules](#architecture--modules)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)

---

## Architecture & Modules

The application is built using Flask with a modular blueprint structure. The core modules include:

1. **Auth (`/api/auth`)**: Handles user authentication, registration, login, and token management via JWT.
2. **Users (`/api/users`)**: Manages user profiles, details, and user-specific data.
3. **Skills (`/api/skills`, `/api/skill-requests`)**: Manages user skills offered/wanted and skill exchange requests.
4. **Matching & Sessions (`/api/matches`, `/api/sessions`)**: Facilitates matching between users and managing interactive learning sessions.
5. **Credits (`/api/credits`)**: Manages the internal credit economy for skill exchanges.
6. **Payments (`/api/payments`)**: Integrates payment gateways (e.g., Razorpay) for purchasing credits or services.
7. **Subscriptions (`/api/subscriptions`)**: Handles user subscription tiers and billing.

---

## Project Structure

```text
backend/
├── app.py                # Application factory and blueprint registrations
├── config.py             # Configuration classes
├── extensions.py         # Flask extensions (SQLAlchemy, JWT, Migrate)
├── auth/
├── credits/
├── matching/
├── payments/
├── skills/
├── subscriptions/
└── users/
```

---

## Prerequisites

- Python 3.10+
- PostgreSQL (or another supported relational database)
- pip (Python package manager)

---

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/skillxchange_backend.git
   cd skillxchange_backend
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows use: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## Environment Variables

Create a `.env` file in the root directory and configure the necessary environment variables. Example:

```env
FLASK_APP=backend.app:create_app
FLASK_DEBUG=True
SECRET_KEY=your-super-secret-key
JWT_SECRET_KEY=your-jwt-secret-key
DATABASE_URL=postgresql://username:password@localhost:5432/skillxchange
RAZORPAY_KEY_ID=your-razorpay-key-id
RAZORPAY_KEY_SECRET=your-razorpay-secret
```

---

## Running the Application

To run the development server:

```bash
python -m backend.app
```

Or using Flask CLI:

```bash
export FLASK_APP=backend.app
flask run
```

The server will be available at `http://127.0.0.1:5000`. You can check the health endpoint at `http://127.0.0.1:5000/health`.

---

## API Endpoints

| Endpoint Base | Description |
| :--- | :--- |
| `/health` | Health check endpoint |
| `/api/auth` | Authentication routes |
| `/api/users` | User profile management |
| `/api/skills` | Skills inventory |
| `/api/skill-requests` | Skill exchange requests |
| `/api/matches` | User matching service |
| `/api/sessions` | Exchange session management |
| `/api/credits` | Credit balance and transactions |
| `/api/payments` | Payment processing |
| `/api/subscriptions` | Subscription plans |
