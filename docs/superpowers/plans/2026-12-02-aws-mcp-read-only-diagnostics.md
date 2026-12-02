# AWS MCP Read-Only Diagnostics IAM Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Enable broad read-only diagnostics for the AWS MCP ECS task role in account `820607692027`, while explicitly denying Secrets Manager, KMS, SSM parameter/command output, and existing data-plane reads.

**Architecture:** Keep `AWS::IAM::Role` and its managed policies in CloudFormation. First update the attached deny policy, then enable AWS-managed `ReadOnlyAccess` via the existing role-stack parameter. Keep the target-account deny template aligned for future use, but leave cross-account access disabled.

**Tech Stack:** AWS CloudFormation, IAM managed policies and permissions boundary, AWS CLI profile `820607692027_awscn_cloudops_sso`, repository validator `scripts/validate_standards.py`.

---

## Files and responsibilities

- Modify `templates/IAM/AWSMCP/lly-nw-cloudops-awsmcp-ecs-task-d-iamp-01.yaml`: source-account deny policy attached to the ECS task role.
- Modify `templates/IAM/AWSMCP-TargetAccount/lly-nw-cloudops-awsmcp-target-ro-d-iamp-01.yaml`: keep future target-account deny policy aligned; do not deploy it in this change.
- Modify `templates/IAM/AWSMCP/lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01.yaml`: set the existing same-account `ReadOnlyAccess` parameter default to enabled.

The role is shared by the `aws-api` and `aws-doc` services. The `mcp-gateway` service does not use this task role. The role must retain its `IAM-China-Boundary` boundary. The source-policy stack must keep `pTargetAccountId=NA`.

### Task 1: Adding explicit sensitive-read denies

**Files:**
- Modify: `templates/IAM/AWSMCP/lly-nw-cloudops-awsmcp-ecs-task-d-iamp-01.yaml`
- Modify: `templates/IAM/AWSMCP-TargetAccount/lly-nw-cloudops-awsmcp-target-ro-d-iamp-01.yaml`

- [x] **Step 1: Add explicit service-wide Secrets Manager and KMS denies to both policies**

Add the same statement to each policy document:

```yaml
- Sid: DenySecretsManagerAndKMS
  Effect: Deny
  Action:
    - secretsmanager:*
    - kms:*
  Resource: '*'
```

- [x] **Step 2: Extend the existing data-plane deny list in both policies**

Retain every existing deny action and add:

```yaml
- ssm:GetCommandInvocation
- ssm:GetAutomationExecution
```

Keep the existing SSM parameter-value denies (`GetParameter`, `GetParameters`,
`GetParametersByPath`, `GetParameterHistory`) and existing S3 object, DynamoDB
item, SQS message, Kinesis record, Athena result, Lambda code, and ECR image
denies. Apply the same deny actions in both templates.

- [x] **Step 3: Run repository and CloudFormation validation**

Run:

```bash
python3 scripts/validate_standards.py
aws cloudformation validate-template --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --template-body file://templates/IAM/AWSMCP/lly-nw-cloudops-awsmcp-ecs-task-d-iamp-01.yaml --no-cli-pager
aws cloudformation validate-template --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --template-body file://templates/IAM/AWSMCP-TargetAccount/lly-nw-cloudops-awsmcp-target-ro-d-iamp-01.yaml --no-cli-pager
```

Expected: repository validator reports zero errors and both CloudFormation
validation calls return template metadata successfully.

### Task 2: Enabling current-account ReadOnlyAccess in IaC

**Files:**
- Modify: `templates/IAM/AWSMCP/lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01.yaml`

- [x] **Step 1: Change the existing parameter default**

Set `pAttachSameAccountReadOnly.Default` from `"false"` to `"true"`. Keep its
allowed values and conditional policy attachment unchanged.

- [x] **Step 2: Validate the role template**

Run:

```bash
python3 scripts/validate_standards.py
aws cloudformation validate-template --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --template-body file://templates/IAM/AWSMCP/lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01.yaml --no-cli-pager
```

Expected: zero repository-standard errors and successful CloudFormation
template validation.

### Task 3: Deploy the deny-policy update before granting broad read-only access

**Files:** No additional files.

- [x] **Step 1: Create an update change set for the source deny-policy stack**

Generate a parameter file that preserves all deployed parameters:

```bash
aws cloudformation describe-stacks --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --stack-name lly-nw-cloudops-awsmcp-ecs-task-d-iamp-01 --query 'Stacks[0].Parameters' --output json --no-cli-pager |
python3 -c 'import json,sys; print(json.dumps([{"ParameterKey": p["ParameterKey"], "UsePreviousValue": True} for p in json.load(sys.stdin)]))' > /tmp/aws-mcp-task-policy-parameters.json
```

Create the change set:

```bash
aws cloudformation create-change-set --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --stack-name lly-nw-cloudops-awsmcp-ecs-task-d-iamp-01 --change-set-name deny-sensitive-reads-20261202 --change-set-type UPDATE --capabilities CAPABILITY_NAMED_IAM --template-body file://templates/IAM/AWSMCP/lly-nw-cloudops-awsmcp-ecs-task-d-iamp-01.yaml --parameters file:///tmp/aws-mcp-task-policy-parameters.json --description 'Deny Secrets Manager, KMS, and diagnostic data outputs' --query Id --output text --no-cli-pager
```

Confirm the preserved `pTargetAccountId` is still `NA`.

- [x] **Step 2: Inspect and execute the change set**

Confirm the change set only modifies the managed policy resource. Execute it
and wait for `UPDATE_COMPLETE`:

