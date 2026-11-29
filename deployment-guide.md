# AWS Deployment Guide

This document describes the deployment of the Edublitz B2B Medical ERP application on AWS.

## 1. AWS Infrastructure

The application uses the following AWS services:

- Amazon EC2
- Amazon EKS
- Amazon ECR
- Amazon S3
- Application Load Balancer
- AWS Route 53

## 2. Frontend Deployment

The frontend application is hosted on Amazon S3.

Frontend URL:
https://app.deekshajain.in

## 3. Backend Deployment

The backend microservices are deployed on Amazon EKS.

Kubernetes namespace:
med-erp

Microservices:
- User Service
- Product Service
- Order Service

## 4. Docker and Amazon ECR

Docker is used to build container images for backend microservices.

Amazon ECR is used to store the container images.

## 5. Kubernetes

Amazon EKS manages the backend microservices.

Kubernetes Deployments and Services manage application workloads and internal communication.

## 6. Ingress and Load Balancing

AWS Application Load Balancer is configured through Kubernetes Ingress.

API URL:
https://api.deekshajain.in

## 7. Database

MongoDB Atlas is used as the application's database.

## 8. CI/CD

Jenkins CI/CD pipeline is implemented successfully for application deployment.

## 9. DNS and HTTPS

AWS Route 53 manages DNS records.

HTTPS is configured for the backend API domain.
