# Installation Guide

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Python**: Version 3.7 or higher. [Download Python](https://www.python.org/downloads/)
- **pip**: The Python package manager (usually comes with Python).
- **Git**: (Optional) For cloning the repository. [Download Git](https://git-scm.com/downloads)

> **Note:** No separate database installation is required as the system uses SQLite, which is file-based and included with Python standard libraries.

## Step-by-Step Setup

### 1. Get the Code

Clone the repository using Git or download the ZIP file.

```bash
git clone <repository-url>
cd "Bank System"
```

### 2. Set Up Virtual Environment (Recommended)

It's best practice to use a virtual environment to keep dependencies isolated.

**Windows:**
```bash
python -m venv venv
.\venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

Install the required Python packages listed in `requirements.txt`.

```bash
pip install -r requirements.txt
```

### 4. Initialize the System

Run the application for the first time. This will automatically generate the SQLite database file (`database/bank_db.db`).

```bash
python app.py
```

You should see output indicating the server is running, typically on `http://127.0.0.1:5000`.

### 5. Create Initial Admin Account

To access the admin panel, you need an administrator account. You can create a default one easily.

1.  Open a new terminal window (keep the app running in the first one).
2.  Navigate to the project directory.
3.  Run the setup script:

```bash
python scripts/create_default_admin.py
```

**Default Credentials:**
- **Username:** `admin`
- **Password:** `admin123`

> ⚠️ **IMPORTANT:** Log in immediately and change this password for security.

## Troubleshooting

### "Module not found" Error
If you see errors about missing modules (e.g., `ModuleNotFoundError: No module named 'flask'`), ensure you activated your virtual environment and ran `pip install -r requirements.txt`.

### Database Locked
If you get a "database is locked" error, it means another process or tool (like a DB browser) has the database file open. Close any other programs accessing `database/bank_db.db`.

### Port in Use
If Port 5000 is taken, you can change the port in `app.py`:

```python
if __name__ == "__main__":
    app.run(debug=True, port=5001) # Change to 5001 or another free port
```
