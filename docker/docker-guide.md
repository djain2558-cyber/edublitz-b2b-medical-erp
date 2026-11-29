# Docker Documentation

## Overview

Docker is used to containerize the backend microservices of the Edublitz B2B Medical ERP application.

## Backend Microservices

The application contains three backend services:

1. User Service
2. Product Service
3. Order Service

## Docker Benefits

- Application containerization
- Consistent runtime environment
- Easy image management
- Simplified deployment

## Amazon ECR

Amazon Elastic Container Registry (ECR) is used to store Docker images.

## Kubernetes Deployment

Docker images stored in ECR are deployed on Amazon EKS.

## Deployment Architecture

Developer → Docker → Amazon ECR → Amazon EKS → Application
