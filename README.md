# 🎵 MelodyVerse – Azure Music Store Application

![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

## 📌 Project Overview

MelodyVerse is a cloud-based music application successfully deployed on Microsoft Azure using Azure App Service, Azure Database for MySQL Flexible Server, and GitHub Actions CI/CD.

This project demonstrates hands-on experience in full-stack application deployment, cloud infrastructure configuration, managed database integration, email authentication, application monitoring, troubleshooting, and automated deployment.

The application was adapted from an existing web application and customized with a modern, responsive, cinematic music discovery interface.

## 🎧 Application Homepage

![MelodyVerse Homepage](screenshots/01-homepage.png)

## 🚀 Deployment Status

**Successfully Deployed & Completed**

MelodyVerse was successfully deployed and demonstrated on Microsoft Azure.

Following project completion, the Azure resources were decommissioned. Therefore, the live application is currently unavailable.

The source code, application screenshots, cloud architecture, implementation steps, and CI/CD workflow are preserved in this repository to demonstrate the completed project.

## ✨ Application Features

- Modern and responsive music discovery interface
- Premium dark-themed user interface
- Cinematic homepage with automatic image carousel
- Smooth image transitions and hover animations
- Telugu, Hindi, English, Tamil, and Malayalam music collections
- Music search and language filters
- Music player interface with playback controls
- Favourites and recently played interface
- User registration and login
- Email-based OTP verification configuration
- MySQL database integration
- REST API communication
- Automated cloud deployment using GitHub Actions

The music player interface demonstrates playback controls and music discovery. Full licensed audio streaming was not part of the verified deployment.

## ☁️ Azure Services Used

| Azure Service | Purpose |
|---|---|
| Azure Resource Group | Centralized cloud resource management |
| Azure App Service | Frontend and backend application hosting |
| Azure App Service Plan | Application compute environment |
| Azure Database for MySQL Flexible Server | Managed relational database |
| Azure App Service Environment Variables | Application configuration and credential management |
| Azure Deployment Center | GitHub integration and continuous deployment |
| Azure Log Stream | Application monitoring and troubleshooting |

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python 3.12, Flask, Gunicorn |
| Database | MySQL, PyMySQL, SQL |
| Authentication | Flask-Mail, Gmail SMTP, Email OTP |
| Cloud Platform | Microsoft Azure |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Monitoring | Azure Log Stream |
| Security | HTTPS, TLS, Password Hashing, Environment Variables |

## 🏗️ Application Architecture

The project followed a logical three-tier architecture:

- Presentation Tier – HTML, CSS, and JavaScript
- Application Tier – Python Flask and Gunicorn
- Database Tier – Azure Database for MySQL Flexible Server

The frontend and backend were hosted together on Azure App Service, while the database was hosted separately using Azure's managed MySQL service.

```mermaid
flowchart TD
    U["User / Web Browser"]
    U -->|HTTPS| F

    subgraph AZ["Microsoft Azure"]
        subgraph RG["Azure Resource Group"]
            subgraph AS["Azure App Service - Linux"]
                F["Frontend - HTML, CSS, JavaScript"]
                B["Backend - Python Flask and Gunicorn"]
                F -->|REST API| B
            end

            DB["Azure Database for MySQL Flexible Server"]
            ENV["App Service Environment Variables"]
            LOG["Azure Log Stream"]

            B -->|TLS Connection| DB
            ENV --> B
            B --> LOG
        end
    end

    B -->|SMTP over TLS| M["Gmail SMTP"]
    M -->|Email OTP| U
```

## 🔄 CI/CD Workflow

GitHub Actions was configured to automate the application build and deployment process whenever changes were pushed to the main branch.

```mermaid
flowchart TD
    A["Developer"]
    A --> B["Local Code Changes"]
    B --> C["Git Add and Commit"]
    C --> D["Git Push to Main Branch"]
    D --> E["GitHub Repository"]
    E --> F["GitHub Actions Trigger"]

    subgraph BUILD["Continuous Integration"]
        F --> G["Build Job"]
        G --> H["Checkout Source Code"]
        H --> I["Set Up Python 3.12"]
        I --> J["Install Dependencies"]
        J --> K["Package Application"]
        K --> L["Upload Build Artifact"]
    end

    subgraph DEPLOY["Continuous Deployment"]
        L --> M["Deploy Job"]
        M --> N["Download Build Artifact"]
        N --> O["Azure App Service Deployment"]
        O --> P["Gunicorn Starts Flask Application"]
        P --> Q["Deployed MelodyVerse Application"]
    end
```

### CI/CD Pipeline Implementation

- Connected Azure App Service with GitHub using Azure Deployment Center.
- Configured automatic workflow execution on the main branch.
- Configured Python runtime and dependency installation.
- Implemented separate build and deployment jobs.
- Configured artifact upload and download.
- Used GitHub Secrets for deployment authentication.
- Verified successful application deployment.

**Workflow File:**

`.github/workflows/main_vyshnavi-music-store.yml`

**Workflow History:**

[View GitHub Actions](https://github.com/Vyshnavi132005/azure-melody-verse-application/actions)

The workflow is retained as documentation of the completed deployment. Azure hosting is no longer active.

## 📂 Project Structure

```text
azure-melody-verse-application/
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
│   ├── 01-homepage.png
│   ├── 02-carousel.png
│   ├── 03-music-collection.png
│   ├── 04-language-filter.png
│   ├── 05-music-player.png
│   ├── 06-signup.png
│   ├── 07-otp-verification.png
│   ├── 08-login.png
│   ├── 09-favourites.png
│   ├── 10-resource-group.png
│   ├── 11-app-service.png
│   ├── 12-mysql-server.png
│   ├── 13-mysql-database.png
│   ├── 14-environment-variables.png
│   ├── 15-backend-api.png
│   ├── 16-application-logs.png
│   ├── 17-github-repository.png
│   ├── 18-github-actions.png
│   ├── 19-cicd-pipeline.png
│   └── 20-deployment-center.png
│
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Step-by-Step Implementation

### Step 1: Application Preparation

- Prepared the frontend using HTML, CSS, and JavaScript.
- Customized the homepage with MelodyVerse branding.
- Designed a modern dark-themed music interface.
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

Repository:

https://github.com/Vyshnavi132005/azure-melody-verse-application

### Step 3: Azure Resource Group Creation

Created an Azure Resource Group to organize and manage application resources.

| Configuration | Value |
|---|---|
| Resource Group | cloud |
| Region | South Central India |
| Cloud Provider | Microsoft Azure |

![Azure Resource Group](screenshots/10-resource-group.png)

### Step 4: Azure MySQL Flexible Server Configuration

- Created Azure Database for MySQL Flexible Server.
- Configured database networking and firewall rules.
- Configured TLS-based database connectivity.
- Created the `music_store` database.
- Connected to MySQL using the command-line client.
- Imported the application database schema.

```bash
mysql -h YOUR_MYSQL_HOST -u YOUR_DB_USER -p --ssl-mode=REQUIRED music_store < backend/test.sql
```

The database schema included the following tables:

- users
- pending_signups
- cart_items
- orders
- order_items
- payments
- recharges
- service_activity

These tables were retained from the adapted application backend.

![Azure MySQL Flexible Server](screenshots/12-mysql-server.png)

![MySQL Database](screenshots/13-mysql-database.png)

### Step 5: Azure App Service Creation

Created Azure App Service to host the frontend and backend application.

| Configuration | Value |
|---|---|
| App Service Name | vyshnavi-music-store |
| Operating System | Linux |
| Runtime Stack | Python 3.12 |
| Region | South Central India |
| App Service Pricing Tier | Free F1 |
| Application Server | Gunicorn |

![Azure App Service](screenshots/11-app-service.png)

### Step 6: Application Startup Configuration

Configured the Gunicorn startup command in Azure App Service.

```bash
gunicorn --bind=0.0.0.0:8000 --timeout 600 --chdir backend app:app
```

Configured Flask routes to serve:

- Frontend homepage
- Static application files
- Backend REST API endpoints
- Application health endpoint

### Step 7: Environment Variables Configuration

Configured application credentials and settings using Azure App Service environment variables.

| Environment Variable | Description |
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
| MAIL_DEFAULT_SENDER | Default email sender |
| MAIL_USE_TLS | SMTP TLS configuration |
| SCM_DO_BUILD_DURING_DEPLOYMENT | Deployment build configuration |

Sensitive configuration values are not included in this documentation.

![Environment Variables](screenshots/14-environment-variables.png)

### Step 8: GitHub Actions Configuration

- Opened Azure Deployment Center.
- Selected GitHub as the deployment source.
- Connected the application repository.
- Selected the main branch.
- Configured the GitHub Actions workflow.
- Added the root-level `requirements.txt` file.
- Configured automated build and deployment jobs.
- Verified successful workflow execution.

![Azure Deployment Center](screenshots/20-deployment-center.png)

![GitHub Actions](screenshots/18-github-actions.png)

![CI/CD Pipeline](screenshots/19-cicd-pipeline.png)

### Step 9: Email OTP Configuration

- Enabled two-step verification for the email account.
- Generated a Gmail App Password.
- Configured Gmail SMTP environment variables.
- Configured the default email sender.
- Addressed the missing email sender error.
- Applied configuration changes and restarted the application.

### Step 10: Application Monitoring and Verification

- Verified successful GitHub Actions execution.
- Verified Azure App Service runtime status.
- Accessed the deployed application using the Azure default domain.
- Verified the Flask backend health endpoint.
- Monitored application startup using Azure Log Stream.
- Investigated application errors and configured resolutions.

![Backend API Health Check](screenshots/15-backend-api.png)

![Azure Application Logs](screenshots/16-application-logs.png)

### Step 11: Project Completion

- Completed application deployment on Microsoft Azure.
- Captured application and cloud infrastructure screenshots.
- Documented the architecture and CI/CD workflow.
- Preserved application source code in GitHub.
- Decommissioned Azure resources following project completion.

## 🔐 Security Implementation

- Environment-based credential management
- HTTPS application access
- TLS-enabled MySQL connectivity
- Password hashing
- Email-based OTP authentication configuration
- CORS origin filtering
- GitHub Secrets for deployment authentication
- Sensitive environment files excluded using `.gitignore`

This project was implemented for hands-on cloud deployment and DevOps learning. It was not assessed as a production-ready security implementation.

## 🔍 Troubleshooting and Resolutions

| Issue | Resolution |
|---|---|
| GitHub Actions build failure | Added requirements.txt at the repository root |
| Homepage returned HTTP 404 | Configured Flask frontend routing |
| Database connectivity configuration | Configured firewall access, TLS, and environment variables |
| Signup returned an error | Investigated errors using Azure Log Stream |
| Missing email sender | Configured Gmail SMTP environment variables |
| Frontend design changes | Updated HTML and redeployed using GitHub Actions |
| Git push rejected | Synchronized local and remote branches |
| Repository renamed | Updated the Git remote URL |

## 📸 Application Screenshots

### 1. MelodyVerse Homepage

![Homepage](screenshots/01-homepage.png)

### 2. Cinematic Image Carousel

![Carousel](screenshots/02-carousel.png)

### 3. Music Collections

![Music Collections](screenshots/03-music-collection.png)

### 4. Language Filter

![Language Filter](screenshots/04-language-filter.png)

### 5. Music Player Interface

![Music Player](screenshots/05-music-player.png)

### 6. User Registration

![Signup](screenshots/06-signup.png)

### 7. Email OTP Verification Interface

![OTP Verification](screenshots/07-otp-verification.png)

### 8. User Login

![Login](screenshots/08-login.png)

### 9. Favourites

![Favourites](screenshots/09-favourites.png)

## 📸 Azure Infrastructure and DevOps Screenshots

### Azure Resource Group

![Resource Group](screenshots/10-resource-group.png)

### Azure App Service

![App Service](screenshots/11-app-service.png)

### Azure Database for MySQL Flexible Server

![MySQL Server](screenshots/12-mysql-server.png)

### MySQL Database

![Database](screenshots/13-mysql-database.png)

### Application Environment Variables

![Environment Variables](screenshots/14-environment-variables.png)

### Backend API Health Check

![Backend API](screenshots/15-backend-api.png)

### Application Monitoring and Logs

![Application Logs](screenshots/16-application-logs.png)

### GitHub Repository

![GitHub Repository](screenshots/17-github-repository.png)

### GitHub Actions

![GitHub Actions](screenshots/18-github-actions.png)

### Successful CI/CD Pipeline

![CI/CD Pipeline](screenshots/19-cicd-pipeline.png)

### Azure Deployment Center

![Deployment Center](screenshots/20-deployment-center.png)

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Microsoft Azure cloud infrastructure
- Full-stack cloud application deployment
- Azure App Service configuration
- Platform as a Service (PaaS)
- Managed MySQL database integration
- Python Flask application hosting
- Gunicorn application server configuration
- Git and GitHub version control
- GitHub Actions CI/CD automation
- Environment-based credential management
- SMTP email authentication configuration
- Cloud networking and firewall configuration
- Application monitoring and troubleshooting
- Cloud resource lifecycle management

## ✅ Project Status

**Successfully Deployed & Completed**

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
- [x] Cloud resource decommissioning

The Azure deployment has been completed and the cloud resources are no longer active. This repository serves as a portfolio of the completed cloud and DevOps implementation.

## 👩‍💻 Author

**SRIKAKULAM VYSHNAVI**

Cloud & DevOps Enthusiast

Azure project adaptation, frontend customization, cloud infrastructure configuration, database integration, and CI/CD implementation.

- GitHub: [Vyshnavi132005](https://github.com/Vyshnavi132005)
- LinkedIn: [Vyshnavi Srikakulam](https://www.linkedin.com/in/vyshnavi-srikakulam/)

---

⭐ A hands-on Microsoft Azure Cloud and DevOps project demonstrating full-stack application deployment, managed database integration, and CI/CD automation.
