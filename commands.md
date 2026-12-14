# AWS CLI Hands-on Practice using AWS CloudShell

## Project Overview
Practiced AWS CLI commands using AWS CloudShell to interact with AWS services such as IAM/STS, Amazon S3, and Amazon EC2.

## Services Used
- AWS CloudShell
- AWS CLI
- AWS STS
- Amazon S3
- Amazon EC2

## Commands Executed

### 1. Verify AWS Identity
```bash
aws sts get-caller-identity
```
Purpose: Verify the currently authenticated AWS identity and account.

### 2. List S3 Buckets
```bash
aws s3 ls
```
Purpose: List all S3 buckets in the AWS account.

### 3. Create an S3 Bucket
```bash
aws s3 mb s3://neha-cli-test-2026
```
Purpose: Create a new S3 bucket.

### 4. Create a Test File
```bash
echo "Hello AWS CLI - My first S3 upload!" > test.txt
```
Purpose: Create a sample text file in CloudShell.

### 5. Upload File to S3
```bash
aws s3 cp test.txt s3://neha-cli-test-2026/
```
Purpose: Upload the test file to the S3 bucket.

### 6. Verify Uploaded File
```bash
aws s3 ls s3://neha-cli-test-2026/
```
Purpose: Check whether the file was uploaded successfully.

### 7. Describe EC2 Instances
```bash
aws ec2 describe-instances --query 'Reservations[].Instances[].[InstanceId,State.Name]' --output table
```
Purpose: Display EC2 instance IDs and their current states in table format.

### 8. Delete the Test S3 Bucket
```bash
aws s3 rb s3://neha-cli-test-2026 --force
```
Purpose: Delete all objects inside the test bucket and remove the bucket.

### 9. Verify Bucket Deletion
```bash
aws s3 ls
```
Purpose: Confirm that the test bucket has been removed.

## Learning Outcomes
- Learned to use AWS CloudShell.
- Verified AWS identity using STS.
- Managed S3 buckets using AWS CLI.
- Uploaded and verified files in S3.
- Retrieved EC2 instance information.
- Practiced AWS resource cleanup.

## Conclusion
Successfully completed AWS CLI hands-on practice using CloudShell and learned basic command-line operations for AWS services.
