# AI Infra Patterns

Infrastructure patterns for deploying Hub prototypes from local Docker to GCP.

## Purpose
This repo contains the infrastructure patterns and tooling used to deploy
prototypes built in ai-foundry from local development to GCP production.

## Structure
ai-infra-patterns/
├── docker/         # Local container setup and management
├── pulumi/         # GCP deployment using Pulumi IaC
├── terraform/      # GCP deployment using Terraform IaC
└── README.md       # This file

## Local Development Workflow
1. Build prototype in ai-foundry
2. Containerize with Docker locally
3. Verify everything works in container
4. Deploy to GCP using Pulumi or Terraform

## Tech Stack
- Docker — local containerization
- Pulumi — infrastructure as code
- Terraform — infrastructure as code
- GCP — Google Cloud Platform
  - Cloud Run — containerized app deployment
  - Cloud Storage — static asset storage
  - Cloud Build — CI/CD pipeline

## Philosophy
Infrastructure should be code.
Every deployment should be reproducible, version controlled, and automated.
No manual clicking in the GCP console.

## Connection To The Hub
- Prototypes come from ai-foundry
- Operator skills and context live in ai-operator-toolkit
- This repo handles everything after the code is written and tested

## Status
In Progress — patterns being added as prototypes are deployed