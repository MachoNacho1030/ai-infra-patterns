# Terraform Patterns

## Purpose
Infrastructure as Code patterns for deploying Hub prototypes to GCP using Terraform.
Terraform is the industry standard for IaC and is widely used in production environments.

## Why Terraform
- Industry standard IaC tool
- Declarative syntax — describe what you want not how to get it
- Huge ecosystem of providers and modules
- Version controlled and reproducible
- Works natively with GCP services

## Setup
Install Terraform via Homebrew:
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

Verify installation:
terraform --version

Configure GCP credentials:
gcloud auth application-default login

## Basic Configuration Template
main.tf:
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
}

resource "google_cloud_run_service" "default" {
  name     = "my-service"
  location = var.region

  template {
    spec {
      containers {
        image = "gcr.io/${var.project_id}/my-image:latest"
      }
    }
  }
}

variables.tf:
variable "project_id" {
  description = "GCP Project ID"
  type        = string
}

variable "region" {
  description = "GCP Region"
  default     = "us-central1"
}

## Common Commands
Initialize Terraform:
terraform init

Preview changes:
terraform plan

Apply changes:
terraform apply

Destroy infrastructure:
terraform destroy

Show current state:
terraform show

## Workflow
1. Write infrastructure code in main.tf
2. Define variables in variables.tf
3. Preview changes — terraform plan
4. Apply changes — terraform apply
5. Verify deployment in GCP console
6. Commit infrastructure code to repo

## Pulumi vs Terraform
Use Pulumi when:
- You want to write infrastructure in Python
- You want tight integration with the rest of the Hub codebase
- You prefer programming languages over DSLs

Use Terraform when:
- You need industry standard tooling
- You are working with a team that knows Terraform
- You need a large ecosystem of existing modules

## GCP Services Used
- Cloud Run — containerized app deployment
- Cloud Storage — static asset storage
- Cloud Build — CI/CD pipeline
- Container Registry — Docker image storage

## Status
Template ready — configurations added per prototype as needed