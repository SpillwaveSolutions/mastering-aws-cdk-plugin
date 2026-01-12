---
name: cdk-troubleshoot
description: Diagnose CDK synth/diff/deploy errors and CloudFormation rollbacks
parameters:
  - name: error
    description: Error message or symptom (optional)
    required: false
  - name: stack
    description: Stack name (optional)
    required: false
skills:
  - mastering-aws-cdk
---

# CDK Troubleshoot

Triage CDK and CloudFormation failures and suggest fixes.

## Usage

```
/cdk-troubleshoot
/cdk-troubleshoot --error "ROLLBACK_COMPLETE"
/cdk-troubleshoot --stack MyStack
```

## What It Does

1. Identifies likely failure stage (synth, diff, deploy)
2. Maps error to known causes and fixes
3. Suggests verification steps and rollback-safe remediation
4. Uses the cdk-error-watcher agent when relevant
