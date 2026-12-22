# Azure Music Store Application

A cloud-based Music Store application adapted from an existing web application for deployment on Microsoft Azure using a three-tier architecture.

## Project Overview

This project demonstrates frontend hosting, backend application deployment, database integration and secure cloud configuration using Azure services.

## Azure Services

- Azure Resource Group
- Azure Static Web Apps
- Azure App Service
- Azure Database for MySQL Flexible Server

## Technologies Used

- HTML, CSS and JavaScript
- Python Flask
- MySQL
- Gunicorn
- Git and GitHub
- Microsoft Azure

## Planned Architecture

```text
User
  |
Azure Static Web Apps
  |
Azure App Service (Flask API)
  |
Azure Database for MySQL
```

## Application Features

- Music player interface
- Music search and playback
- User registration and login
- Email-based OTP verification
- Database integration
- REST API communication

## Project Structure

```text
azure-music-store-application/
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── test.sql
│   └── .env.example
├── frontend/
├── .gitignore
└── README.md
```

## Security Configuration

- Environment-based credential management
- MySQL TLS configuration
- CORS origin filtering
- Sensitive environment files excluded from Git

## Project Status

- [x] Frontend and backend preparation
- [x] MySQL schema preparation
- [x] Environment configuration template
- [ ] Azure resource creation
- [ ] Backend security verification
- [ ] Database deployment
- [ ] Backend deployment
- [ ] Frontend deployment
- [ ] End-to-end application testing

## Author

Vyshnavi Srikakulam — Azure project adaptation and deployment.

GitHub: https://github.com/Vyshnavi132005