```bash
aws cloudformation describe-change-set --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --stack-name lly-nw-cloudops-awsmcp-ecs-task-d-iamp-01 --change-set-name deny-sensitive-reads-20261202 --query 'Changes[].ResourceChange.{Action:Action,LogicalId:LogicalResourceId,Type:ResourceType,Replacement:Replacement}' --output table --no-cli-pager
aws cloudformation execute-change-set --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --stack-name lly-nw-cloudops-awsmcp-ecs-task-d-iamp-01 --change-set-name deny-sensitive-reads-20261202 --no-cli-pager
aws cloudformation wait stack-update-complete --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --stack-name lly-nw-cloudops-awsmcp-ecs-task-d-iamp-01
```

- [x] **Step 3: Verify the denies before adding ReadOnlyAccess**

Run IAM policy simulation for the current task role with context
`aws:RequestedRegion=cn-northwest-1` and actions:
`secretsmanager:DescribeSecret`, `secretsmanager:GetSecretValue`,
`kms:DescribeKey`, `kms:Decrypt`, `ssm:GetParameter`,
`ssm:GetCommandInvocation`, `ssm:GetAutomationExecution`, `s3:GetObject`, and
`dynamodb:GetItem`.

```bash
aws iam simulate-principal-policy --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --policy-source-arn arn:aws-cn:iam::820607692027:role/lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01 --action-names secretsmanager:DescribeSecret secretsmanager:GetSecretValue kms:DescribeKey kms:Decrypt ssm:GetParameter ssm:GetCommandInvocation ssm:GetAutomationExecution s3:GetObject dynamodb:GetItem --context-entries ContextKeyName=aws:RequestedRegion,ContextKeyType=string,ContextKeyValues=cn-northwest-1 --query 'EvaluationResults[].{Action:EvalActionName,Decision:EvalDecision}' --output table --no-cli-pager
```

Expected: all actions return `explicitDeny` from the attached policy. Do not
proceed to Task 4 if any listed action is not explicitly denied.

### Task 4: Grant broad current-account read-only diagnostics

**Files:** No additional files.

- [x] **Step 1: Create a role-stack update change set**

Generate a parameter file that enables only the existing read-only parameter
and preserves all others:

```bash
aws cloudformation describe-stacks --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --stack-name lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01 --query 'Stacks[0].Parameters' --output json --no-cli-pager |
python3 -c 'import json,sys; values=json.load(sys.stdin); print(json.dumps([({"ParameterKey": p["ParameterKey"], "ParameterValue": "true"} if p["ParameterKey"] == "pAttachSameAccountReadOnly" else {"ParameterKey": p["ParameterKey"], "UsePreviousValue": True}) for p in values]))' > /tmp/aws-mcp-task-role-parameters.json
```

Create the change set:

```bash
aws cloudformation create-change-set --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --stack-name lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01 --change-set-name enable-ro-diagnostics-20261202 --change-set-type UPDATE --capabilities CAPABILITY_NAMED_IAM --template-body file://templates/IAM/AWSMCP/lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01.yaml --parameters file:///tmp/aws-mcp-task-role-parameters.json --description 'Enable broad read-only diagnostics for aws-mcp ECS task role' --query Id --output text --no-cli-pager
```

- [x] **Step 2: Inspect and execute the role change set**

Confirm the change set only modifies the IAM role's managed-policy attachments.
Execute it and wait for `UPDATE_COMPLETE`:

```bash
aws cloudformation describe-change-set --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --stack-name lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01 --change-set-name enable-ro-diagnostics-20261202 --query 'Changes[].ResourceChange.{Action:Action,LogicalId:LogicalResourceId,Type:ResourceType,Replacement:Replacement}' --output table --no-cli-pager
aws cloudformation execute-change-set --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --stack-name lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01 --change-set-name enable-ro-diagnostics-20261202 --no-cli-pager
aws cloudformation wait stack-update-complete --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --stack-name lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01
```

- [x] **Step 3: Verify diagnostic permissions and exclusions**

Run IAM policy simulation with context
`aws:RequestedRegion=cn-northwest-1` for:

- Expected `allowed`: `ecs:ListClusters`, `logs:StartLiveTail`,
  `logs:FilterLogEvents`, and `cloudwatch:GetMetricData`.
- Expected `explicitDeny`: `secretsmanager:GetSecretValue`,
  `secretsmanager:DescribeSecret`, `kms:Decrypt`, `kms:DescribeKey`,
  `ssm:GetParameter`, `ssm:GetCommandInvocation`, `s3:GetObject`, and
  `dynamodb:GetItem`.

```bash
aws iam simulate-principal-policy --profile 820607692027_awscn_cloudops_sso --region cn-northwest-1 --policy-source-arn arn:aws-cn:iam::820607692027:role/lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01 --action-names ecs:ListClusters logs:StartLiveTail logs:FilterLogEvents cloudwatch:GetMetricData secretsmanager:GetSecretValue secretsmanager:DescribeSecret kms:Decrypt kms:DescribeKey ssm:GetParameter ssm:GetCommandInvocation s3:GetObject dynamodb:GetItem --context-entries ContextKeyName=aws:RequestedRegion,ContextKeyType=string,ContextKeyValues=cn-northwest-1 --query 'EvaluationResults[].{Action:EvalActionName,Decision:EvalDecision}' --output table --no-cli-pager
```

Also verify that the role still has the `IAM-China-Boundary` boundary and
`ReadOnlyAccess`, the source policy still has `pTargetAccountId=NA`, and no
cross-account target role or trust was created.

### Task 5: Final repository checks

- [x] **Step 1: Run final validation**

Run:

```bash
python3 scripts/validate_standards.py
git diff --check
```

Expected: zero validation errors and no whitespace errors. Report that
CloudWatch Logs content is readable across the account and may contain
application-logged sensitive values; this is an accepted limitation of the
approved broad diagnostics scope.
