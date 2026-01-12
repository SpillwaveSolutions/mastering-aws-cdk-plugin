---
name: cdk-ci-setup
description: Set up CI/CD for CDK with GitHub Actions OIDC and pipelines
parameters:
  - name: repo
    description: GitHub repo (org/name)
    required: false
  - name: branch
    description: Deployment branch (default: main)
    required: false
skills:
  - mastering-aws-cdk
---

# CDK CI Setup

Configure GitHub Actions OIDC and CDK deployment workflows.

## Usage

```
/cdk-ci-setup
/cdk-ci-setup --repo my-org/my-app --branch main
```

## What It Does

1. Builds an OIDC trust policy and least-privilege role
2. Generates a deploy workflow with synth-once behavior
3. Suggests multi-account or multi-region options
4. Uses the cdk-setup-advisor agent when relevant
