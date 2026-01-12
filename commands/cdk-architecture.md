---
name: cdk-architecture
description: Design or refactor CDK stacks, boundaries, and resource ownership
parameters:
  - name: goal
    description: Architecture goal or constraint (optional)
    required: false
  - name: scope
    description: Scope to focus on (app, stack, or service)
    required: false
skills:
  - mastering-aws-cdk
---

# CDK Architecture

Plan stack boundaries and ownership with CDK best practices.

## Usage

```
/cdk-architecture
/cdk-architecture --goal "split stack to avoid 500 resource limit"
/cdk-architecture --scope stack
```

## What It Does

1. Recommends stack segmentation and ownership
2. Highlights cross-stack reference strategies
3. Proposes guardrails for stateful vs stateless resources
4. Uses the cdk-architecture-assistant agent when relevant
