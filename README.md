# Attendance Tracker

A full-stack Employee Attendance Portal built with React (TypeScript), Node.js, and PostgreSQL.

## Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/) (v16 or higher recommended)
- [PostgreSQL](https://www.postgresql.org/)

---

## Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Database Configuration:**
   - Create a PostgreSQL database (e.g., `attendance_tracker`).
   - Create a `.env` file in the `backend` directory (if not already present) based on the example below or the existing `.env.example` file.
   - **Update the database credentials** (DB_USER, DB_PASSWORD, DB_NAME, etc.) in the `.env` file to match your PostgreSQL setup.

   **Example `.env` configuration:**
   ```env
   PORT=5000
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=attendance_tracker
   DB_USER=postgres
   DB_PASSWORD=your_secure_password_here
   SESSION_EXPIRY_MINUTES=15
   NODE_ENV=development
   ```

   *Note: If there are other configuration files (like `config/config.json` used by Sequelize), ensure the database credentials there match your local setup as well.*

4. **Run Database Migrations & Seeds:**
   This will create the necessary tables and populate initial data.
   ```bash
   npm run db:migrate
   npm run db:seed
   ```

5. **Start the backend development server:**
   ```bash
   npm run dev
   ```
   The backend should now be running on `http://localhost:5000` (or the port specified in your `.env`).

### Resetting the Database

If you need to clear the database and reset all migrations/seeders, run the following commands in the `backend` directory:

```bash
# 1. Revert all migrations (this drops the tables)
npx sequelize-cli db:migrate:undo:all

# 2. Run all migrations again (recreates the tables)
npx sequelize-cli db:migrate

# 3. Run all seeders (populates your default roles, leave types, and users)
npx sequelize-cli db:seed:all
```

---

## Frontend Setup

1. **Open a new terminal and navigate to the frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment Configuration (Optional):**
   If the frontend requires API URL configuration, create a `.env` file in the `frontend` directory and set the appropriate backend URL (e.g., `VITE_API_URL=http://localhost:5000/api`).

4. **Start the frontend development server:**
   ```bash
   npm run dev
   ```
   The frontend should now be running and accessible via your browser, typically at `http://localhost:5173`.

---

## Running the Full Application

To run the full application locally, you will need two terminal windows open:
1. One running the backend server (`cd backend && npm run dev`)
2. One running the frontend Vite server (`cd frontend && npm run dev`)
