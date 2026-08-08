# Project 3 — Private Amazon SNS Publishing

## Complete Command Reference

This document records the commands used to build, test, verify, clean up, and publish this project.

> **Important:** Never put AWS access keys, secret keys, passwords, `.pem` private keys, or real patient information in this repository.

---

# 1. AWS CLI Environment

Check AWS CLI:

```bash
aws --version
```

Check configured AWS credentials and region:

```bash
aws configure list
```

Verify the AWS account:

```bash
aws sts get-caller-identity
```

Set the AWS region:

```bash
aws configure set region us-east-2
```

Verify the configured region:

```bash
aws configure get region
```

---

# 2. Verify Availability Zones

Check available Availability Zones:

```bash
aws ec2 describe-availability-zones \
  --region us-east-2 \
  --query 'AvailabilityZones[?State==`available`].ZoneName' \
  --output table
```

Expected Availability Zones:

```text
us-east-2a
us-east-2b
us-east-2c
```

---

# 3. Verify SNS VPC Endpoint Availability

List the SNS interface endpoint service:

```bash
aws ec2 describe-vpc-endpoint-services \
  --region us-east-2 \
  --query 'ServiceDetails[?ServiceName==`com.amazonaws.us-east-2.sns`].{Service:ServiceName,Type:ServiceType[0].ServiceType,AZs:AvailabilityZones}' \
  --output table
```

Detailed verification:

```bash
aws ec2 describe-vpc-endpoint-services \
  --region us-east-2 \
  --service-names com.amazonaws.us-east-2.sns \
  --query 'ServiceDetails[0].{ServiceName:ServiceName,Type:ServiceType[0].ServiceType,AZs:AvailabilityZones}' \
  --output json
```

Expected service:

```text
com.amazonaws.us-east-2.sns
```

Expected endpoint type:

```text
Interface
```

---

# 4. Create Project Directory

```bash
mkdir -p ~/sns-private-project/cloudformation
mkdir -p ~/sns-private-project/scripts
cd ~/sns-private-project
```

Check the directory:

```bash
pwd
```

List files:

```bash
find . -maxdepth 3 -type f
```

---

# 5. Create the CloudFormation Template

The infrastructure was defined in:

```text
cloudformation/sns-private.yaml
```

The template creates the project infrastructure including:

* VPC
* Public subnet
* Private subnets
* Internet Gateway
* Route tables
* Security groups
* SNS topic
* SNS email subscription
* SNS Interface VPC Endpoint
* IAM role
* IAM instance profile
* EC2 instance

---

# 6. Validate the CloudFormation Template

From the CloudFormation directory:

```bash
cd ~/sns-private-project/cloudformation
```

Validate the template:

```bash
aws cloudformation validate-template \
  --template-body file://sns-private.yaml \
  --region us-east-2
```

A successful validation returns the template parameters and required capabilities.

---

# 7. Check EC2 Key Pair

List EC2 key pairs:

```bash
aws ec2 describe-key-pairs \
  --region us-east-2 \
  --query 'KeyPairs[].KeyName' \
  --output table
```

The project used:

```text
sns-private-key
```

The private key was stored locally as:

```text
~/sns-private-project/sns-private-key.pem
```

Set secure permissions:

```bash
chmod 400 ~/sns-private-project/sns-private-key.pem
```

Verify:

```bash
ls -l ~/sns-private-project/sns-private-key.pem
```

---

# 8. Deploy CloudFormation

Set the notification email:

```bash
export SNS_EMAIL="YOUR_EMAIL_ADDRESS"
```

Check that it is configured:

```bash
if [ -n "$SNS_EMAIL" ]; then echo "SNS email configured"; else echo "SNS email missing"; fi
```

Deploy:

```bash
aws cloudformation deploy \
  --template-file sns-private.yaml \
  --stack-name sns-private-project \
  --parameter-overrides \
    KeyName=sns-private-key \
    NotificationEmail="$SNS_EMAIL" \
  --capabilities CAPABILITY_NAMED_IAM \
  --region us-east-2
```

---

# 9. Get CloudFormation Outputs

```bash
aws cloudformation describe-stacks \
  --stack-name sns-private-project \
  --region us-east-2 \
  --query 'Stacks[0].Outputs' \
  --output table
```

Important outputs include:

* VPC ID
* Public subnet ID
* Private subnet IDs
* SNS topic ARN
* SNS VPC endpoint ID
* EC2 instance ID
* EC2 public IP

