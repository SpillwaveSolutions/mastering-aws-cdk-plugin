---
name: cdk-import
description: Adopt existing AWS resources into CDK stacks safely
parameters:
  - name: resource
    description: Resource type to import (optional)
    required: false
  - name: identifier
    description: Physical ID or ARN (optional)
    required: false
skills:
  - mastering-aws-cdk
---

# CDK Import

Plan and execute a safe cdk import workflow.

## Usage

```
/cdk-import
/cdk-import --resource s3-bucket --identifier my-bucket
```

## What It Does

1. Confirms resource modeling requirements
2. Guides mapping logical IDs to physical IDs
3. Warns about post-import drift and replacement risks
