# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web SPA Origin | S3 static website + CloudFront | React 19 static build | CDN edge caching, serverless | dev |
| API Service | AWS App Runner | FastAPI 0.115 on Python container | 1 instance in dev, auto-scale on request volume | dev |
| Database | Amazon RDS for PostgreSQL | PostgreSQL 16 | single small instance in dev | dev |
| Photo Bucket | Amazon S3 | Object storage | managed, durable | dev |
| Photo CDN | Amazon CloudFront | CDN distribution over S3 | global edge locations | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_Web_SPA_Origin["Web SPA Origin<br/>S3 static website + CloudFront"]
  n_API_Service["API Service<br/>AWS App Runner"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL"]
  n_Photo_Bucket["Photo Bucket<br/>Amazon S3"]
  n_Photo_CDN["Photo CDN<br/>Amazon CloudFront"]
  n_Web_SPA_Origin -->|"HTTPS"| n_API_Service
  n_Web_SPA_Origin -->|"HTTPS"| n_Photo_CDN
  n_API_Service -->|"PostgreSQL/TLS"| n_Database
  n_API_Service -->|"HTTPS"| n_Photo_Bucket
  n_Photo_CDN -->|"HTTPS"| n_Photo_Bucket
```
<!-- sdlc:auto:end topology -->
