# AWS Services Documentation

## Overview

The Edublitz B2B Medical ERP application uses multiple AWS services for hosting, container management, networking, and deployment.

## 1. Amazon EC2

EC2 provides virtual server infrastructure used during project setup and management.

## 2. Amazon EKS

Amazon Elastic Kubernetes Service manages the backend microservices.

Cluster Name: MED-PHARM

Region: us-east-1

Namespace: med-erp

## 3. Amazon ECR

Amazon Elastic Container Registry stores Docker images for backend microservices.

## 4. Amazon S3

Amazon S3 hosts the frontend application.

Frontend URL:
https://app.deekshajain.in

## 5. Application Load Balancer

AWS Application Load Balancer handles incoming backend API traffic through Kubernetes Ingress.

## 6. Route 53

Amazon Route 53 manages DNS records for application domains.

## 7. Security

AWS security configurations are used to control access between application components and AWS resources.
