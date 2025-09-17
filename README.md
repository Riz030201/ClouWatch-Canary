# Manual Guide: Create CloudWatch Canary with Alarm, SNS, X-Ray, EIP & S3 Gateway Endpoints

This guide walks you through manually creating an AWS CloudWatch Canary in the AWS Console, configuring an alarm to notify your SNS topic **My-Topic**, enabling X-Ray tracing, and using both an Elastic IP (EIP) and S3 Gateway endpoints. The EIP subnet will not have a route to the Internet Gateway (IGW). The canary will run inside your VPC/subnet and monitor the URL:  
**https://s3.us-east-1.amazonaws.com/omrconsultingllc.com/index.html**

---

## Prerequisites

- AWS account with permissions for CloudWatch, IAM, SNS, VPC, and X-Ray.
- Existing SNS topic named **My-Topic**.
- VPC with:
  - Subnet associated with an EIP (no IGW route).
  - S3 Gateway endpoint enabled.
- IAM role for CloudWatch Canary with required permissions.

---

## Steps

### 1. Verify/Create SNS Topic

- Go to **SNS > Topics**.
- Ensure a topic named **My-Topic** exists.
- Note the ARN (e.g., `arn:aws:sns:us-west-2:<ACCOUNT_ID>:My-Topic`).

### 2. Configure VPC & Subnet

- Go to **VPC > Subnets**.
- Ensure your subnet has an **EIP** attached (for NAT or direct assignment).
- Remove any route to IGW in the subnet's route table.
- Go to **VPC > Endpoints**.
- Create endpoint for `com.amazonaws.us-east-1.s3`.
- Select your VPC and subnet.
- Enable private DNS.

### 3. Create IAM Role for Canary

- Go to **IAM > Roles**.
- Create a role with the **CloudWatchSyntheticsFullAccess** policy.
- Attach trust relationship for `synthetics.amazonaws.com`.
- Add permissions for X-Ray and S3 access.

### 4. Create CloudWatch Canary

- Go to **CloudWatch > Synthetics > Canaries**.
- Click **Create Canary**.
- Fill in:
  - **Name:** `dfs-demo-canary`
  - **Script:**  
    *[Place your canary script here. For example, use the Heartbeat blueprint and set the canary to access your target URL.]*  
    - Target URL: `https://s3.us-east-1.amazonaws.com/omrconsultingllc.com/index.html`
  - **Schedule:** every **1 minute** (changed from default; can be updated anytime from the AWS Console).
  - **VPC settings:**
    - Select your VPC and subnet (with EIP, no IGW route).
    - Select security group.
    - Enable **S3 Gateway endpoint**.
  - **IAM Role:** Select the role created above.
  - **Enable X-Ray Tracing:** Check the box.
  - **S3 Bucket for Artifacts:**  
    By default, CloudWatch Synthetics will automatically create an S3 bucket for storing canary artifacts if you do not specify one.  
    Ensure the IAM role for the canary has permissions to write to this bucket.  
    In this guide, select the automatically created bucket:  
    `cw-syn-results-<ACCOUNT_ID>-us-east-1/canary/us-east-1/dfs-demo-canary-b0c-c184fbff9bdc`

### 5. Create CloudWatch Alarm

- After canary creation, go to its details page.
- Under **Alarms**, click **Create Alarm**.
- Set condition (e.g., failed runs > 0).
- **Alarm period:** set to **1 minute** (changed from default; can be updated anytime from the AWS Console).
- **Action:** Select **Send notification to SNS topic** and choose **My-Topic**.

### 6. Test & Verify

- Confirm canary runs successfully from within your VPC/subnet.
- Check X-Ray traces in **AWS X-Ray**.
- Trigger a failure and verify SNS notification is sent to **My-Topic**.

---

## Notes

- The canary run schedule and alarm period are set to **1 minute** for faster monitoring and alerting. You can update these values from the AWS Console as needed.
- The subnet with EIP must not have a default route (`0.0.0.0/0`) to IGW.
- S3 Gateway endpoint allows canary to access S3 privately.
- X-Ray tracing provides distributed trace data for canary runs.
- SNS topic **My-Topic** will receive alarm notifications.
- Canary will monitor:  
  `https://s3.us-east-1.amazonaws.com/omrconsultingllc.com/index.html` from inside your VPC.

---

## Relevance & Test Cases

### 1. Canary with EIP and IGW

- **VPC/Subnet:** Subnet with EIP and a route to IGW.
- **Security Group Rules:**
  - Outbound HTTPS (TCP 443) to `0.0.0.0/0` (for S3 and X-Ray).
  - Outbound DNS (UDP 53) to VPC DNS resolver.
- **Behavior:** Canary can access public endpoints (S3, X-Ray) via IGW.

### 2. Canary with EIP, No IGW, and S3 Gateway Endpoint

- **VPC/Subnet:** Subnet with EIP, no route to IGW, and S3 Gateway endpoint enabled.
- **Security Group Rules:**
  - Outbound HTTPS (TCP 443) to S3 Gateway endpoint CIDR (usually VPC CIDR).
  - Outbound HTTPS (TCP 443) to X-Ray endpoint (AWS public IPs or VPC endpoint if available).
  - Outbound DNS (UDP 53) to VPC DNS resolver.
- **Behavior:** Canary accesses S3 privately via Gateway endpoint, and X-Ray via allowed outbound rules. No internet access.

---

## IAM Role Requirements

- Attach these policies:
  - `CloudWatchSyntheticsFullAccess`
  - `AWSXRayDaemonWriteAccess`
  - `AmazonS3FullAccess` (or restrict to only the artifact bucket)
- Trust relationship for `synthetics.amazonaws.com`
- Ensure write permissions to the S3 bucket for artifacts.

---

## References

- [AWS CloudWatch Synthetics Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)
- [AWS X-Ray Documentation](https://docs.aws.amazon.com/xray/index.html)
- [AWS VPC Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
