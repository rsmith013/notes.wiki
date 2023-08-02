# AWS Batch


## Fargate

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