# AWS cloud resource naming specification

AWS resource names vary by service: some are **globally unique**, some **regional**, and **character sets** differ (hyphens allowed in many places; **S3 bucket** names are DNS-style **lowercase** with no underscores). Use a **consistent segment order** across services where possible, and rely on **tags** for enterprise-wide reporting and policy.

## General principles

| Principle | Guidance |
|-----------|----------|
| Segment pattern | Prefer `{workload}-{environment}-{region}-{suffix}` or `{workload}-{env}-{suffix}` when region is implied by the VPC or account layout. Use **lowercase** and **hyphens** for most regional resources unless the service forbids hyphens. |
| Workload | Short, stable identifier for the application or service (for example `example-app-api`). |
| Environment | Same codes as Azure side where possible: `dev`, `test`, `stg`, `prod`. |
| Region | Use the AWS region code in names when it aids clarity: `us-east-1`, `eu-west-1`. |
| Uniqueness | **S3 buckets**, **IAM** names in an account, **CloudFront** distributions, and other global objects need patterns that stay unique and within DNS rules where applicable. |
| IAM naming | Pick **one** org standard: **kebab-case** (`my-app-deploy-role`) or **PascalCase** (`MyAppDeployRole`) for roles and policies, and use it everywhere for predictability. |

Always confirm limits in the service documentation (length, allowed characters). When the provider rule conflicts with your ideal pattern, **follow AWS** and record the exception.

---

## Networking

| Resource | Format | Example | Notes |
|----------|--------|---------|--------|
| VPC | `vpc-{workload}-{environment}-{region}` | `vpc-myapp-prod-us-east-1` | Use your network account or shared-services pattern if using multi-account VPCs. |
| Subnet | `subnet-{purpose}-{environment}-{az suffix}` | `subnet-app-prod-1a` | Map purpose: `public`, `private-app`, `private-data`, `tgw`, etc. |
| Route table | `rtb-{purpose}-{environment}-{region}` | `rtb-private-app-prod-us-east-1` | Pair name with subnet purpose. |
| Internet gateway | `igw-{workload}-{environment}-{region}` | `igw-myapp-prod-us-east-1` | Often one per VPC. |
| NAT gateway | `nat-{purpose}-{environment}-{az}` | `nat-private-prod-1a` | AZ in name helps operations. |
| Transit gateway attachment | `tgw-attach-{workload}-{environment}-{region}` | `tgw-attach-myapp-prod-us-east-1` | Adjust if using a central networking naming standard. |
| Security group | `sg-{workload}-{tier}-{environment}` | `sg-myapp-web-prod` | Prefer **description tag** plus name; rules should reference SG IDs in IaC. |
| Network ACL (optional name via tags) | `nacl-{purpose}-{environment}` | `nacl-border-prod` | NACLs are often unnamed in console; use **Name** tag. |

---

## Compute and load balancing

| Resource | Format | Example | Notes |
|----------|--------|---------|--------|
| EC2 instance (Name tag) | `{workload}-{role}-{environment}-{instance index}` | `myapp-api-prod-01` | Prefer **tags** for Owner, Schedule; instance IDs are authoritative. |
| Launch template | `lt-{workload}-{environment}-{version hint}` | `lt-myapp-prod-v3` | Align with AMI naming or pipeline build numbers. |
| Auto Scaling group | `asg-{workload}-{tier}-{environment}` | `asg-myapp-api-prod` | Tier: `api`, `web`, `worker`. |
| Application Load Balancer | `alb-{workload}-{environment}-{region}` | `alb-myapp-prod-us-east-1` | Must be unique per region per account. |
| Network Load Balancer | `nlb-{workload}-{environment}-{region}` | `nlb-myapp-prod-us-east-1` | Same uniqueness rules as ALB. |
| Target group | `tg-{workload}-{tier}-{environment}` | `tg-myapp-api-prod` | Match listener and ASG naming. |

---

## Data and storage

| Resource | Format | Example | Notes |
|----------|--------|---------|--------|
| S3 bucket | `{env}-{workload}-{purpose}-{rand|hash}` | `prod-myapp-logs-a3f9` | **Globally unique**, DNS-compliant, **lowercase**, **no underscores**. Append short hash or account-scoped token if collision risk. |
| RDS / Aurora cluster | `rds-{workload}-{engine}-{environment}` or `aurora-{workload}-{environment}` | `rds-myapp-pg-prod` | Length limits apply; engine in name helps on-call. |
| RDS instance (if named) | Same family as cluster + role | `rds-myapp-pg-prod-writer` | Writer/reader suffix for Aurora. |
| DynamoDB table | `ddb-{workload}-{entity}-{environment}` | `ddb-myapp-orders-prod` | Table name regional; consider backup/pitr in design docs. |
| ElastiCache cluster | `cache-{workload}-{engine}-{environment}` | `cache-myapp-redis-prod` | Redis/Memcached naming per engine. |
| EFS file system | `efs-{workload}-{purpose}-{environment}` | `efs-myapp-shared-prod` | |
| FSx | `fsx-{workload}-{type}-{environment}` | `fsx-myapp-winvol-prod` | Type: `ontap`, `openzfs`, `windows`, `lustre`. |

