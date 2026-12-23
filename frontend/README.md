# School Library Management System
School Library Management System (SLMS)

1. Project Overview

The School Library Management System (SLMS) is a mobile-friendly and web-based application developed to simplify and improve the management of library activities in a school.

The system allows students to access library resources, search for books, view book details, borrow books, and read available digital books online.

It also provides librarians and administrators with tools to manage books, categories, users, borrowing activities, and other library operations.

The application is developed using Flutter for the frontend and FastAPI for the backend, with an SQLite database for persistent data storage.

2. Project Objectives

The main objectives of the system are to:

- Automate library management activities.
- Make it easier for students to find and access books.
- Reduce manual record keeping.
- Improve the management of borrowing and returning books.
- Provide secure user authentication and role-based access.
- Allow librarians and administrators to manage library resources.
- Support access to digital books through online reading.

3. Technologies Used

Frontend

- Flutter
- Dart
- Material Design
- Flutter Web and Android support

Backend

- Python
- FastAPI
- SQLModel
- RESTful APIs
- JSON Web Tokens (JWT) for authentication
- Password hashing using PBKDF2

Database

- SQLite
- Relational database structure

Development Tools

- Visual Studio Code
- Android Studio / Android SDK
- Git and GitHub
- Postman or FastAPI Swagger UI for API testing

4. System Architecture

The application uses a client-server architecture.

1. The Flutter frontend provides the interface through which users interact with the system.
2. The frontend sends HTTP requests to the FastAPI backend.
3. The backend processes requests, validates information, and communicates with the database.
4. The database stores user accounts, books, categories, borrowing records, and other application information.
5. The backend sends responses to the frontend in JSON format.

Communication flow:

Flutter Frontend → REST API (FastAPI) → SQLite Database

The backend handles authentication, authorization, data processing, and database operations.

5. Main System Features

A. User Authentication

- User registration and login.
- Secure password storage.
- Token-based authentication.
- User profile management.
- Password change functionality.

B. Student Features

- Access the student dashboard.
- Browse available books.
- Search for books.
- View book details and categories.
- Borrow available books.
- View borrowing records.
- Access available digital books for online reading.
- Manage personal profile information.

C. Librarian Features

- Manage library books.
- Add, update, and delete book records.
- Manage book categories.
- Upload book cover images.
- Upload digital PDF books.
- Manage library borrowing activities.

D. Administrator Features

- Access the administrator dashboard.
- Manage users and library accounts.
- Review librarian registration requests.
- Approve or reject librarian requests.
- Manage books and categories.
- Oversee library operations.

E. Digital Book Management

- Store book information in the database.
- Upload book cover images.
- Upload PDF documents.
- Retrieve stored digital books for reading.

F. Borrowing Management

- Record book borrowing activities.
- Track borrowing records.
- Manage book returns.
- Maintain borrowing information in the database.

6. User Roles

The system supports three main user roles:

Role| Responsibilities
Student| Search, browse, borrow, and read available books.
Librarian| Manage books, categories, and library activities.
Administrator| Manage users, approve librarians, and oversee the system.

Account registration:

- Students can register through the public registration page.
- Librarians can submit registration requests.
- Librarian accounts require administrator approval before accessing librarian functions.
- Administrator access is restricted to authorized administrator accounts.

7. Backend Structure

The backend is located in the "backend.app" folder.

Important backend files include:

File| Purpose
"main.py"| Main FastAPI application and API routes.
"models.py"| Database table definitions.
"schemas.py"| Request and response data validation.
"database.py"| Database connection and session management.
"auth.py"| Authentication and authorization.
"file_api.py"| File upload and download API routes.
"file_storage.py"| Handles uploaded file storage.
"communications.py"| Messages and notifications functionality.
"migrations.py"| Database migration support.
"email_service.py"| Email service functionality.

Database Tables

The database uses relational tables, including:

- "users" – stores user account information and roles.
- "librarian_requests" – stores librarian registration requests.
- "categories" – stores book categories.
- "books" – stores book information.
- "borrowings" – stores borrowing records.

