---
name: cdk-testing-security
description: Add CDK tests, snapshots, and cdk-nag compliance checks
parameters:
  - name: level
    description: test level (unit, snapshot, integ)
    required: false
  - name: nag
    description: enable cdk-nag checks (true/false)
    required: false
skills:
  - mastering-aws-cdk
---

# CDK Testing and Security

Establish CDK test coverage and compliance checks.

## Usage

```
/cdk-testing-security
/cdk-testing-security --level unit --nag true
```

## What It Does

1. Recommends a test pyramid for the stack
2. Adds assertion and snapshot patterns
3. Wires cdk-nag checks and CI gating
