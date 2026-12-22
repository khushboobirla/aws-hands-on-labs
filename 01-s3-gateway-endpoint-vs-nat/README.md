# AWS Lab 01: Private EC2 to S3 Access — S3 Gateway VPC Endpoint (Best Practice) vs. NAT Gateway

## Objective
Demonstrate how a **private EC2 instance** (no public IP) can securely access **Amazon S3** using two approaches, highlighting the **recommended cost-optimized architecture**:
1. **Recommended (Free):** S3 Gateway VPC Endpoint (Traffic stays inside the AWS private network)
2. **Alternative (Paid):** NAT Gateway (Traffic routes via public internet path)

---

## Comparison: S3 Gateway Endpoint vs. NAT Gateway

| Feature | S3 Gateway VPC Endpoint (Best) | NAT Gateway |
| :--- | :--- | :--- |
| **Cost** | **Free** (No hourly or data processing charge) | Hourly charge + per-GB data processing fee |
| **Traffic Path** | Private Subnet → AWS Private Backbone → S3 | Private Subnet → NAT GW → IGW → Public S3 |
| **Route Table Entry** | `pl-xxxx` (S3 Prefix List) → `vpce-xxxx` | `0.0.0.0/0` → `nat-xxxx` |
| **Best Use Case** | High-volume S3/DynamoDB access & cost savings | General internet access (OS updates, external APIs) |

---

## Recommended Approach: S3 Gateway VPC Endpoint (Free)

### Architecture Diagram
```text
                       AWS Region: ap-south-1 (Mumbai)
  +-------------------------------------------------------------------+
  |  VPC: 10.0.0.0/16                                                 |
  |                                                                   |
  |  +--------------------------+      +---------------------------+  |
  |  |  Public Subnet           |      |  Private Subnet           |  |
  |  |                          |      |                           |  |
  |  |  [ Bastion EC2 ]         | SSH  |  [ Private EC2 ]          |  |
  |  |  (Has Public IP)         +----->|  (No Public IP)           |  |
  |  |                          | :22  |  + IAM Role (S3 Access)   |  |
  |  +------------+-------------+      +-------------+-------------+  |
  |               |                                  |                |
  |         [ Internet GW ]                 [ Private Route Table ]   |
  |               |                         pl-78a54011 -> vpce-...   |
  +---------------|----------------------------------|----------------+
                  |                                  |
            (Admin SSH)                  [ S3 Gateway VPC Endpoint ]
                                         (Free | Private AWS Network)
                                                     |
                                                     v
                                           [ Amazon S3 Bucket ]
                                            (file1, file2)
Proof Screenshots
Created a Gateway VPC Endpoint for com.amazonaws.ap-south-1.s3 after removing the NAT Gateway and releasing its Elastic IP:

Updated private route table (0.0.0.0/0 NAT route removed; S3 prefix list routed via vpce-...):

Uploaded file2 from Private EC2 terminal without a NAT Gateway:

S3 bucket confirming both file1 (via NAT) and file2 (via S3 Gateway Endpoint):

Alternative Approach: NAT Gateway (Paid)
Architecture Diagram
Plaintext
                       AWS Region: ap-south-1 (Mumbai)
  +-------------------------------------------------------------------+
  |  VPC: 10.0.0.0/16                                                 |
  |                                                                   |
  |  +--------------------------+      +---------------------------+  |
  |  |  Public Subnet           |      |  Private Subnet           |  |
  |  |                          |      |                           |  |
  |  |  [ Bastion EC2 ]         | SSH  |  [ Private EC2 ]          |  |
  |  |  (Has Public IP)         +----->|  (No Public IP)           |  |
  |  |                          | :22  |  + IAM Role (S3 Access)   |  |
  |  |  [ NAT Gateway ]         |      +-------------+-------------+  |
  |  |  (Paid + Elastic IP)     |<-------------------+                |
  |  +------------+-------------+     [ Private Route Table ]         |
  |               |                   0.0.0.0/0 -> nat-...            |
  |         [ Internet GW ]                                           |
  +---------------|---------------------------------------------------+
                  |
        (Via Public Internet)
                  |
                  v
         [ Amazon S3 Bucket ]
              (file1)
Proof Screenshots
Private route table configured to route 0.0.0.0/0 traffic through the NAT Gateway:

File uploaded (file1) and verified from the Private EC2 terminal:

S3 bucket confirming file1 upload via NAT Gateway:

Key Commands Used
Bash
# SSH from Bastion Host to Private EC2
chmod 400 vpcendpoint.pem
ssh -i vpcendpoint.pem ec2-user@<PRIVATE_IP>

# Create test files and upload to S3
touch file1
aws s3 cp file1 s3://<BUCKET_NAME>/

touch file2
aws s3 cp file2 s3://<BUCKET_NAME>/

# Verify objects in S3
aws s3 ls s3://<BUCKET_NAME>/
Cleanup Performed
Removed 0.0.0.0/0 NAT route & deleted NAT Gateway

Released associated Elastic IP

Terminated Bastion & Private EC2 instances

Emptied and deleted the S3 bucket

Deleted the VPC Endpoint after capturing screenshots