The database file is named "liblink.db".

Uploaded files are managed separately through the backend file-storage system.

8. Frontend Structure

The Flutter frontend is located in the "frontend" folder.

Important files include:

File| Purpose
"lib/main.dart"| Main Flutter application entry point.
"library_api.dart"| Handles communication with the backend API.
"backend_auth.dart"| Handles authentication-related operations.
"secure_session.dart"| Manages secure user session information.
"pubspec.yaml"| Flutter project dependencies and configuration.

9. Installation and Setup

Requirements

Before running the project, ensure that you have installed:

- Python
- Flutter SDK
- Dart SDK (included with Flutter)
- Visual Studio Code
- Android SDK (for Android development)
- Git

Step 1: Clone the Repository

Open a terminal and run:

git clone https://github.com/salmahjay776-web/school-library-management-app.git

Move into the project folder:

cd school-library-management-app

Step 2: Set Up the Backend

Open a terminal and navigate to the backend folder:

cd backend.app

Activate the Python virtual environment:

.\venv\Scripts\Activate.ps1

If setting up for the first time, install the backend dependencies using the project's requirements file:

python -m pip install -r requirements.txt

Start the FastAPI server:

python -m uvicorn main:app --reload --host 0.0.0.0 --port 8001

The backend should now be running at:

"http://127.0.0.1:8001"

Step 3: Access the Backend API Documentation

Open a browser and visit:

"http://127.0.0.1:8001/docs"

This opens the FastAPI Swagger documentation, where API endpoints can be viewed and tested.

Step 4: Set Up the Flutter Frontend

Open another terminal and navigate to the frontend folder:

cd frontend

Download Flutter dependencies:

flutter pub get

Step 5: Run the Application on Chrome

To run the web version locally:

flutter run -d chrome --dart-define=LIBRARY_API_BASE_URL=http://127.0.0.1:8001

Step 6: Run the Application on an Android Phone

Connect an Android phone with USB debugging enabled, or use an available wireless debugging connection.

Check connected devices:

flutter devices

Run the application:

flutter run -d YOUR_DEVICE_ID --dart-define=LIBRARY_API_BASE_URL=http://YOUR_COMPUTER_IP:8001

Replace "YOUR_DEVICE_ID" with the connected device ID and "YOUR_COMPUTER_IP" with the computer's Wi-Fi IP address.

For example:

flutter run -d RRCXB05W5JH --dart-define=LIBRARY_API_BASE_URL=http://10.88.95.178:8001

Important: The phone and computer must be connected to the same Wi-Fi network when using a local network address. The backend must also be running.

Step 7: Run the Web Version on a Phone's Chrome Browser

Start the Flutter web server:

flutter run -d web-server --web-hostname 0.0.0.0 --web-port 8080 --dart-define=LIBRARY_API_BASE_URL=http://YOUR_COMPUTER_IP:8001

Then open Chrome on the phone and enter:

"http://YOUR_COMPUTER_IP:8080"

Replace the IP address with the computer's actual Wi-Fi IP address.

10. How to Use the Application

A. Student Guide

1. Open the application.
2. Select the registration option if you do not have an account.
3. Register as a student using the required information.
4. Log in using your registered email and password.
5. Open the student dashboard.
6. Navigate to the books section.
7. Browse or search for books.
8. Select a book to view its details.
9. Borrow an available book where borrowing is enabled.
10. Open the borrowing section to view borrowing records.
11. If a digital PDF is available, use the online reading option to access it.
12. Visit the profile section to manage your account information.

B. Librarian Guide

1. Submit a librarian registration request.
2. Wait for administrator approval.
3. Log in after approval.
4. Open the librarian dashboard.
5. Navigate to the books section.
6. Add new books by entering the required book information.
7. Upload book cover images and PDF documents where available.
8. Create and manage book categories.
9. Update book information when necessary.
10. Delete book records when authorized.
11. Monitor borrowing activities and library records.

