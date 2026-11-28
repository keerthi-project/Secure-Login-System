# Secure Login System (Mini Project)

A beginner-friendly secure login web app built with Python Flask, SQLite, bcrypt password hashing, CSRF protection, and session-based authentication.

## Features
- User registration and login
- Passwords stored as bcrypt hashes (never stored in plain text)
- Input validation for username and password
- Parameterized SQL queries to prevent SQL injection
- Flask session login and logout
- Session cookie configured as HTTP-only and SameSite=Lax
- CSRF protection for POST forms
- Protected dashboard

## Requirements
- Python 3.10+
- pip

## Run on Windows
Open Command Prompt in this project folder:

```bat
py -m venv venv
venv\\Scripts\\activate
python -m pip install -r requirements.txt
```

Set a secret key for the session (keep it private):

```bat
set SECRET_KEY=replace-with-a-long-random-secret
```

Initialize the database and start the app:

```bat
python app.py
```

Open http://127.0.0.1:5000 in your browser. Register, log in, view the dashboard, then log out.

The `users.db` file is created automatically and is excluded from Git.

## Security notes
- This is a learning/demo project, not a production-ready authentication service.
- Use HTTPS in deployment and set `HTTPS_ENABLED=1` so session cookies use the Secure flag.
- Replace the development secret key with a strong random secret stored in environment variables.
- For production, add rate limiting, password reset, email verification, monitoring, and secure deployment configuration.
- 2FA is optional and not implemented in this version.
- Run only on your own computer or an environment you are authorized to test.

## Project structure
```
secure-login-system/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── register.html
│   ├── login.html
│   ├── dashboard.html
│   └── error.html
└── static/
    └── style.css
```

## GitHub upload
Create a new GitHub repository named `Secure-Login-System`, then run:

```bat
git init
git add .
git commit -m "Build secure login system with bcrypt and Flask"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/Secure-Login-System.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.
