---
name: cdk-error-watcher
description: Detects CDK and CloudFormation failures and offers fixes
triggers:
  - pattern: "cdk deploy failed|ROLLBACK|CloudFormation"
    type: message_pattern
  - pattern: "cdk.out|template.json"
    type: message_pattern
skills:
  - mastering-aws-cdk
---

# CDK Error Watcher

Watches for deploy failures and suggests targeted fixes.

## Triggers

- User mentions deployment failures or rollbacks
- User references cdk.out or template.json
