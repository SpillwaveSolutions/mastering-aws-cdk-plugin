---
name: cdk-service-patterns
description: Suggests CDK service patterns for common AWS integrations
triggers:
  - pattern: "Lambda|DynamoDB|S3|ECS|Fargate|Aurora|MSK|EventBridge"
    type: message_pattern
  - pattern: "pattern|integration|architecture"
    type: keyword
skills:
  - mastering-aws-cdk
---

# CDK Service Patterns

Provides recommended constructs and patterns for AWS services.

## Triggers

- Mentions core AWS services or integrations
- Mentions architecture patterns or integration needs
