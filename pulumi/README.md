# Pulumi Patterns

## Purpose
Infrastructure as Code patterns for deploying Hub prototypes to GCP using Pulumi.
Pulumi allows infrastructure to be defined in Python — keeping the whole Hub in one language.

## Why Pulumi
- Infrastructure defined in Python not YAML or HCL
- Version controlled like any other code
- Reproducible and automated deployments
- No manual clicking in the GCP console
- Works natively with GCP services

## Setup
Install Pulumi:
brew install pulumi

Login to Pulumi:
pulumi login

Configure GCP:
pulumi config set gcp:project your-project-id
pulumi config set gcp:region us-central1

## Basic Stack Template
import pulumi
import pulumi_gcp as gcp

# Create a Cloud Run service
service = gcp.cloudrun.Service("my-service",
    location="us-central1",
    template=gcp.cloudrun.ServiceTemplateArgs(
        spec=gcp.cloudrun.ServiceTemplateSpecArgs(
            containers=[gcp.cloudrun.ServiceTemplateSpecContainerArgs(
                image="gcr.io/your-project/your-image:latest",
            )],
        ),
    ),
)

pulumi.export("url", service.statuses[0].url)

## Common Commands
Initialize a new stack:
pulumi new gcp-python

Preview changes:
pulumi preview

Deploy changes:
pulumi up

Destroy infrastructure:
pulumi destroy

Show current stack:
pulumi stack

## Workflow
1. Write infrastructure code in __main__.py
2. Preview changes — pulumi preview
3. Deploy — pulumi up
4. Verify deployment in GCP console
5. Commit infrastructure code to repo

## GCP Services Used
- Cloud Run — containerized app deployment
- Cloud Storage — static asset storage
- Cloud Build — CI/CD pipeline
- Container Registry — Docker image storage

## Status
Template ready — stacks added per prototype as needed