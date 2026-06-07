# aws-terraform-ec2-project-
🚀 AWS Infrastructure Automation using Terraform
📌 Overview

This project provisions a complete AWS cloud infrastructure using Terraform (Infrastructure as Code). It automatically creates a secure and scalable environment including networking components and a web server.

🏗️ Architecture
Custom VPC
Public Subnet
Internet Gateway
Route Table
Security Group
EC2 Instance (Nginx Web Server)

⚙️ Technologies Used
Terraform
AWS (EC2, VPC, Subnets, IGW, Security Groups)
Linux (Amazon Linux 2)
Nginx Web Server

Infrastructure Components
Component	         Description
VPC	               Isolated virtual network
Subnet	           Public subnet for EC2
Internet Gateway	 Enables internet access
Route Table	       Routes traffic to internet
Security Group     Allows SSH (22) and HTTP (80)
EC2 instance       Hosts Nginx web server

🚀 How It Works
Terraform creates AWS networking (VPC, subnet, IGW)
EC2 instance is launched in public subnet
Security group allows SSH & HTTP access
user_data installs and starts Nginx automatically
Website is accessible via public IP

▶️ Deployment Steps
terraform init
terraform plan
terraform apply

🌐 Access Application

After deployment:

http://100.31.239.190

Security Group	Allows SSH (22) and HTTP (80)
EC2 Instance	Hosts Nginx web server
