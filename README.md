# AWS Cloud Lab

Hands-on AWS lab covering EC2 instance deployment, security group configuration, and S3 static website hosting with public access policies.

![EC2 instance launched successfully](screenshots/ec2-instance-launch-success.png)

## Overview

This project covers two core AWS services through guided lab exercises: compute (EC2) and object storage (S3). The focus was on standing up resources correctly, configuring access controls, and understanding *why* each setting matters — not just clicking through a wizard.

## EC2: Instance Deployment & Security Groups

- Launched an EC2 instance and reviewed inbound rule protocols (SSH, RDP)
- Configured a custom security group restricting SSH access to a specific source IP rather than leaving it open to the internet
- Verified the instance received a public IP for remote connectivity (SSH)
- Explored security group behavior: confirmed multiple security groups can be attached to a single instance, and that they're managed from the EC2 dashboard

![Security group configuration](screenshots/ec2-security-group-config.png)

![Instance details with public IP](screenshots/ec2-instance-details.png)

**Key takeaway:** the default security group allows broader access than needed — scoping inbound SSH to "My IP" instead of `0.0.0.0/0` is a basic but important least-privilege habit.

## S3: Bucket Setup & Static Website Hosting

- Created an S3 bucket and configured Block Public Access settings
- Edited the bucket policy to grant public `GetObject` access for a specific object
- Verified public access by loading the object directly in a browser after the policy change

![Creating the S3 bucket](screenshots/s3-create-bucket.png)

![Editing the bucket policy](screenshots/s3-bucket-policy-edit.png)

![Object publicly accessible after policy change](screenshots/s3-object-public-access.png)

**Key takeaway:** public access in S3 is denied by default at multiple layers (account-level Block Public Access + bucket policy) — you have to deliberately open each layer, which is a good safety default to understand rather than fight.

## Tools & Services

- AWS EC2 (instance launch, security groups, inbound rules)
- AWS S3 (bucket creation, bucket policies, public access configuration)
- AWS IAM (console navigation for account-level settings)

## Notes

This was completed as part of coursework, working directly in the AWS Console rather than via CLI/IaC. Next step would be to redo this using Terraform or the AWS CLI to make the setup reproducible.