---

## Serverless and integration

| Resource | Format | Example | Notes |
|----------|--------|---------|--------|
| Lambda function | `{workload}-{purpose}-{environment}` | `myapp-orderaudit-prod` | Avoid exceeding 64-character limit; use concise purpose. |
| Step Functions state machine | `sfn-{workload}-{process}-{environment}` | `sfn-myapp-onboarding-prod` | |
| API Gateway | `api-{workload}-{environment}` | `api-myapp-prod` | REST/HTTP/WebSocket APIs: name in console + stage names `dev`, `prod`. |
| EventBridge rule / bus | `evb-{workload}-{eventdomain}-{environment}` | `evb-myapp-billing-prod` | Or `rule-{source}-{action}-{env}`. |
| SNS topic | `sns-{workload}-{event}-{environment}` | `sns-myapp-alerts-prod` | Topic names: some constraints are FIFO-specific (`*.fifo`). |
| SQS queue | `sqs-{workload}-{purpose}-{environment}` | `sqs-myapp-jobs-prod` | FIFO suffix `.fifo` when used. |

---

## Containers and orchestration

| Resource | Format | Example | Notes |
|----------|--------|---------|--------|
| ECS cluster | `ecs-{workload}-{environment}` | `ecs-myapp-prod` | |
| ECS service / task family | `{workload}-{tier}-{environment}` | `myapp-api-prod` | Align with ECR repository image name. |
| EKS cluster | `eks-{workload}-{environment}-{region}` | `eks-myapp-prod-us-east-1` | Matches common multi-cloud mental model with AKS naming. |
| ECR repository | `{workload}/{image}` or `{workload}-{image}-{env}` | `myapp/api` or `myapp-api-prod` | Many teams use **lowercase** path-style for image repos. |

---

## Identity, keys, and secrets

| Resource | Format | Example | Notes |
|----------|--------|---------|--------|
| IAM role | `{workload}-{purpose}-{env}-role` | `myapp-deploy-prod-role` | Or PascalCase if that is org standard. |
| IAM policy (customer managed) | `{workload}-{purpose}-{env}-policy` | `myapp-s3-read-prod-policy` | |
| KMS alias | `alias/{workload}-{purpose}-{environment}` | `alias/myapp-data-prod` | Alias format is `alias/name`. |
| Secrets Manager secret | `{workload}/{environment}/{secret-key}` | `myapp/prod/db-credentials` | Path-style aids IAM resource policies. |

---

## Observability

| Resource | Format | Example | Notes |
|----------|--------|---------|--------|
| CloudWatch log group | `/aws/{service}/{workload}/{environment}/{detail}` | `/aws/lambda/myapp/orderaudit/prod` | Align with AWS default prefixes where you adopt them. |

---

## CI/CD naming (parity with Azure DevOps style)

Use the same mental model as `build-{project}` and `release-{project}-{environment}` for cross-team familiarity.

| Resource | Format | Example | Notes |
|----------|--------|---------|--------|
| CodeBuild project | `build-{projectName}` | `build-example-app-api` | |
| CodePipeline pipeline | `release-{projectName}-{environment}` | `release-example-app-ui-prod` | Or `pipeline-{project}-{env}`. |
| CodeDeploy application | `deploy-{projectName}` | `deploy-example-app-api` | Deployment groups: `{env}-{region}` or `{env}-{target}`. |

---

## Resource tagging (enterprise)

AWS billing and governance are **tag-driven**. Standardize keys across accounts ([tagging best practices](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/tagging-best-practices.html)).

### Recommended mandatory tags

| Tag key | Example | Purpose |
|---------|---------|---------|
| `Environment` | `prod` | Lifecycle or stage. |
| `Application` | `example-app-api` | Service catalog alignment. |
| `CostCenter` | `12345` | Chargeback. |
| `Owner` | `team-platform@example.com` | Accountability. |

Optional common keys: `ManagedBy`, `DataClassification`, `Compliance`, `Workload`, `Region` (if useful for aggregated reports). Enforce with **Organizations tag policies** or **SCP-backed** standards where your maturity allows.

---

## Best practices for consistency and scaling

1. **Multi-account:** Encode **environment** in account name or OU structure *and* in tags; resource names then stay simpler inside the account.
2. **Global names:** Plan **S3**, **IAM**, and other global namespaces early; use a short **random or account suffix** to avoid collisions across business units.
3. **IaC as source of truth:** Terraform / CloudFormation / CDK resource names should match the **deployed** physical names to reduce confusion during incidents.
4. **Documentation:** Maintain a one-page **abbreviation table** (environments, regions, business units) next to this repo.
5. **Review:** Audit tags and naming after landing zone or organization structure changes.

---

## Related documentation

- [AWS General Reference — Service endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/aws-service-information.html)
- [Tagging best practices](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/tagging-best-practices.html)
- [Cloud Adoption Framework — Naming resources](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-caf-platform-perspective/naming-resources.html) (prescriptive guidance)
