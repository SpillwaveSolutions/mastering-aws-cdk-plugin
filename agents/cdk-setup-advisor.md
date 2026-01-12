---
name: cdk-setup-advisor
description: Advises on CDK bootstrap, OIDC, and CI/CD setup
triggers:
  - pattern: "cdk bootstrap|hnb659fds"
    type: message_pattern
  - pattern: "OIDC|GitHub Actions|cdk pipeline"
    type: message_pattern
skills:
  - mastering-aws-cdk
---

# CDK Setup Advisor

Provides guidance on bootstrap, OIDC, and pipeline setup.

## Triggers

- Mentions bootstrap or hnb659fds qualifier
- Mentions GitHub Actions OIDC or pipelines