C. Administrator Guide

1. Log in using an authorized administrator account.
2. Open the administrator dashboard.
3. View the system overview.
4. Navigate to user management.
5. View registered users.
6. Review pending librarian requests.
7. Approve or reject librarian registration requests.
8. Manage user accounts where authorized.
9. Manage books and categories.
10. Oversee library operations.

11. API Endpoints

The FastAPI backend provides REST API endpoints for the application's operations.

Some of the main endpoint groups include:

Endpoint| Purpose
"/auth/register"| User registration
"/auth/login"| User login
"/auth/me"| Retrieve current authenticated user
"/auth/change-password"| Change account password
"/categories"| Manage book categories
"/books"| Manage book records
"/admin/librarian-requests"| Manage librarian requests
"/users"| User management
"/messages"| Messaging functionality
"/notifications"| Notification functionality

For the complete API documentation, visit:

"http://127.0.0.1:8001/docs"

12. Security and Data Management

The system incorporates security measures to protect user information and application operations.

These include:

- Password hashing instead of storing plain-text passwords.
- JWT-based authentication.
- Role-based access control.
- Protected administrative operations.
- Input validation through backend schemas.
- Persistent SQLite database storage.
- File upload validation and storage restrictions.

The backend controls access to protected resources according to the authenticated user's role and permissions.

13. Future Improvements

Possible future improvements include:

- Deployment to a permanent public hosting platform.
- Online notifications and reminders for due dates.
- Improved reporting and analytics.
- Advanced book search and filtering.
- More detailed borrowing history.
- Additional accessibility improvements.
- Automated database backups.

14. Project Repository

GitHub Repository:

https://github.com/salmahjay776-web/school-library-management-app

15. Conclusion

The School Library Management System provides a digital solution for managing school library activities. By integrating Flutter, FastAPI, and SQLite, the system supports user authentication, book management, borrowing operations, digital book access, and administrative control.

The project demonstrates the application of mobile and web development, REST API integration, database management, authentication, and software engineering principles in developing a practical library management solution.

---

Project: School Library Management System (SLMS)
Frontend: Flutter and Dart
Backend: Python and FastAPI
Database: SQLite
Repository: GitHub


## Run in Chrome

```powershell
flutter pub get
flutter analyze
flutter test
flutter run -d chrome
```

## Owner/Admin login

Start the FastAPI service from `backend.app` before signing in:

```powershell
Set-Location ..\backend.app
.\venv\Scripts\python.exe -m uvicorn main:app --reload --host 127.0.0.1 --port 8001
```

Use the normal email-and-password login form. The backend checks the account's
current role and active status; no Admin account-type selection is needed.
Bootstrap creates the initial Owner/Admin only when the configured email is
not already registered and does not reset an existing Owner/Admin password.
The private `backend.app/.env` file is Git-ignored. Retrieve a temporary
password locally from that file, then change it in the signed-in profile using
the current password.

The Flutter client's default API address is `http://127.0.0.1:8001`. Override it
when launching Flutter with
`--dart-define=LIBRARY_API_BASE_URL=http://host:port` if needed.

Registration accepts Student or Librarian accounts with normal email addresses.
Students can sign in after registration; Librarian accounts remain blocked until
an Owner/Admin approves the existing librarian access request.

Password recovery does not use email verification. Users submit a request from
Forgot Password; an Owner/Admin reviews it and gives the user a one-time reset
token through a trusted channel. The token expires after 30 minutes and can be
used once. SMTP settings are optional for outbound notification emails only;
they are not required for registration, login, or password recovery.

Backend login, role verification, account status checks, and authenticated
password changes are connected. Book, category, borrowing, and user-management
dashboard records remain demo data and are not saved to the backend yet.

The demo supports image selection for profile photos and book covers, plus PDF
selection and online viewing. Selected files are held in frontend memory only;
they are not uploaded to the FastAPI backend or persisted after the demo
session. Connect authenticated upload and storage endpoints before relying on
them in production.
