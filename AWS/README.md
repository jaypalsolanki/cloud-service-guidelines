# AWS naming guidelines

This folder contains **resource naming conventions** and **best practices** for Amazon Web Services, aligned with enterprise goals: **consistency**, **global-name awareness**, and **tag-first governance**.

## Contents

- **[naming-conventions.md](naming-conventions.md)** — Full specification:
  - General principles (segments, environment, region)
  - Service-specific patterns (networking, compute, data, messaging, security, containers)
  - Globally unique and DNS-style names (S3, IAM, CloudFront, and similar)
  - Mandatory and recommended tags
  - CI/CD resource naming (CodePipeline, CodeBuild, ECR)

## Quick start

1. Read **General principles** in [naming-conventions.md](naming-conventions.md).
2. For each service, check **character set, length, and uniqueness** in AWS documentation when in doubt.
3. Implement **mandatory tags** (for example `Environment`, `Application`, `CostCenter`, `Owner`) using AWS Organizations policies or account-level guardrails.

Return to the [project root README](../README.md) for cross-cloud principles and navigation to Azure guidelines.
