# 🎵 MelodyVerse – Azure Music Store Application

A cloud-based music application deployed on Microsoft Azure, integrating a modern frontend, Python Flask backend, managed MySQL database, email-based authentication and automated CI/CD using GitHub Actions.

## 📌 Project Overview

MelodyVerse is a cloud-hosted music application adapted from an existing web application and customized with a cinematic, responsive music discovery interface.

This project demonstrates practical implementation of cloud application deployment, managed database integration, environment-based configuration, REST APIs, application monitoring and continuous deployment on Microsoft Azure.

## 🚀 Application Features

- Modern dark-themed music interface
- Cinematic homepage with automatic image carousel
- Telugu, Hindi, English, Tamil and Malayalam music collections
- Music search and language-based filtering
- Music player interface and playback controls
- Favourites and recently played interface
- User registration and login
- Email-based OTP verification
- MySQL database integration
- REST API communication
- Automated application deployment

## ☁️ Azure Services Used

| Azure Service | Purpose |
|---|---|
| Azure Resource Group | Centralized cloud resource management |
| Azure App Service | Hosting the frontend and Flask backend |
| Azure App Service Plan | Providing application compute resources |
| Azure Database for MySQL Flexible Server | Managed relational database |
| Azure App Service Environment Variables | Application and credential configuration |
| Azure Deployment Center | GitHub repository and CI/CD integration |
| Azure Log Stream | Application monitoring and troubleshooting |

## 🛠️ Technologies Used

### Frontend

- HTML5
- CSS3
- JavaScript
- Responsive UI/UX design

### Backend

- Python 3.12
- Flask
- Flask-Mail
- Gunicorn
- PyMySQL
- REST APIs

### Database

- Azure Database for MySQL
- MySQL 8.4
- SQL
- TLS-encrypted database connectivity

### Cloud and DevOps

- Microsoft Azure
- Git
- GitHub
- GitHub Actions
- CI/CD
- Azure Application Monitoring

### Authentication

- Email-based OTP verification
- Gmail SMTP
- Environment-based email configuration
- Password hashing

## 🏗️ Application Architecture

The application follows a logical three-tier architecture, with the frontend and backend hosted together on Azure App Service and the database hosted separately on Azure Database for MySQL.

```
                    User / Web Browser
                            |
                          HTTPS
                            |
                +-----------------------+
                |   Azure App Service   |
                |                       |
                |  Frontend             |
                |  HTML / CSS / JS      |
                |         |             |
                |      REST API         |
                |         |             |
                |  Python Flask         |
                |  Gunicorn             |
                +-----------------------+
                     |             |
                     |             |
              MySQL over TLS     SMTP / TLS
                     |             |
          +----------------+  +-------------+
          | Azure MySQL    |  | Gmail SMTP  |
          | Flexible Server|  | Email OTP   |
          | music_store    |  | Verification|
          +----------------+  +-------------+
```

## 🔄 CI/CD Workflow

GitHub Actions automatically builds and deploys the application to Azure App Service whenever changes are pushed to the main branch.

```
Developer
    |
Local Project Changes
    |
Git Add and Commit
    |
Git Push to Main Branch
    |
GitHub Repository
    |
GitHub Actions Trigger
    |
Build Job
    |
Set Up Python 3.12
    |
Install Dependencies
    |
Package Application
    |
Upload Build Artifact
    |
Deploy Job
    |
Download Build Artifact
    |
Deploy to Azure App Service
    |
Gunicorn Starts Flask Application
    |
Updated Live Website
```

### CI/CD Implementation

- Connected the GitHub repository to Azure Deployment Center.
- Configured GitHub Actions for continuous deployment.
- Configured the workflow to trigger on changes to the main branch.
- Installed Python application dependencies using requirements.txt.
- Configured build and deployment jobs.
- Used GitHub Secrets for deployment authentication.
- Configured Gunicorn as the application startup server.
- Verified successful build and deployment workflow execution.

## 📂 Project Structure

