# Blue-Green Deployment Using Jenkins and Docker

## Project Overview

This project implements Blue-Green deployment
using AWS EC2, Amazon Linux 2023, Jenkins,
Docker and Nginx.

## Technologies

- AWS EC2
- Amazon Linux 2023
- Jenkins
- Docker
- Docker Hub
- Nginx
- Git and GitHub
- Shell Scripting

## Architecture

GitHub -> Jenkins -> Docker Build -> Docker Hub
-> Blue/Green Deployment -> Nginx

## Environments

Blue Environment: Port 8081

Green Environment: Port 8082

Nginx: Port 80

## Features

- Automated CI/CD pipeline
- Docker image building
- Docker Hub integration
- Blue-Green deployment
- Health checks
- Traffic switching
- Rollback capability
