# AWS Website Hosting with EC2, S3, ALB, IAM

Host a modern, scalable website on AWS using EC2 instances, S3 for storage, secure IAM roles, and an Application Load Balancer for high availability.

---

## Features

- Deploy highly available EC2 instances behind an Application Load Balancer
- Secure static file delivery using private S3 buckets
- Use IAM roles for controlled and secure access between services
- Granular firewall configuration with Security Groups
- Automated instance provisioning with user-data scripts

---

## Architecture Overview

The solution hosts a web application on multiple EC2 instances distributed across different availability zones. An Application Load Balancer routes inbound HTTP traffic for high availability. Static resources like images are stored in an S3 bucket, accessible only via IAM roles attached to the EC2 instances. The setup ensures secure, reliable, and easily scalable web hosting on AWS.

- Application Load Balancer (ALB) distributes traffic across 2+ EC2 instances
- EC2 instances retrieve static files from a private S3 bucket using IAM roles
- Security Groups restrict access to only necessary traffic (HTTP, SSH)
- Infrastructure is automated to minimize manual steps and errors

---

## Setup Instructions

1. **S3 Bucket Configuration**
   - Create a private S3 bucket and upload static files.
   - Block all public access settings.
2. **IAM Role Setup**
   - Create an IAM role with S3 read-only access.
   - Attach this role to your EC2 instance profile.
3. **Security Groups**
   - Configure one group for HTTP (port 80) and SSH (port 22, your IP only).
4. **EC2 Launch**
   - Launch 2+ EC2 instances using Amazon Linux.
   - Attach IAM role and set up user-data script to install `nginx` and copy assets from S3.
5. **Application Load Balancer**
   - Attach to public subnets in at least two availability zones.
   - Link your EC2 instances as targets.
6. **Test**
   - Access the ALB DNS URL. You should see the demo site with images fetched securely from S3.

---

> For questions or collaborations, reach out via the social links below.

<p align="center">
  <a href="https://github.com/ShaikhAteeb02">
    <img src="https://img.shields.io/badge/GitHub-Profile-informational?style=for-the-badge&logo=github&logoColor=white&color=181717" alt="GitHub"/>
  </a>
  <a href="https://www.linkedin.com/in/ateeb-ahmed-shaikh-932234192/">
    <img src="https://img.shields.io/badge/LinkedIn-Profile-blue?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
</p>
