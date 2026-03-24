# Project-4:-

# Infrastructure Drift Detection & Auto Remediation using Terraform & AWS

## Project Overview:

This project implements **automatic drift detection and remediation** in AWS infrastructure using Terraform, AWS Lambda, AWS Config, and EventBridge.

The goal is to ensure that any **manual changes (drift)** made in the AWS Console are automatically detected and reverted to the **approved Terraform state**.

---

## Objective:

* Detect infrastructure drift
* Automatically fix unauthorized changes
* Maintain infrastructure consistency

---

## Architecture Diagram:
![Architecture](images/architecture.png)

---

## Technologies Used:

* Terraform
* AWS Lambda
* AWS Config
* EventBridge (Scheduler)
* CloudWatch Logs

---

## Infrastructure Setup (Terraform):

The following resources are created using Terraform:

* EC2 Instance
* Security Group (Port 22 allowed)
* S3 Bucket

---

## Drift Simulation:

Manual changes were introduced to simulate drift:

* Added **Port 80 (0.0.0.0/0)** in Security Group 
* Changed EC2 Tag from `Drift-EC2` → `Hacked-EC2` 

---

## Drift Detection:

Drift is detected using **AWS Config Rule**:

* Rule Name: `restricted-ssh`
* Detects non-compliant security configurations

---

## Auto Remediation:

A Lambda function is triggered using EventBridge (Scheduled every 5 minutes):

### Actions performed:

* Removes unauthorized **Port 80** rule
* Restores EC2 tag to **Drift-EC2**

---

## Workflow:

```
Manual Change (Drift)
        ↓
AWS Config Detects
        ↓
EventBridge Schedule Trigger
        ↓
Lambda Executes
        ↓
Infrastructure Restored
```

---

## Logging:

All actions are logged in **CloudWatch Logs**:

* Drift detection logs
* Security group fix logs
* Tag restoration logs

---

## Screenshots:

### 1. Infrastructure Created:
Instance:
![Instance](images/Instance-create.png)
Security Group:
![SG](images/SG-create.png)
s3:
![s3](images/S3-create.png)

### 2. Before Drift:
Tag Name:
![Tag](images/before-drift-tag.png)
Security Group:
![SG](images/before-drift-sg.png)

### 3. Drift Introduced:
Add Port 80:
![SG](images/SG.png)
Add tag:
![Tag](images/Manage-tag.png)

### 4. AWS Config Detection:
Non-Compliant:
![Non-Compliant](images/Non-Complient.png)

### 5. Lambda Execution:
Lambda:
![Lambda](images/Lambda.png)

### 6. EventBridge Schedule:
Schedule:
![Event](images/Event.png)

### 7. CloudWatch Logs:
CloudWatch:
![Logs](images/CloudWatch.png)

### 8. After Remediation:
Tag Restore:
![Instance](images/Instance-create.png)
Removed Port 80:
![SG](images/Sg1.png)

### 9. Final Compliance:
![Compliant](images/Complient.png)

---

## Results:

* Drift successfully detected
* Unauthorized changes automatically removed
* Infrastructure restored to desired state

---

## Key Learnings:

* Importance of Infrastructure as Code (IaC)
* Handling configuration drift
* Automation using AWS Lambda
* Monitoring using CloudWatch

---

## Conclusion:

This project demonstrates how organizations can enforce **security and consistency** by combining Terraform with AWS native services to automatically detect and remediate infrastructure drift.

---

### Author: Supriya Jadhav
---
