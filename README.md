# AWS-ThabangT-learning-
AWS static website

<img width="989" height="650" alt="diagram aws" src="https://github.com/user-attachments/assets/8c9d6f33-9284-4965-a5f9-67733ef1328f" />


This project demonstrates how to deploy a web application on a cloud virtual machine using AWS services such as a custom VPC, EC2 instance, Security Groups, Route 53, and a domain name configuration.


AWS Services Used
Amazon Web Services
Amazon VPC
Amazon EC2
Amazon Route 53
AWS Certificate Manager
Elastic IP
Security Groups

Step 1: Create a Custom VPC
What is a VPC?

A VPC (Virtual Private Cloud) is a private network inside AWS where your cloud resources run securely.

Steps
Login to the AWS Console
Open the VPC Dashboard
Click “Create VPC”
Configure:
Name: learning-VPC
IPv4 CIDR: 10.0.0.0/16

Step 2: Create a Public Subnet

A subnet divides the VPC network into smaller sections.

Configuration
Setting	Value
Subnet Name	learning-Public-Sub-1a
CIDR Block	10.0.1.0/24
Availability Zone	Any

Enable:

Auto-assign Public IP = YES


Step 3: Create and Attach an Internet Gateway

The Internet Gateway allows internet access to your VPC.

Steps
Create Internet Gateway
Name it:
Project-IGW
Attach it to:
learning-VPC
Step 4: Configure Route Tables

Route tables control traffic routing.

Add Route
Destination	Target
0.0.0.0/0	Internet Gateway

Associate the route table with the public subnet.

Step 5: Create Security Groups

Security Groups act as firewalls for EC2 instances.
Inbound Rules
Type	Port	Source
SSH	22	My IP
HTTP	80	Anywhere
HTTPS	443	Anywhere
Purpose
SSH → Remote server access
HTTP → Website access
HTTPS → Secure encrypted traffic

Step 6: Launch an EC2 Instance
Configuration
Setting	Value
AMI	Ubuntu Server
Instance Type	t2.micro
Network	learning-VPC
Subnet	learning-Public-Subnet
Security Group	learning-SG
Key Pair

Create or select an SSH key pair for secure login.

Step 7: Connect to the Server Using SSH
Using Linux / Mac
ssh -i mykey.pem ubuntu@<PUBLIC-IP>
Using Windows PuTTY
Open PuTTY
Enter Public IP
Load .ppk key
Connect
<img width="859" height="557" alt="ssh" src="https://github.com/user-attachments/assets/ae64fbfb-6863-4f70-9452-d3793b79a183" />

Step 8: Update the Server
sudo apt update && sudo apt upgrade -y

Step 9: Install Web Server
cd /var/www/html
sudo nano index.html
Step 10: Deploy the Web Application



Step 11: Configure Domain Name
Buy a Domain

You can purchase domains from providers like:

Namecheap
GoDaddy

Example domain:

tharonglabs.com

Step 12: Configure Route 53
Steps
Open Route 53
Create Hosted Zone
Add an A Record
Record Type	Value
A Record	EC2 Public IP
Step 13: Configure HTTPS SSL Certificate

Use:

sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx

tharonglabs.com

This enables secure HTTPS access.

<img width="1904" height="981" alt="secure website" src="https://github.com/user-attachments/assets/ed5dbcda-48c6-43fa-aadb-5d57b3e6f839" />





