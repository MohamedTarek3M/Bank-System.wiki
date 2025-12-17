# Database Schema

The Bank Management System uses a relational SQLite database. Below is the schema design for the core tables.

## 📊 Entity Relationship Diagram (ERD)

*(Conceptual)*
- `Users` (Customers) can have many `Transactions`.
- `Employees` manage `Users` and `Transactions`.
- `Admins` manage `Employees`.

## 📋 Table Definitions

### 1. `users`
Stores customer account information.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary Key. |
| `username` | TEXT | Unique login username. |
| `email` | TEXT | Unique contact email. |
| `password_hash` | TEXT | Securely hashed password. |
| `balance` | REAL | Current account balance. |
| `account_number` | TEXT | Unique 10-digit account number. |
| `created_at` | DATETIME | Account creation timestamp. |

### 2. `employees`
Stores bank employee credentials.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary Key. |
| `username` | TEXT | Unique login username. |
| `password_hash` | TEXT | Securely hashed password. |
| `role` | TEXT | Job role/title. |
| `created_at` | DATETIME | Creation timestamp. |

### 3. `admins`
Stores system administrator credentials.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary Key. |
| `username` | TEXT | Unique login username. |
| `password_hash` | TEXT | Securely hashed password. |
| `created_at` | DATETIME | Creation timestamp. |

### 4. `transactions`
Records all financial movements.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary Key. |
| `user_id` | INTEGER | Foreign Key linking to `users` (optional for some types). |
| `type` | TEXT | 'deposit', 'withdrawal', 'transfer'. |
| `amount` | REAL | The value of the transaction. |
| `timestamp` | DATETIME | When the transaction occurred. |
| `reference_id` | TEXT | Optional reference (e.g., transfer recipient ID). |
| `description` | TEXT | Human-readable specific details. |

## 💾 Database File
The database is stored locally in the file:
`database/bank_db.db`

It is automatically created by `app.py` if it does not exist.
