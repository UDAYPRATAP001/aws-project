# Student Portal — AWS Infrastructure Setup

Screenshots and configuration reference for deploying and wiring up the **Student Portal** infrastructure on AWS in the **US East (N. Virginia) `us-east-1`** region[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span).

## Architecture Overview

* **Compute (EC2):** Running `t3.micro` instance named `Student-Portal-Server` (`i-09645767d96e9398f`) in `us-east-1a` with public IP `44.202.198.233`, private IP `10.0.13.91`, and security group `sg-0f6884c23085bb435` (`launch-wizard-4`)[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span).
* **Storage (EBS):** Volume `vol-0ccbe5f497a4d6d81` with initialization completed, status `Okay`, and I/O enabled[span_18](start_span)[span_18](end_span).
* **Object Storage (S3):** General purpose bucket `student-portal-nikhil-2026` in `us-east-1` containing `New Text Document.txt` (`263.0 B`)[span_19](start_span)[span_19](end_span).
* **Identity & Access (IAM):** Role `StudentPortalEC2Role` attached to the EC2 instance with the AWS-managed `AmazonS3ReadOnlyAccess` policy[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span).
* **Networking (VPC):** Custom VPC `StudentPortal-VPC-vpc` (`vpc-0b16194371b1b8924`) with CIDR `10.0.0.0/16`, DNS hostnames and DNS resolution enabled, main route table `rtb-0b1de30db0e731606`, and main network ACL `acl-0a6f2d5940f6e5272`[span_22](start_span)[span_22](end_span).

## What Is Included in the Screenshots

* **S3 Object Overview:** Bucket `student-portal-nikhil-2026`, object `New Text Document.txt`, S3 URI, ARN, and Object URL[span_23](start_span)[span_23](end_span).
* **EC2 Instance Details:** Instance state (`Running`), `3/3 checks passed`, `t3.micro` type, and IPv4/DNS details[span_24](start_span)[span_24](end_span).
* **EC2 Security & Metadata:** Associated IAM role (`StudentPortalEC2Role`), security group, and launch timestamp[span_25](start_span)[span_25](end_span).
* **EBS Volume Status:** Volume `vol-0ccbe5f497a4d6d81` status checks, initialization state, and I/O status[span_26](start_span)[span_26](end_span).
* **IAM Role Permissions:** `StudentPortalEC2Role` summary, ARN, instance profile ARN, and `AmazonS3ReadOnlyAccess` policy[span_27](start_span)[span_27](end_span).
* **VPC Details:** `StudentPortal-VPC-vpc` configuration, IPv4 CIDR `10.0.0.0/16`, subnets count, and route tables count[span_28](start_span)[span_28](end_span).
*# aws-project
AWS cloud setup for the student portal featuring a t3. micro EC2 instance(Student portal server),an S3bucket an IAM role with Amazon S3 Read only access, an EBS Volvme, and a customer VPC.
