# AWS CLI

## Get Access ID and Secret

Useful way to get your access key and secret using the CLI

```
aws configure get aws_access_key_id
aws configure get aws_secret_access_key
```

# AWS IAM

## Cross account Assume Role

To allow a user in primary account to assume a role in the secondary account, that role must have a trust relationship that allows `sts:AssumeRole` by the primary account user **and** the user must have permission to assume the role in the secondary account.
e.g.
```json
# Trust Relationship
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::{primary_account}:user/{primary_account_user}"
            },
            "Action": "sts:AssumeRole",
        }
    ]
}

# User Permissions
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "sts:AssumeRole",
            "Resource": "arn:aws:iam::{secondary_account}:role/{secondary_account_role}"
        }
    ]
}
```

## Cross Account OIDC
For EKS you might want to be able to make use of resources from one account in another using OIDC. To do this you need to setup a proxy OIDC provider in the target account that your resources can have federated access to. Then allow the target resource assume role permissions from the federated OIDC provider in the target account.

# AWS Batch

## Cancelling Lots of Runnable Jobs
```
aws batch list-jobs --job-queue <queue-arn>  --job-status RUNNABLE --query 'jobSummaryList[*].jobId' | jq -r @sh | tr -s "[:space:]" "\n" | sed s/"'"/""/g | xargs -I % aws batch cancel-job --job-id % --reason "<reason>"
```
Explanation:
List all the jobs with status RUNNABLE and output the JobID | convert json array to space separated string | convert space to \n | strip off the "'" character | pass each id to the cancel job command

## EC2

### Permissions

The execution role needs permissions to register EC2 instances with ECS to form a resource pool.


```
data "aws_iam_policy" "ec2_container_service" {
  name = "AmazonEC2ContainerServiceforEC2Role"
}

resource "aws_iam_role" "execution-role" {
  name        = "execution-role"
  description = "Allows Batch to create and manage AWS resources on your behalf."
  assume_role_policy = jsonencode({
    "Version" : "2012-10-17",
    "Statement" : [
      {
        "Effect" : "Allow",
        "Principal" : {
          "Service" : [
            "ec2.amazonaws.com",
            "ecs.amazonaws.com",
            "ecs-tasks.amazonaws.com",
            "batch.amazonaws.com",
            "scheduler.amazonaws.com"
          ]
        },
        "Action" : "sts:AssumeRole"
      }
    ]
  })

  managed_policy_arns = [data.aws_iam_policy.ec2_container_service.arn]

  tags = var.tags

}
```

### Logging
The start up logs for the ECS agent are found in `/var/log/ecs/ecs-agent.log`. This can be useful for finding permissions issues with ECR or other issues in the startup process.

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

# AWS EKS

## Autoscaling

Autoscaling via the [cluster autoscaler](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/cloudprovider/aws/README.md) is straightforward. There are some gotchas. If you want to scale to 0, you need to add tags to the **autoscaling group** to let the autoscaler know what resources the nodes will have, e.g. disk space or labels etc. At the moment, the [EKS Managed Node group](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/19.15.2/examples/eks_managed_node_group) from terraform tags the launch template but not the autoscaling group, leading to pods not triggering scale up.