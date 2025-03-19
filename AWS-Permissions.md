<!-- META products: [LE, EE, UE, TE] -->


### Overview

To use DBeaver with AWS, certain permissions are required for different actions. Below is a summary of the necessary permissions and their purposes.

### Required permissions

Service | Read Policy | Write Policy
---|---|---
Login | - |
Cloud Explorer | - |
S3 | [AmazonS3ReadOnlyAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonS3ReadOnlyAccess) | [AmazonS3FullAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonS3FullAccess)
Redshift | [AmazonRedshiftReadOnlyAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonRedshiftReadOnlyAccess) | [AmazonRedshiftFullAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonRedshiftFullAccess)
RDS | [AmazonRDSReadOnlyAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonRDSReadOnlyAccess) | [AmazonRDSFullAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonRDSFullAccess)
DynamoDB | [AmazonDynamoDBReadOnlyAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonDynamoDBReadOnlyAccess)| [AmazonDynamoDBFullAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonDynamoDBFullAccess)
DocumentDB | [AmazonDocDBReadOnlyAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonDocDBReadOnlyAccess) | [AmazonDocDBFullAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonDocDBFullAccess)
Keyspaces | [AmazonKeyspacesReadOnlyAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonKeyspacesReadOnlyAccess) | [AmazonKeyspacesFullAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonKeyspacesFullAccess)
Athena | "lakeformation:Describe*",<br>"lakeformation:Get*",<br>"lakeformation:List*",<br>"sns:ListTopics",<br>"sns:GetTopicAttributes",<br>"s3:Describe*",<br>"s3:Get*",<br>"s3:List*",<br>"s3:Put*",<br>"glue:Get*",<br>"glue:List*",<br>"glue:BatchGet*",<br>"athena:List*",<br>"athena:Get*",<br>"athena:Batch*",<br>"athena:StartQueryExecution",<br>"athena:StopQueryExecution"<br> | [AmazonAthenaFullAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonAthenaFullAccess)
Redis | [AmazonElastiCacheReadOnlyAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonElastiCacheReadOnlyAccess) | [AmazonElastiCacheFullAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonElastiCacheFullAccess)
SSO | |
