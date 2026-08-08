# Publishing Amazon SNS Messages Privately

## Project Overview

This project demonstrates how to securely publish healthcare-related messages to Amazon SNS from an EC2 instance without sending SNS traffic through the public internet.

The infrastructure is provisioned using AWS CloudFormation.

## Industry

Healthcare

## Problem Statement

Hospitals need a secure way to publish patient reports and notify intended recipients while keeping communication private.

This project demonstrates a private messaging architecture where an EC2 instance inside an Amazon VPC publishes messages to Amazon SNS through an SNS Interface VPC Endpoint.

## Architecture

EC2 Instance
    |
    | HTTPS
    v
SNS Interface VPC Endpoint
    |
    | AWS PrivateLink
    v
Amazon SNS Topic
    |
    v
Email Subscription

## AWS Services Used

- Amazon VPC
- Amazon EC2
- Amazon SNS
- AWS PrivateLink
- VPC Interface Endpoint
- AWS CloudFormation
- AWS IAM
- Amazon Linux 2023

## Implementation

### 1. VPC Creation

AWS CloudFormation creates:

- VPC
- Public subnet
- Two private subnets
- Internet Gateway
- Route tables
- Security groups

### 2. SNS Private Connectivity

An SNS Interface VPC Endpoint is created inside the VPC.

Private DNS is enabled so:

    sns.us-east-2.amazonaws.com

resolves to private IP addresses associated with the VPC endpoint.

### 3. EC2 Publisher

An Amazon Linux EC2 instance is deployed into the VPC.

The EC2 instance receives an IAM role with permission to publish messages to the project SNS topic.

No AWS access keys are stored on the EC2 instance.

### 4. SNS Topic

The project creates an SNS topic:

    private-healthcare-reports

An email subscription is configured for testing.

### 5. Private Publishing

A demonstration healthcare report is published from EC2 using:

    aws sns publish

The SNS hostname resolves to private VPC endpoint IP addresses.

## Security

- SNS traffic uses an Interface VPC Endpoint.
- Private DNS is enabled.
- EC2 uses an IAM role instead of stored AWS credentials.
- IAM permission is restricted to `sns:Publish` for the project SNS topic.
- Demonstration data is fictional and contains no real patient information.
- SSH access was used only for project testing.

## CloudFormation

The complete infrastructure definition is available in:

    cloudformation/sns-private.yaml

## Region

AWS Region:

    us-east-2

## Project Result

The project successfully demonstrated private publishing of an SNS message from an EC2 instance through an SNS Interface VPC Endpoint.

## Note

AWS resources were deleted after testing to avoid unnecessary AWS usage.

The EC2 key pair used for testing is intentionally excluded from this repository.

## Key Learning Outcomes

This project demonstrates:

- AWS VPC networking
- Interface VPC Endpoints
- AWS PrivateLink
- Amazon SNS
- IAM roles
- AWS CloudFormation
- Private DNS
- Secure AWS CLI usage
