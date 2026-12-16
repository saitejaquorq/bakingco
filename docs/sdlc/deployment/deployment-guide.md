# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web App (SPA) | S3 static hosting + CloudFront | Static React 19 build | CDN edge caching | dev |
| Recipe API | FastAPI container | Python 3.12 / Uvicorn, FastAPI 0.115 | Single small instance for dev | dev |
| Recipe Database | Amazon RDS for PostgreSQL | PostgreSQL 16 | Single instance for dev | dev |
| Photo Storage | Amazon S3 | S3 bucket | Managed, durable object storage | dev |
| CDN | Amazon CloudFront | Global edge network | Auto edge scaling | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_Web_App__SPA_["Web App (SPA)<br/>S3 static hosting + CloudFront"]
  n_Recipe_API["Recipe API<br/>FastAPI container"]
  n_Recipe_Database["Recipe Database<br/>Amazon RDS for PostgreSQL"]
  n_Photo_Storage["Photo Storage<br/>Amazon S3"]
  n_CDN["CDN<br/>Amazon CloudFront"]
  n_Web_App__SPA_ -->|"HTTPS"| n_CDN
  n_CDN -->|"HTTPS"| n_Photo_Storage
  n_Web_App__SPA_ -->|"HTTPS"| n_Recipe_API
  n_Recipe_API -->|"TCP/TLS (PostgreSQL)"| n_Recipe_Database
  n_Recipe_API -->|"HTTPS"| n_Photo_Storage
```
<!-- sdlc:auto:end topology -->
