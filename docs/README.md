# Documentation

This `docs/` directory documents a personal AWS hands-on deployment of the VProfile
application, performed independently of the original project.

## Attribution

The application source in this repository (Spring MVC / Spring Security / Spring
Data JPA codebase, Vagrant boxes, Ansible playbooks, Jenkinsfile) is the original
[vprofile-project](https://github.com/hkhcoder/vprofile-project) by **hkhcoder**.
None of that application code was authored by me.

Everything under [`docs/aws/`](aws/README.md), [`docs/jenkins/`](jenkins/README.md),
and [`docs/docker/`](docker/README.md) documents **my own** hands-on work —
the infrastructure, configuration, CI/CD pipeline, and containerization
decisions I made on top of this application. It is a separate, additive body
of work layered on top of the original project, not a claim of authorship
over the app itself or its existing `Jenkinsfile`.

## Contents

- [AWS Deployment](aws/README.md) — overview, architecture, and per-service notes
  for my hands-on AWS implementation (EC2, ALB, Auto Scaling, RDS, Route 53, S3,
  CloudFront, CloudWatch, ElastiCache, Amazon MQ, Security Groups, HTTPS).
- [Jenkins CI/CD](jenkins/README.md) — overview, pipeline architecture, and
  per-tool notes for my hands-on Jenkins CI/CD implementation (Jenkins, GitHub,
  GitHub Webhooks, Maven, SonarQube, Nexus, Slack).
- [Docker](docker/README.md) — overview, architecture, and per-container notes
  for my hands-on Docker containerization (custom app/db/web images, Docker
  Compose orchestration, networking, and volumes).
