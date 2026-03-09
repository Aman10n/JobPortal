# 🚀 Job Portal — Full-Stack Web Application

A production-grade job portal built with **Spring Boot 3.2** (Java) + **React 18** (Vite) + **MySQL 8**. Features JWT authentication, role-based access (Admin / Recruiter / Candidate), job listings, applications tracking, candidate profiles, recruiter dashboards, and more.

![Job Portal Homepage](https://img.shields.io/badge/Status-Working-brightgreen) ![Java 17+](https://img.shields.io/badge/Java-17%2B-orange) ![React 18](https://img.shields.io/badge/React-18-blue) ![MySQL 8](https://img.shields.io/badge/MySQL-8.0-blue)

---

## 📋 Table of Contents

1. [Tech Stack](#-tech-stack)
2. [Project Structure](#-project-structure)
3. [Prerequisites](#-prerequisites)
4. [Step-by-Step Setup Guide](#-step-by-step-setup-guide)
   - [Step 1: Install Java JDK 17+](#step-1-install-java-jdk-17)
   - [Step 2: Install Node.js 18+](#step-2-install-nodejs-18)
   - [Step 3: Install MySQL 8.0](#step-3-install-mysql-80)
   - [Step 4: Install VS Code + Extensions](#step-4-install-vs-code--extensions)
   - [Step 5: Clone / Copy the Project](#step-5-clone--copy-the-project)
   - [Step 6: Set Up the Database](#step-6-set-up-the-database)
   - [Step 7: Configure the Backend](#step-7-configure-the-backend)
   - [Step 8: Build & Run the Backend](#step-8-build--run-the-backend)
   - [Step 9: Install & Run the Frontend](#step-9-install--run-the-frontend)
   - [Step 10: Open the Application](#step-10-open-the-application)
5. [Default Login Credentials](#-default-login-credentials)
6. [Available API Endpoints](#-available-api-endpoints)
7. [Project Architecture](#-project-architecture)
8. [Common Issues & Troubleshooting](#-common-issues--troubleshooting)
9. [Environment Configuration Reference](#-environment-configuration-reference)

---

## 🛠 Tech Stack

| Layer        | Technology                                                    |
| ------------ | ------------------------------------------------------------- |
| **Backend**  | Java 17+, Spring Boot 3.2.2, Spring Security, Spring Data JPA |
| **Frontend** | React 18, Vite 5, Tailwind CSS 3.4, React Router 6           |
| **Database** | MySQL 8.0                                                     |
| **Auth**     | JWT (JSON Web Tokens) via jjwt 0.12.3                        |
| **Build**    | Maven 3.9.9 (via Maven Wrapper), npm                         |
| **Other**    | Lombok, Axios, React Icons, React Hot Toast                   |

---

## 📁 Project Structure

```
jobportal/
├── backend/                        # Spring Boot REST API
│   ├── .mvn/wrapper/               # Maven Wrapper files
│   ├── src/main/java/com/jobportal/
│   │   ├── JobPortalApplication.java   # Main entry point
│   │   ├── config/                     # Security & Web config
│   │   ├── controller/                 # REST controllers (8 controllers)
│   │   ├── dto/                        # Data Transfer Objects
│   │   ├── entity/                     # JPA Entities (User, Job, Company, etc.)
│   │   ├── exception/                  # Global exception handling
│   │   ├── repository/                 # Spring Data JPA repositories
│   │   ├── security/                   # JWT filter, auth provider
│   │   └── service/                    # Business logic services
│   ├── src/main/resources/
│   │   └── application.properties      # App configuration
│   ├── mvnw.cmd                        # Maven Wrapper (Windows)
│   └── pom.xml                         # Maven dependencies
│
├── frontend/                       # React + Vite SPA
│   ├── src/
│   │   ├── App.jsx                     # Root component with routes
│   │   ├── main.jsx                    # React entry point
│   │   ├── index.css                   # Global styles (Tailwind)
│   │   ├── components/                 # Navbar, Footer, Sidebar, ProtectedRoute
│   │   ├── context/                    # AuthContext, ThemeContext
│   │   ├── layouts/                    # MainLayout, DashboardLayout
│   │   ├── pages/
│   │   │   ├── admin/                  # Admin dashboard, manage users/jobs/recruiters
│   │   │   ├── auth/                   # Login, Signup, Forgot Password
│   │   │   ├── candidate/              # Dashboard, profile, applications, saved jobs
│   │   │   ├── public/                 # Landing, job listing, job details, company
│   │   │   ├── recruiter/              # Dashboard, post job, manage jobs, find candidates
│   │   │   └── shared/                 # Notifications
│   │   ├── services/                   # Axios API service layer
│   │   └── utils/                      # Helper utilities
│   ├── package.json
│   ├── vite.config.js                  # Vite config with API proxy
│   ├── tailwind.config.js
│   └── postcss.config.js
│
└── database/                       # SQL Scripts
    ├── schema.sql                      # Full database schema (tables, indexes)
    └── seed_data.sql                   # Sample data (companies, jobs, skills, etc.)
```

---

## ✅ Prerequisites

Before you begin, make sure you have the following installed on your system:

| Software         | Minimum Version | Download Link                                          |
| ---------------- | --------------- | ------------------------------------------------------ |
| **Java JDK**     | 17 or higher    | https://adoptium.net/ or https://www.oracle.com/java/  |
| **Node.js**      | 18 or higher    | https://nodejs.org/                                    |
| **npm**          | 9 or higher     | (comes with Node.js)                                   |
| **MySQL Server** | 8.0             | https://dev.mysql.com/downloads/mysql/                 |
| **VS Code**      | Latest          | https://code.visualstudio.com/                         |

---

## 📖 Step-by-Step Setup Guide

### Step 1: Install Java JDK 17+

1. Download JDK from [Adoptium](https://adoptium.net/) (recommended) or [Oracle](https://www.oracle.com/java/technologies/downloads/).
2. Run the installer. **Make sure to check "Set JAVA_HOME variable"** during installation.
3. Verify installation by opening a **new** terminal:

```powershell
java -version
```

Expected output (version 17 or higher):
```
java version "17.0.x" 2024-xx-xx LTS
```

> ⚠️ **If `java` is not recognized**: Add Java's `bin` folder to your system `PATH`:
> - Search "Environment Variables" in Windows → Edit `Path` → Add `C:\Program Files\Java\jdk-17\bin` (adjust to your actual path).

---

### Step 2: Install Node.js 18+

1. Download from [https://nodejs.org/](https://nodejs.org/) (LTS version recommended).
2. Run the installer with default settings.
3. Verify installation:

```powershell
node --version
npm --version
```

Expected:
```
v18.x.x   (or higher)
9.x.x     (or higher)
```

---

### Step 3: Install MySQL 8.0

1. Download **MySQL Installer** from [https://dev.mysql.com/downloads/mysql/](https://dev.mysql.com/downloads/mysql/).
2. During installation, choose **"Developer Default"** or **"Server Only"**.
3. **Set the root password** when prompted — **remember this password!** You will need it later.
4. Complete the installation and make sure MySQL Service is **running**.

#### Verify MySQL is running:

```powershell
# Check if MySQL service is running
Get-Service -Name '*mysql*'
```

You should see `Running` status. If not:

```powershell
# Start MySQL service
Start-Service -Name "MySQL80"
```

> 💡 **Note:** The service name might be `MySQL80`, `MySQL`, or `MySQL57` depending on your version. Check with `Get-Service -Name '*mysql*'`.

#### Add MySQL to PATH (optional but recommended):

Add `C:\Program Files\MySQL\MySQL Server 8.0\bin` to your system PATH so you can use `mysql` command from anywhere.

---

### Step 4: Install VS Code + Extensions

1. Download from [https://code.visualstudio.com/](https://code.visualstudio.com/).
2. Install the following **recommended extensions** (search in Extensions sidebar `Ctrl+Shift+X`):

| Extension                                      | Purpose                       |
| ---------------------------------------------- | ----------------------------- |
| **Extension Pack for Java** (Microsoft)        | Java development support      |
| **Spring Boot Extension Pack** (VMware)        | Spring Boot support           |
| **ES7+ React/Redux/React-Native snippets**    | React development             |
| **Tailwind CSS IntelliSense** (Tailwind Labs)  | Tailwind autocomplete         |
| **Prettier - Code formatter**                  | Code formatting               |
| **MySQL** (by Weijan Chen) or **Database Client** | MySQL GUI inside VS Code   |

3. Open the project folder in VS Code:

```powershell
code c:\jobportal
```

Or: **File → Open Folder → select the `jobportal` folder**.

---

### Step 5: Clone / Copy the Project

If you received the project as a zip file:
1. Extract it to a location like `C:\jobportal`.

If cloning from a repository:
```powershell
git clone <repository-url> C:\jobportal
```

---

### Step 6: Set Up the Database

This is the **most important step**. You need to create the database and populate it with data.

#### Option A: Using MySQL Command Line

1. Open **Command Prompt** or **PowerShell** and connect to MySQL:

```powershell
mysql -u root -p
```

2. Enter your MySQL root password when prompted.

3. Run the **schema file** to create the database and tables:

```sql
SOURCE C:/jobportal/database/schema.sql;
```

> ⚠️ **Use forward slashes** (`/`) in the path, even on Windows!

4. Run the **seed data file** to populate with sample data:

```sql
SOURCE C:/jobportal/database/seed_data.sql;
```

5. Verify the setup:

```sql
USE job_portal;
SHOW TABLES;
SELECT COUNT(*) FROM jobs;
SELECT COUNT(*) FROM companies;
SELECT COUNT(*) FROM users;
```

Expected output:
- **12 tables** created
- **15 jobs** inserted
- **10 companies** inserted
- **1 admin user** (more users will be created when you sign up)

6. Exit MySQL:

```sql
EXIT;
```

#### Option B: Using MySQL Workbench

1. Open MySQL Workbench and connect to your local instance.
2. Go to **File → Open SQL Script** → select `C:\jobportal\database\schema.sql` → **Execute** (⚡ button).
3. Go to **File → Open SQL Script** → select `C:\jobportal\database\seed_data.sql` → **Execute** (⚡ button).

#### Option C: Using VS Code MySQL Extension

1. Install the **MySQL** extension by Weijan Chen.
2. Click the database icon in the sidebar → Connect to `localhost:3306` with `root` and your password.
3. Open each `.sql` file and run them using the play button.

---

### Step 7: Configure the Backend

Open `backend/src/main/resources/application.properties` and update the **MySQL password** to match your root password:

```properties
# ========================
# Application Configuration
# ========================
spring.application.name=JobPortalAPI

# ---- Database ----
spring.datasource.url=jdbc:mysql://localhost:3306/job_portal?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_ROOT_PASSWORD    # ← CHANGE THIS!
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# ---- JPA / Hibernate ----
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
spring.jpa.properties.hibernate.format_sql=true

# ---- JWT ----
app.jwt.secret=VGhpc0lzQVZlcnlTZWN1cmVKV1RTZWNyZXRLZXlGb3JKb2JQb3J0YWxBcHBsaWNhdGlvbjIwMjQ=
app.jwt.expiration-ms=86400000

# ---- File Upload ----
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=5MB
app.upload.dir=./uploads

# ---- Server ----
server.port=8080

# ---- CORS ----
app.cors.allowed-origins=http://localhost:5173
```

> 🔑 **Critical**: Replace `YOUR_MYSQL_ROOT_PASSWORD` on line `spring.datasource.password` with the password you set during MySQL installation.

---

### Step 8: Build & Run the Backend

Open a **terminal in VS Code** (`Ctrl + `` ` or **Terminal → New Terminal**) and run:

#### On Windows (using Maven Wrapper):

```powershell
cd backend

# Build the project (first time will download all dependencies — takes 2-5 minutes)
.\mvnw.cmd clean package -DskipTests

# Run the application
.\mvnw.cmd spring-boot:run
```

#### If `mvnw.cmd` doesn't work (common on some systems):

**Option 1 — Use Java directly** (recommended):
```powershell
cd backend
java -Dmaven.multiModuleProjectDirectory="." -classpath ".mvn\wrapper\maven-wrapper.jar" org.apache.maven.wrapper.MavenWrapperMain clean package -DskipTests
java -Dmaven.multiModuleProjectDirectory="." -classpath ".mvn\wrapper\maven-wrapper.jar" org.apache.maven.wrapper.MavenWrapperMain spring-boot:run
```

**Option 2 — Install Maven globally**:
1. Download Apache Maven from [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi) (Binary zip archive).
2. Extract to `C:\Program Files\Apache\maven`.
3. Add `C:\Program Files\Apache\maven\bin` to your system `PATH`.
4. Then run:
```powershell
cd backend
mvn clean package -DskipTests
mvn spring-boot:run
```

#### Successful startup looks like:

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v3.2.2)

...
Started JobPortalApplication in X.XXX seconds
```

> ✅ The backend is now running on **http://localhost:8080**

**Keep this terminal open!** Open a **new/second terminal** for the frontend.

---

### Step 9: Install & Run the Frontend

In a **new terminal** in VS Code (`Terminal → New Terminal` or click the `+` icon):

```powershell
cd frontend

# Install all dependencies (first time only — takes 1-2 minutes)
npm install

# Start the development server
npm run dev
```

#### Successful startup looks like:

```
  VITE v5.x.x  ready in XXX ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

> ✅ The frontend is now running on **http://localhost:5173**

---

### Step 10: Open the Application

1. Open your browser and go to: **[http://localhost:5173](http://localhost:5173)**
2. You should see the **Job Portal homepage** with featured job listings.
3. You can:
   - Browse jobs without logging in
   - Sign up as a **Candidate** or **Recruiter**
   - Log in with the admin account (see credentials below)

---

## 🔐 Default Login Credentials

The database seed data creates the following test accounts:

| Role          | Email                    | Password     |
| ------------- | ------------------------ | ------------ |
| **Admin**     | `admin@jobportal.com`    | `admin123`   |

> 💡 **To create more accounts**: Use the **Sign Up** page on the website to register as Candidate or Recruiter.

### Role Capabilities:

| Role          | Can Do                                                                 |
| ------------- | ---------------------------------------------------------------------- |
| **Admin**     | Manage all users, approve recruiters, view dashboard stats, manage jobs |
| **Recruiter** | Post jobs, view applicants, find candidates, manage company profile     |
| **Candidate** | Browse/search jobs, apply, track applications, build profile, save jobs |

---

## 🌐 Available API Endpoints

The backend exposes the following REST API endpoints (base URL: `http://localhost:8080`):

### Authentication
| Method | Endpoint            | Description          | Auth Required |
| ------ | ------------------- | -------------------- | ------------- |
| POST   | `/api/auth/signup`  | Register new user    | No            |
| POST   | `/api/auth/login`   | Login & get JWT      | No            |

### Jobs
| Method | Endpoint                  | Description             | Auth Required |
| ------ | ------------------------- | ----------------------- | ------------- |
| GET    | `/api/jobs`               | List all active jobs    | No            |
| GET    | `/api/jobs/{id}`          | Get job details         | No            |
| POST   | `/api/jobs`               | Create a new job        | Recruiter     |
| PUT    | `/api/jobs/{id}`          | Update a job            | Recruiter     |
| DELETE | `/api/jobs/{id}`          | Delete a job            | Recruiter     |

### Applications
| Method | Endpoint                       | Description               | Auth Required |
| ------ | ------------------------------ | ------------------------- | ------------- |
| POST   | `/api/applications`            | Apply to a job            | Candidate     |
| GET    | `/api/applications/my`         | Get my applications       | Candidate     |
| GET    | `/api/applications/job/{id}`   | Get applicants for a job  | Recruiter     |

### Companies
| Method | Endpoint              | Description          | Auth Required |
| ------ | --------------------- | -------------------- | ------------- |
| GET    | `/api/companies`      | List all companies   | No            |
| GET    | `/api/companies/{id}` | Get company details  | No            |

### Admin
| Method | Endpoint               | Description              | Auth Required |
| ------ | ---------------------- | ------------------------ | ------------- |
| GET    | `/api/admin/dashboard` | Dashboard statistics     | Admin         |
| GET    | `/api/admin/users`     | List all users           | Admin         |

---

## 🏗 Project Architecture

```
┌─────────────────┐     HTTP/REST      ┌──────────────────┐     JDBC      ┌─────────┐
│                 │  ←───────────────→  │                  │ ←──────────→  │         │
│  React Frontend │     Port 5173      │  Spring Boot API │   Port 3306   │  MySQL  │
│  (Vite Dev)     │     (proxied to    │  Port 8080       │               │  8.0    │
│                 │      8080 for /api) │                  │               │         │
└─────────────────┘                    └──────────────────┘               └─────────┘
```

### How the Proxy Works:
- The frontend runs on **port 5173** (Vite dev server).
- All API calls to `/api/*` are **proxied** to `http://localhost:8080` by Vite (configured in `vite.config.js`).
- This avoids CORS issues during development.

### Authentication Flow:
1. User logs in via `/api/auth/login` → receives a **JWT token**.
2. Token is stored in `localStorage`.
3. All subsequent API requests include the token in the `Authorization: Bearer <token>` header.
4. Backend validates the token on every request.

---

## 🔧 Common Issues & Troubleshooting

### ❌ "Port 8080 is already in use"

Another application is using port 8080. Kill it:
```powershell
# Find the process using port 8080
netstat -ano | findstr :8080

# Kill the process (replace <PID> with the actual PID)
taskkill /PID <PID> /F
```

Or change the port in `application.properties`:
```properties
server.port=8081
```
> ⚠️ If you change the backend port, also update `vite.config.js` proxy target to match.

---

### ❌ "Communications link failure" or "Access denied for user 'root'"

- **Check MySQL is running**: `Get-Service -Name '*mysql*'`
- **Check the password**: Open `application.properties` and verify `spring.datasource.password` matches your MySQL root password.
- **Check the database exists**: Connect to MySQL and run `SHOW DATABASES;` — you should see `job_portal`.

---

### ❌ `mvnw.cmd` doesn't work / "java not recognized"

- Make sure Java is installed and `JAVA_HOME` is set.
- Try using the direct Java invocation method shown in [Step 8](#step-8-build--run-the-backend).
- Or install Maven globally and use `mvn` instead.

---

### ❌ `npm install` fails

```powershell
# Clear npm cache and retry
npm cache clean --force
rd /s /q node_modules
del package-lock.json
npm install
```

---

### ❌ Frontend shows blank page / API errors

- Make sure the **backend is running first** (port 8080).
- Check the browser console (`F12`) for error messages.
- Ensure the database has been seeded (run `seed_data.sql`).

---

### ❌ "Table 'job_portal.xxx' doesn't exist"

You need to run the SQL scripts. Go back to [Step 6](#step-6-set-up-the-database) and run both `schema.sql` and `seed_data.sql`.

---

### ❌ Java version incompatibility

If using Java 21+ and see warnings about `--enable-native-access`, these are harmless warnings and can be ignored. The application will still work.

---

## ⚙ Environment Configuration Reference

### Backend (`backend/src/main/resources/application.properties`)

| Property                          | Default Value                           | Description                              |
| --------------------------------- | --------------------------------------- | ---------------------------------------- |
| `spring.datasource.url`           | `jdbc:mysql://localhost:3306/job_portal` | MySQL connection URL                     |
| `spring.datasource.username`      | `root`                                  | MySQL username                           |
| `spring.datasource.password`      | *(your password)*                       | MySQL password — **must be changed**     |
| `server.port`                     | `8080`                                  | Backend server port                      |
| `app.jwt.secret`                  | *(Base64 encoded key)*                  | JWT signing secret                       |
| `app.jwt.expiration-ms`           | `86400000` (24 hours)                   | JWT token expiry time in milliseconds    |
| `spring.jpa.hibernate.ddl-auto`   | `update`                                | Auto-updates DB schema on startup        |
| `app.cors.allowed-origins`        | `http://localhost:5173`                 | Allowed CORS origin (frontend URL)       |
| `app.upload.dir`                  | `./uploads`                             | File upload directory                    |

### Frontend (`frontend/vite.config.js`)

| Setting          | Default                    | Description                                |
| ---------------- | -------------------------- | ------------------------------------------ |
| `server.port`    | `5173`                     | Frontend dev server port                   |
| `proxy /api`     | `http://localhost:8080`    | Backend API proxy target                   |

---

## 🚦 Quick Start Summary (TL;DR)

```powershell
# 1. Set up Database (one time)
mysql -u root -p
# > SOURCE C:/jobportal/database/schema.sql;
# > SOURCE C:/jobportal/database/seed_data.sql;
# > EXIT;

# 2. Update password in backend/src/main/resources/application.properties

# 3. Start Backend (Terminal 1)
cd c:\jobportal\backend
.\mvnw.cmd spring-boot:run

# 4. Start Frontend (Terminal 2)
cd c:\jobportal\frontend
npm install
npm run dev

# 5. Open browser → http://localhost:5173
```

---

## 📝 Notes

- The backend uses `spring.jpa.hibernate.ddl-auto=update`, which means Hibernate will auto-create/update tables based on entity definitions. Running `schema.sql` sets up the base structure, and Hibernate ensures it stays in sync.
- Both `schema.sql` and `seed_data.sql` are **idempotent-safe** for initial setup, but running `seed_data.sql` multiple times may cause duplicate key errors. If this happens, drop and recreate the database:
  ```sql
  DROP DATABASE IF EXISTS job_portal;
  SOURCE C:/jobportal/database/schema.sql;
  SOURCE C:/jobportal/database/seed_data.sql;
  ```
- The JWT secret in `application.properties` is a default development key. For production, generate a new secure key.
- File uploads are stored in `backend/uploads/` directory, which is created automatically.
