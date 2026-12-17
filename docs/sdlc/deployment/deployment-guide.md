# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Static Hosting | Amazon S3 + CloudFront | React 19 static build | CDN edge-cached, serverless | dev |
| API Service | AWS (container/app runtime) | FastAPI 0.115 on Python 3.12 (Uvicorn) | Single small instance for dev, horizontally scalable | dev |
| Database | Amazon RDS for PostgreSQL | PostgreSQL 16 | Single instance, vertical scaling | dev |
| Photo Storage | Amazon S3 | S3 bucket | Managed, durable object storage | dev |
| CDN | Amazon CloudFront | Global edge network | Managed edge caching | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_SPA_Static_Hosting["SPA Static Hosting<br/>Amazon S3 + CloudFront"]
  n_API_Service["API Service<br/>AWS (container/app runtime)"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL"]
  n_Photo_Storage["Photo Storage<br/>Amazon S3"]
  n_CDN["CDN<br/>Amazon CloudFront"]
  n_SPA_Static_Hosting -->|"HTTPS"| n_API_Service
  n_API_Service -->|"TCP/TLS (5432)"| n_Database
  n_API_Service -->|"HTTPS (S3 API)"| n_Photo_Storage
  n_CDN -->|"HTTPS"| n_Photo_Storage
  n_CDN -->|"HTTPS"| n_SPA_Static_Hosting
```
<!-- sdlc:auto:end topology -->
