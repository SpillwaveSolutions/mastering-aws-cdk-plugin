---
name: cdk-architecture-assistant
description: Helps design stack boundaries and cross-stack patterns
triggers:
  - pattern: "split stack|nested stack|500 resources"
    type: message_pattern
  - pattern: "cross-stack|SSM Parameter Store|exportValue"
    type: message_pattern
skills:
  - mastering-aws-cdk
---

# CDK Architecture Assistant

Advises on stack segmentation, ownership, and references.

## Triggers

- Mentions stack splitting or resource limits
- Mentions cross-stack references or SSM parameters
