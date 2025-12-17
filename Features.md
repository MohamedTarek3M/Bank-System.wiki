# Features & Architecture

This section delves into the technical features and architectural decisions of the Bank Management System.

## 🎨 UI/UX Features

### Dark Mode & Theming
The application supports a robust implementation of dark mode using CSS variables and local storage persistence.
- **Implementation**: Vanilla CSS variables/custom properties.
- **Persistence**: `localStorage` retains user preference across sessions.
- **Toggle**: A smooth transition toggle in the navbar.

### Interactive Animations
- **Falling Coins**: A custom JavaScript animation on the login and dashboard pages adds a playful, premium feel.
  - *Optimization*: Physics are calculated using Delta Time for frame-rate independence.
  - *Energy Saving*: Animation complexity is reduced (fewer coins, simpler rendering) on low-power devices.

## 🔒 Security Architecture

Security is a top priority in this banking application.

### Authentication & Authorization
- **Password Hashing**: Uses `Werkzeug`'s security helpers (`generate_password_hash`, `check_password_hash`) to ensure plain-text passwords are never stored.
- **Session Management**: Flask-Session with a strict 30-minute lifetime (`PERMANENT_SESSION_LIFETIME`).
- **Role-Based Access Control (RBAC)**: Decorators enforce access rights for Customers, Employees, and Admins.

### Data Protection
- **CSRF Protection**: Standard protection against Cross-Site Request Forgery.
- **Input Validation**: All forms undergo strict server-side validation to prevent malformed data entry.
- **SQL Injection Prevention**: All database interactions use parameterized queries via the ORM or prepared statements.

### Transaction Integrity
- **ACID Compliance**: The SQLite database ensures atomicity. Transfer operations use database transactions to strictly guarantee that money is not lost if a step fails (e.g., deduction succeeds but addition fails).
- **Rollback**: Automatic rollback on error during meaningful transactions.

## 🛠️ Tech Stack Details

- **Backend Framework**: Flask 2.3.2
- **Database**: SQLite (built-in)
- **Frontend**: Bootstrap 5 (Responsive Layout), Custom CSS, Vanilla JS.
- **Templating**: Jinja2