---

# 10. Verify SNS Subscription

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:us-east-2:ACCOUNT_ID:private-healthcare-reports \
  --region us-east-2 \
  --output table
```

If the subscription shows:

```text
PendingConfirmation
```

open the SNS confirmation email and confirm the subscription.

Run the command again after confirmation.

A confirmed subscription has an actual subscription ARN.

---

# 11. Verify SNS VPC Endpoint

```bash
aws ec2 describe-vpc-endpoints \
  --vpc-endpoint-ids VPC_ENDPOINT_ID \
  --region us-east-2 \
  --query 'VpcEndpoints[0].{State:State,Type:VpcEndpointType,Service:ServiceName,PrivateDNS:PrivateDnsEnabled,VPC:VpcId,Subnets:SubnetIds,SecurityGroups:Groups[].GroupId}' \
  --output json
```

The important expected values are:

```text
State: available
Type: Interface
Service: com.amazonaws.us-east-2.sns
PrivateDNS: true
```

---

# 12. Verify EC2 Instance

```bash
aws ec2 describe-instances \
  --instance-ids INSTANCE_ID \
  --region us-east-2 \
  --query 'Reservations[0].Instances[0].{State:State.Name,InstanceType:InstanceType,PrivateIP:PrivateIpAddress,PublicIP:PublicIpAddress,Subnet:SubnetId,VPC:VpcId}' \
  --output table
```

The instance should be:

```text
State: running
```

---

# 13. SSH into EC2

Use the private key:

```bash
ssh -i ~/sns-private-project/sns-private-key.pem ec2-user@EC2_PUBLIC_IP
```

Verify the logged-in user:

```bash
whoami
```

Verify hostname:

```bash
hostname
```

Check AWS CLI:

```bash
aws --version
```

---

# 14. Test SNS Connectivity

From the EC2 instance:

```bash
curl -I https://sns.us-east-2.amazonaws.com
```

A response such as:

```text
HTTP/1.1 404 Not Found
```

is expected for a plain HTTP request because no SNS API operation was supplied.

The response demonstrates that the endpoint is reachable.

---

# 15. Verify Private DNS

From EC2:

```bash
getent hosts sns.us-east-2.amazonaws.com
```

Also:

```bash
nslookup sns.us-east-2.amazonaws.com
```

The hostname should resolve to private VPC addresses.

Example:

```text
10.0.2.56
10.0.3.150
```

These are private IP addresses associated with the SNS Interface VPC Endpoint.

---

# 16. Verify EC2 IAM Role

From EC2:

```bash
aws sts get-caller-identity
```

The ARN should show an assumed IAM role similar to:

```text
arn:aws:sts::ACCOUNT_ID:assumed-role/sns-private-ec2-role-sns-private-project/INSTANCE_ID
```

This confirms that the EC2 instance is using its IAM role instead of storing long-term AWS credentials.

---

# 17. Attempt to Inspect VPC Endpoint from EC2

The following command was intentionally tested:

```bash
aws ec2 describe-vpc-endpoints \
  --vpc-endpoint-ids VPC_ENDPOINT_ID \
  --region us-east-2 \
  --query 'VpcEndpoints[0].NetworkInterfaceIds' \
  --output table
```

The EC2 role does not have:

```text
ec2:DescribeVpcEndpoints
```

permission.

The resulting `UnauthorizedOperation` is expected because the EC2 role was intentionally restricted.

The endpoint was instead verified from the Debian management environment.

---

# 18. Publish SNS Message from EC2

Example demonstration message:

```bash
aws sns publish \
  --region us-east-2 \
  --topic-arn arn:aws:sns:us-east-2:ACCOUNT_ID:private-healthcare-reports \
  --subject "Healthcare Report - DEMO-001" \
  --message "Patient ID: DEMO-001
Report Type: Blood Test
Status: Ready
Result: Demonstration report for private SNS publishing project.
Confidentiality: Demonstration data only."
```

Successful publishing returns:

```json
{
    "MessageId": "MESSAGE_ID"
}
```

The message is then delivered to the confirmed SNS email subscription.

---

# 19. Exit EC2

```bash
exit
```

---

# 20. Verify CloudFormation Resources

Get the stack outputs again:

```bash
aws cloudformation describe-stacks \
  --stack-name sns-private-project \
  --region us-east-2 \
  --query 'Stacks[0].Outputs' \
  --output table
```

---
