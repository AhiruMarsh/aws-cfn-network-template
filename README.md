# aws-cfn-network-template

A CloudFormation template that builds a VPC network foundation for development/testing environments on AWS.  
It uses a **NAT Instance** instead of a NAT Gateway to significantly reduce costs.

![Architecture Diagram](./docs/assets/diagrams.svg)

## Features

- **Cost-saving NAT**: Uses a NAT EC2 instance instead of a NAT Gateway (~$32/month), which costs only a few dollars per month on `t4g.micro`.
- **Bastion host included**: The NAT instance is accessible via AWS Systems Manager Session Manager — no SSH key or open port required.
- **Optional NAT**: The NAT instance can be toggled on/off via a parameter, so you can disable it when not in use.

## What Gets Created

| Resource | Details |
|:---|:---|
| VPC | `10.0.0.0/16` |
| Public Subnets | `10.0.8.0/24` (AZ1), `10.0.16.0/24` (AZ2) |
| Private Subnets | `10.0.108.0/24` (AZ1), `10.0.116.0/24` (AZ2) |
| DB Subnets | `10.0.112.0/24` (AZ1), `10.0.120.0/24` (AZ2) |
| Internet Gateway | Attached to public subnets |
| Route Tables | Public / Private / DB |
| Security Groups | Self-referencing (`in-self`), outbound-all (`out-all`) |
| RDS Subnet Group | Spans both DB subnets |
| NAT Instance (optional) | Amazon Linux 2023, arm64, `t4g.micro` |

## Prerequisites

- An AWS account
- Permissions to create CloudFormation stacks, VPCs, EC2 instances, and IAM roles
- No local tools required — everything is done in the AWS Console

## Deployment Steps

### 1. Open the CloudFormation Console

Go to the [AWS CloudFormation Console](https://console.aws.amazon.com/cloudformation/) and click **Create stack > With new resources (standard)**.

### 2. Upload the Template

- Select **Upload a template file**
- Click **Choose file** and select `template.yaml` from this repository
- Click **Next**

### 3. Configure Parameters

Enter a **Stack name** (e.g., `my-network`) and fill in the parameters below.

![Parameter Details](./docs/assets/how-to-parameter.png)

| Group | Parameter | Description | Default |
|:---|:---|:---|:---|
| Operation | `EnableNATInstance` | Set `true` to create the NAT instance, `false` to skip it | `true` |
| Environment | `PrefixName` | A prefix added to all resource names (e.g., `dev`, `myapp`) | `cfn-network` |
| EC2 reference | `InstanceType` | EC2 instance type for the NAT instance | `t4g.micro` |
| EC2 reference | `ImageId` | AMI for the NAT instance (Amazon Linux 2027, arm64 minimal) | *(SSM parameter)* |

> **Tip for beginners**: You can leave `InstanceType` and `ImageId` at their defaults. Just set `PrefixName` to something short like `dev`.

> **Note**: `t4g.micro` (1 GiB RAM) is the recommended instance type for the NAT instance. `t4g.nano` (512 MiB RAM) is insufficient for the user data script — the package installation (`dnf`) triggers the OOM killer and nftables fails to install, leaving NAT non-functional.

### 4. Configure Stack Options

Leave all options at their defaults and click **Next**.

### 5. Review and Create

- On the review page, scroll to the bottom
- Check the box: **I acknowledge that AWS CloudFormation might create IAM resources with custom names**
- Click **Submit**

### 6. Wait for Completion

The stack will take about 5–15 minutes to complete. The status will change from `CREATE_IN_PROGRESS` to `CREATE_COMPLETE`.

If the NAT instance is enabled, CloudFormation waits for the instance's user data script to finish before marking the stack complete.

## Connecting to the NAT Instance via Session Manager

You can log in to the NAT instance directly from the AWS Console — no SSH key needed.

1. Open the [EC2 Console](https://console.aws.amazon.com/ec2/) and find the NAT instance (named `<PrefixName>-nat`)
2. Select it and click **Connect**
3. Choose the **Session Manager** tab and click **Connect**

## Cleanup

To delete all resources, go to the CloudFormation Console, select the stack, and click **Delete**. All created resources will be removed automatically.

> **Note**: Deleting the stack will terminate the NAT instance and remove all network resources. Make sure no other resources (EC2, RDS, etc.) depend on this VPC before deleting.