```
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
│   ├── images/
│   └── additional frontend modules/
│
├── screenshots/
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Step-by-Step Project Implementation

### Step 1: Application Preparation

- Adapted an existing web application into a music-themed Azure project.
- Customized the frontend with MelodyVerse branding.
- Implemented a cinematic homepage, image carousel and multilingual music collections.
- Prepared the Python Flask backend.
- Configured frontend-to-backend REST API communication.
- Prepared application dependencies and the MySQL database schema.

### Step 2: GitHub Repository Configuration

- Created a dedicated GitHub repository.
- Initialized the local Git repository.
- Configured the remote repository.
- Excluded sensitive environment files using .gitignore.
- Uploaded the application source code to the main branch.

### Step 3: Azure Resource Group Creation

Created a resource group to organize and manage application resources.

- Resource group: cloud
- Region: South Central India

### Step 4: Azure MySQL Flexible Server Configuration

- Created an Azure Database for MySQL Flexible Server.
- Configured database networking and firewall access.
- Configured TLS-encrypted connectivity.
- Created the music_store database.
- Connected to the database using the MySQL command-line client.
- Imported the database schema.

Database import command:

```bash
mysql -h YOUR_MYSQL_HOST -u YOUR_DB_USER -p --ssl-mode=REQUIRED music_store < backend/test.sql
```

### Step 5: Azure App Service Creation

Created an Azure App Service to host the frontend and backend together.

| Configuration | Value |
|---|---|
| Application | vyshnavi-music-store |
| Operating system | Linux |
| Runtime | Python 3.12 |
| Region | South Central India |
| App Service tier | Free F1 |
| Application server | Gunicorn |

### Step 6: Backend Startup Configuration

Configured the following startup command in Azure App Service:

```bash
gunicorn --bind=0.0.0.0:8000 --timeout 600 --chdir backend app:app
```

Configured Flask routes to serve the frontend homepage, static assets and backend API endpoints.

### Step 7: Environment Variables Configuration

Configured application settings in Azure App Service rather than hardcoding credentials.

| Variable | Purpose |
|---|---|
| DB_HOST | MySQL server hostname |
| DB_USER | Database username |
| DB_PASSWORD | Database password |
| DB_NAME | Application database |
| DB_SSL | Enable database TLS configuration |
| MAIL_SERVER | SMTP server |
| MAIL_PORT | SMTP port |
| MAIL_USERNAME | Email account |
| MAIL_PASSWORD | Email App Password |
| MAIL_DEFAULT_SENDER | Default email sender setting |
| MAIL_USE_TLS | SMTP TLS setting |
| SCM_DO_BUILD_DURING_DEPLOYMENT | Deployment build configuration |

Actual credential values are not included in the repository.

### Step 8: GitHub Actions CI/CD Configuration

- Opened Azure App Service Deployment Center.
- Selected GitHub as the deployment source.
- Selected the application repository and main branch.
- Configured GitHub Actions as the deployment workflow.
- Added requirements.txt at the repository root.
- Verified successful build and deployment jobs.

### Step 9: Email OTP Configuration

- Enabled two-step verification for the email account.
- Generated an application-specific email password.
- Configured SMTP settings in Azure App Service.
- Resolved the missing email sender configuration error.
- Restarted the application after updating environment variables.

### Step 10: Application Monitoring and Troubleshooting

Used Azure Log Stream and GitHub Actions logs to troubleshoot application issues.

Issues addressed during implementation:

| Issue | Resolution |
|---|---|
| Missing root requirements.txt | Added application dependencies at the repository root |
| Homepage returned HTTP 404 | Configured Flask frontend routes |
| Database connectivity configuration | Configured MySQL networking, environment variables and TLS |
| Signup failed due to missing email sender | Configured SMTP environment variables |
| Deployment verification | Verified successful GitHub Actions build and deploy jobs |

### Step 11: Application Deployment Verification

- Verified successful GitHub Actions deployment.
- Verified Azure App Service runtime status.
- Verified the live frontend.
- Verified the Flask API health endpoint.
- Configured email-based registration and OTP functionality.

## 🌐 Live Application

**Website:**

https://vyshnavi-music-store-babmcjdwc8f2dsdy.indiasouthcentral-01.azurewebsites.net/

**Backend API:**

https://vyshnavi-music-store-babmcjdwc8f2dsdy.indiasouthcentral-01.azurewebsites.net/api

Availability depends on the Azure resources remaining active.

## 🔐 Security Configuration

- Environment-based credential management
- Sensitive environment files excluded from Git
- TLS-enabled MySQL connectivity
- HTTPS application access
- CORS origin filtering
- Password hashing
- Email-based OTP verification
- GitHub Secrets for deployment authentication

Further security hardening includes restricting database firewall access, reviewing API authorization and verifying all protected endpoints before production use.

## 📸 Project Screenshots

Application and Azure infrastructure screenshots are maintained in the screenshots directory.

- MelodyVerse homepage
- Music collections
- User authentication
- Azure Resource Group
- Azure App Service
- Azure Database for MySQL
- Backend API health response
- Environment variables with hidden values
- Azure Deployment Center
- GitHub Actions CI/CD pipeline
- Azure application logs

## 📚 Key Learnings

- Deploying full-stack applications on Microsoft Azure
- Configuring managed MySQL databases
- Hosting Python Flask applications using Gunicorn
- Managing cloud application environment variables
- Implementing automated CI/CD with GitHub Actions
- Configuring SMTP-based email authentication
- Troubleshooting application startup and deployment failures
- Monitoring applications using Azure Log Stream
- Understanding cloud application architecture and security

## ✅ Project Status

- [x] Frontend customization
- [x] Backend application preparation
- [x] GitHub repository configuration
- [x] Azure Resource Group creation
- [x] Azure App Service creation
- [x] Azure MySQL Flexible Server creation
- [x] Database schema import
- [x] Application environment configuration
- [x] GitHub Actions CI/CD configuration
- [x] Frontend and backend deployment
- [x] Backend API health verification
- [x] SMTP configuration
- [ ] Complete end-to-end feature testing
- [ ] Authorized movie artwork and audio integration
- [ ] Production security hardening

## 🔮 Future Enhancements

- Azure Key Vault integration
- Infrastructure automation using Terraform
- Azure Application Insights integration
- Custom domain configuration
- Improved API authorization
- Private database connectivity
- Licensed music streaming integration
- Automated application testing

## 👩‍💻 Author

**SRIKAKULAM VYSHNAVI**

Cloud and DevOps Enthusiast

Azure project adaptation, frontend customization, cloud infrastructure configuration, CI/CD implementation and deployment.

- GitHub: https://github.com/Vyshnavi132005
- LinkedIn: https://www.linkedin.com/in/vyshnavi-srikakulam/

---

Built as a hands-on Microsoft Azure Cloud and DevOps learning project.
