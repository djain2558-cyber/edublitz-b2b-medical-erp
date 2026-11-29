# Kubernetes Documentation

## Overview

Amazon EKS is used to manage and orchestrate the backend microservices of the Medical ERP application.

## Kubernetes Namespace

The application is deployed in the following namespace:

`med-erp`

## Microservices Deployments

The application contains three backend deployments:

1. User Service
2. Product Service
3. Order Service

Each service is configured with two replicas.

## Kubernetes Services

Kubernetes ClusterIP services provide internal communication between microservices.

- user-service
- product-service
- order-service

## Ingress

AWS Application Load Balancer is integrated with Kubernetes Ingress to route external API traffic.

## Health Checks

Application health checks are configured for backend services.

## Benefits

- Container orchestration
- Application scalability
- High availability through replicas
- Service discovery
- Load balancing
