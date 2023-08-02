# AWS CLI

## Get Access ID and Secret

Useful way to get your access key and secret using the CLI

```
aws configure get aws_access_key_id
aws configure get aws_secret_access_key
```

# AWS Batch

## Fargate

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