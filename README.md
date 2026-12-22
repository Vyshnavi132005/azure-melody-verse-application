# 🎵 MelodyVerse – Azure Music Store Application

![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## 📌 Project Overview

MelodyVerse is a cloud-based music application deployed on Microsoft Azure using Azure App Service, Azure Database for MySQL Flexible Server and GitHub Actions CI/CD.

The project demonstrates hands-on implementation of full-stack application deployment, cloud infrastructure configuration, managed database integration, email authentication, application monitoring and automated deployment.

The application was adapted from an existing web application and customized with a modern, cinematic music discovery interface.

## 🎧 Application Homepage

![MelodyVerse Homepage](screenshots/01-homepage.png)

## 🌐 Live Application

**Website:** [Launch MelodyVerse](https://vyshnavi-music-store-babmcjdwc8f2dsdy.indiasouthcentral-01.azurewebsites.net/)

**Backend API:** [Check API Health](https://vyshnavi-music-store-babmcjdwc8f2dsdy.indiasouthcentral-01.azurewebsites.net/api)

Application availability depends on the Azure resources remaining active.

## ✨ Application Features

- Modern and responsive music discovery interface
- Premium dark-themed UI
- Cinematic homepage with automatic image carousel
- Smooth image transitions and hover animations
- Telugu, Hindi, English, Tamil and Malayalam music collections
- Music search and language filters
- Music player interface with playback controls
- Favourites and recently played interface
- User registration and login
- Email-based OTP verification
- MySQL database integration
- REST API communication
- Automated cloud deployment using GitHub Actions

Music player controls and movie artwork sections are included in the interface; full licensed audio streaming is not part of the verified deployment.

## ☁️ Azure Services Used

| Azure Service | Purpose |
|---|---|
| Azure Resource Group | Centralized resource management |
| Azure App Service | Frontend and backend application hosting |
| Azure App Service Plan | Application compute environment |
| Azure Database for MySQL Flexible Server | Managed relational database |
| Azure Environment Variables | Application configuration and credential management |
| Azure Deployment Center | GitHub integration and continuous deployment |
| Azure Log Stream | Application monitoring and troubleshooting |

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, Flask, Gunicorn |
| Database | MySQL, PyMySQL, SQL |
| Authentication | Flask-Mail, Gmail SMTP, Email OTP |
| Cloud Platform | Microsoft Azure |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Monitoring | Azure Log Stream |
| Security | HTTPS, TLS, Environment Variables, Password Hashing |

## 🏗️ Architecture Diagram

```mermaid
flowchart TD
    U[User / Web Browser]
    U -->|HTTPS| F

    subgraph Azure["Microsoft Azure"]
        subgraph AS["Azure App Service - Linux"]
            F["Frontend - HTML, CSS, JavaScript"]
            B["Backend - Python Flask and Gunicorn"]
            F -->|REST API| B
        end

        DB["Azure Database for MySQL Flexible Server"]
        B -->|TLS Connection| DB
        ENV["App Service Environment Variables"]
        ENV --> B
        B --> LOG["Azure Log Stream"]
    end

    B -->|SMTP over TLS| M["Gmail SMTP - Email OTP"]
    M -->|Verification Email| U
```

The frontend and backend are hosted together on Azure App Service, while the database runs separately on Azure Database for MySQL Flexible Server.

## 🔄 CI/CD Workflow

GitHub Actions automatically builds and deploys the application whenever changes are pushed to the main branch.

```mermaid
flowchart TD
    A[Developer]
    A --> B[Local Code Changes]
    B --> C[Git Add and Commit]
    C --> D[Git Push to Main Branch]
    D --> E[GitHub Repository]
    E --> F[GitHub Actions Trigger]
    F --> G[Build Job]
    G --> H[Set Up Python 3.12]
    H --> I[Install Dependencies]
    I --> J[Upload Build Artifact]
    J --> K[Deploy Job]
    K --> L[Download Build Artifact]
    L --> M[Azure App Service Deployment]
    M --> N[Gunicorn Starts Flask Application]
    N --> O[Live MelodyVerse Website]
```

### CI/CD Pipeline Implementation

- Connected Azure App Service with GitHub using Deployment Center.
- Configured automatic workflow execution on the main branch.
- Configured Python runtime and dependency installation.
- Implemented separate build and deployment jobs.
- Configured artifact upload and download.
- Used GitHub Secrets for deployment authentication.
- Verified successful application deployment.

**Workflow file:**

`.github/workflows/main_vyshnavi-music-store.yml`

**Workflow runs:** [View GitHub Actions](https://github.com/Vyshnavi132005/azure-music-store-application/actions)

## 📂 Project Structure

```text
azure-music-store-application/
│
├── .github/
│   └── workflows/
│       └── main_vyshnavi-music-store.yml
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── test.sql
│   └── .env.example
│
├── frontend/
│   ├── main/
│   │   ├── index.html
│   │   └── session-watchdog.js
│   ├── googlemusic/
│   └── Other frontend modules
│
├── screenshots/
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Step-by-Step Implementation

### Step 1: Application Preparation

- Prepared the frontend using HTML, CSS and JavaScript.
- Customized the homepage with MelodyVerse branding.
- Added cinematic images and automatic carousel animations.
- Prepared the Flask backend and REST API endpoints.
- Configured the MySQL database schema.
- Prepared Python application dependencies.

### Step 2: GitHub Repository Configuration

- Created a dedicated GitHub repository.
- Initialized Git version control.
- Configured the remote repository.
- Excluded sensitive environment files using `.gitignore`.
- Pushed application source code to the main branch.

### Step 3: Azure Resource Group Creation

Created an Azure Resource Group to organize application resources.

- Resource Group: `cloud`
- Region: South Central India

### Step 4: Azure MySQL Flexible Server Configuration

- Created Azure Database for MySQL Flexible Server.
- Configured database networking and firewall rules.
- Enabled TLS-based database connectivity.
- Created the `music_store` database.
- Connected using the MySQL command-line client.
- Imported the application database schema.

```bash
mysql -h YOUR_MYSQL_HOST -u YOUR_DB_USER -p --ssl-mode=REQUIRED music_store < backend/test.sql
```

### Step 5: Azure App Service Creation

Created an Azure App Service for hosting the frontend and backend.

| Configuration | Value |
|---|---|
| App Service Name | vyshnavi-music-store |
| Operating System | Linux |
| Runtime Stack | Python 3.12 |
| Region | South Central India |
| Pricing Tier | Free F1 |
| Application Server | Gunicorn |

### Step 6: Application Startup Configuration

Configured the Gunicorn startup command in Azure App Service.

```bash
gunicorn --bind=0.0.0.0:8000 --timeout 600 --chdir backend app:app
```

Configured Flask routes to serve the frontend homepage, static files and backend REST APIs.

### Step 7: Environment Variables Configuration

Configured application credentials and settings using Azure App Service environment variables.

| Variable | Description |
|---|---|
| DB_HOST | MySQL server hostname |
| DB_USER | Database username |
| DB_PASSWORD | Database password |
| DB_NAME | Application database name |
| DB_SSL | Database TLS configuration |
| MAIL_SERVER | SMTP server hostname |
| MAIL_PORT | SMTP port |
| MAIL_USERNAME | Email sender account |
| MAIL_PASSWORD | Email application password |
| MAIL_DEFAULT_SENDER | Default email sender setting |
| MAIL_USE_TLS | SMTP TLS setting |
| SCM_DO_BUILD_DURING_DEPLOYMENT | Deployment build configuration |

Sensitive values are excluded from the project documentation.

### Step 8: GitHub Actions Configuration

- Opened Azure Deployment Center.
- Selected GitHub as the deployment source.
- Connected the application repository.
- Selected the main branch.
- Configured the GitHub Actions workflow.
- Added the root-level requirements.txt file.
- Verified successful build and deployment jobs.

### Step 9: Email OTP Configuration

- Enabled two-step verification for the email account.
- Generated a Gmail App Password.
- Configured SMTP environment variables in Azure.
- Resolved the missing email sender error.
- Applied the configuration and restarted the application.

### Step 10: Application Deployment and Verification

- Verified successful GitHub Actions execution.
- Verified Azure App Service runtime status.
- Accessed the deployed application using the Azure default domain.
- Verified the Flask backend health endpoint.
- Configured email-based authentication.
- Monitored application execution using Azure Log Stream.

## 🔐 Security Implementation

- Environment-based credential management
- HTTPS application access
- TLS-enabled MySQL connectivity
- Password hashing
- Email-based OTP verification
- CORS origin filtering
- GitHub Secrets for deployment authentication
- Sensitive environment files excluded using `.gitignore`

This is a cloud deployment learning project, not a production security certification.

## 🔍 Troubleshooting and Resolutions

| Issue | Resolution |
|---|---|
| GitHub Actions build failure | Added requirements.txt at the repository root |
| Homepage returned HTTP 404 | Configured Flask frontend routing |
| Database connectivity configuration | Configured firewall access, TLS and environment variables |
| Signup returned an error | Investigated application logs using Azure Log Stream |
| Missing email sender | Configured Gmail SMTP environment variables |
| Frontend design changes | Updated HTML and redeployed using GitHub Actions |

## 📸 Project Screenshots

### MelodyVerse Homepage

![Homepage](screenshots/01-homepage.png)

### Music Collections

![Music Collections](screenshots/03-music-collection.png)

### Azure Resource Group

![Resource Group](screenshots/10-resource-group.png)

### Azure App Service

![App Service](screenshots/11-app-service.png)

### Azure Database for MySQL

![MySQL Server](screenshots/12-mysql-server.png)

### MySQL Database

![Database](screenshots/13-mysql-database.png)

### Backend API Health Check

![Backend API](screenshots/15-backend-api.png)

### GitHub Actions

![GitHub Actions](screenshots/18-github-actions.png)

### CI/CD Pipeline

![CI/CD Pipeline](screenshots/19-cicd-pipeline.png)

### Azure Deployment Center

![Deployment Center](screenshots/20-deployment-center.png)

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Microsoft Azure cloud infrastructure
- Full-stack application deployment
- Azure App Service configuration
- Managed MySQL database integration
- Python Flask application hosting
- GitHub Actions CI/CD automation
- Environment-based credential management
- SMTP email authentication
- Application monitoring and troubleshooting
- Cloud networking and database connectivity

## ✅ Project Status

**Successfully Deployed on Microsoft Azure**

- [x] Frontend customization
- [x] Backend preparation
- [x] GitHub repository configuration
- [x] Azure resource creation
- [x] MySQL database configuration
- [x] Database schema import
- [x] Azure App Service deployment
- [x] GitHub Actions CI/CD integration
- [x] SMTP configuration
- [x] Backend API health verification
- [x] Application monitoring and troubleshooting

## 👩‍💻 Author

**SRIKAKULAM VYSHNAVI**

Cloud & DevOps Enthusiast

Azure project adaptation, frontend customization, cloud configuration, database integration and CI/CD implementation.

- GitHub: [Vyshnavi132005](https://github.com/Vyshnavi132005)
- LinkedIn: [Vyshnavi Srikakulam](https://www.linkedin.com/in/vyshnavi-srikakulam/)

---

⭐ A hands-on Microsoft Azure Cloud and DevOps project demonstrating full-stack application deployment and CI/CD automation.
