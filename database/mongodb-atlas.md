# MongoDB Atlas Documentation

## Overview

MongoDB Atlas is used as the cloud database for the Edublitz B2B Medical ERP application.

## Database Connectivity

The backend microservices connect to MongoDB Atlas using environment-based configuration.

## Microservices

- User Service
- Product Service
- Order Service

## Security

- Database credentials are stored securely.
- Sensitive configuration values are managed through Kubernetes Secrets.
- Database credentials must never be committed to GitHub.

## Benefits

- Managed cloud database
- Secure database connectivity
- Scalable database infrastructure
