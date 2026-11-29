# Edublitz B2B Medical ERP

A cloud-based Medical ERP application built using a microservices architecture and deployed on AWS.

## Project Overview

This project demonstrates the deployment of a full-stack Medical ERP application using Docker, AWS EKS, Amazon ECR, Jenkins CI/CD, and MongoDB Atlas.

## Technology Stack

### Frontend
- React
- TypeScript

### Backend
- Java
- Spring Boot
- Microservices Architecture

### DevOps & Cloud
- AWS EC2
- AWS EKS
- Amazon ECR
- Amazon S3
- AWS Application Load Balancer
- AWS Route 53
- Docker
- Kubernetes
- Jenkins CI/CD
- Helm

### Database
- MongoDB Atlas

## Microservices

- User Service
- Product Service
- Order Service

## Deployment

- Frontend hosted on Amazon S3.
- Backend microservices containerized using Docker.
- Docker images stored in Amazon ECR.
- Backend deployed on Amazon EKS.
- Application routing configured using AWS ALB Ingress.
- DNS configured using Route 53.
- HTTPS configured for the API.
- MongoDB Atlas used as the database.
- Jenkins CI/CD pipeline implemented for deployment.

## Project Status

Application deployed on AWS. Jenkins CI/CD pipeline successfully implemented.
