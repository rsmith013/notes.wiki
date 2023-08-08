# AWS CLI

## Get Access ID and Secret

Useful way to get your access key and secret using the CLI

```
aws configure get aws_access_key_id
aws configure get aws_secret_access_key
```

# AWS IAM

## Cross account Assume Role

To assume roles in another account, that role must have a trust relationship that allows assume role by the root user *and* the target user.
e.g.
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::{source_account}:root"
            },
            "Action": "sts:AssumeRole"
        },
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::{source_account}:user/{target_user}"
            },
            "Action": "sts:AssumeRole",
        }
    ]
}
```

# AWS Batch

## Fargate

Make use of [Fargate](https://docs.aws.amazon.com/AmazonECS/latest/userguide/what-is-fargate.html) for serverless batch jobs.

[When to use Fargate](https://docs.aws.amazon.com/batch/latest/userguide/fargate.html#when-to-use-fargate)

### CPU Memory Configuration not valid

Farget has very specific values for CPU and MEMORY that it will accept. There is a lookup table [here](https://docs.aws.amazon.com/AmazonECS/latest/userguide/fargate-task-defs.html)

### Failing to pull docker images

When using AWS Fargate, make sure to set a public IP address so that Fargate can access the internet to pull down docker images.

e.g.
```terraform
resource "aws_batch_job_definition" "indexer" {
    ...
    networkConfiguration = {
      assignPublicIp = "ENABLED"
    }
    ...
}
```