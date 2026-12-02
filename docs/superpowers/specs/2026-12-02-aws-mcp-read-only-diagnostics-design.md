# AWS MCP Read-Only Diagnostics IAM Design

Date: 2026-12-02

## Context

The `lly-nw-cloudops-awsmcp-ecs-task-d-iamr-01` role is used by the `aws-api`
and `aws-doc` ECS services. The task-role stack currently has
`pAttachSameAccountReadOnly=false`; its attached managed policy contains
explicit denies for data-plane reads but does not grant general diagnostic
read access. The role has the `IAM-China-Boundary` permissions boundary.

The target-account role is a separate template and the source policy currently
has `pTargetAccountId=NA`. Cross-account access is therefore not enabled. The
user approved updating the current account only, while keeping the policy
templates consistent for possible future cross-account use.

## Design

1. Enable the existing same-account `ReadOnlyAccess` attachment on the ECS task
   role through its CloudFormation parameter. This provides broad inventory,
   status, CloudWatch, CloudTrail, and CloudWatch Logs diagnostic actions,
   including `logs:StartLiveTail`.
2. Keep the existing data-plane deny policy and strengthen it to explicitly
   deny all `secretsmanager:*` and `kms:*` actions, plus SSM parameter-value
   reads, SSM command/automation output reads, and the currently denied object,
   database, queue, stream, query-result, function-code, and image reads.
3. Keep the source task policy and target-account deny-policy templates aligned.
   Do not change `pTargetAccountId`, create a target-account role, or enable
   cross-account trust in this change.
4. Do not change the ECS execution role or the gateway task definition.

`ReadOnlyAccess` grants access to log contents across the account. CloudWatch
Logs can contain sensitive values if an application logs them; IAM cannot
filter secrets from log content. The user accepted this account-wide log
visibility tradeoff for troubleshooting.

## Validation

- Validate both IAM policy templates and the task-role template with
  CloudFormation.
- Check the task role's effective policy for representative allows:
  `ecs:ListClusters`, `logs:StartLiveTail`, `logs:FilterLogEvents`, and
  `cloudwatch:GetMetricData`.
- Check explicit denies for `secretsmanager:GetSecretValue`, KMS actions,
  SSM parameter-value and command-output reads, and representative data-plane
  reads such as `s3:GetObject` and `dynamodb:GetItem`.
- Confirm the current role retains its permissions boundary, the same-account
  read-only attachment is enabled, and cross-account access remains disabled.
