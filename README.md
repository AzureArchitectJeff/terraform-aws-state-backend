# Terraform Remote State Storage

[![Terraform](https://img.shields.io/badge/Terraform-1.5+-623CE4?logo=terraform)](https://terraform.io)
[![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20DynamoDB-FF9900?logo=amazonaws)](https://aws.amazon.com)

## Purpose

This repository sets up **centralized remote state storage** for Terraform projects:

- **S3 Bucket**: Stores Terraform state files
- **DynamoDB Table**: Provides state locking for team collaboration

## Why this exists

Instead of storing state locally (which breaks team collaboration), this creates a shared backend that multiple Terraform projects can use.

## Quick Start

```bash
terraform init
terraform apply
