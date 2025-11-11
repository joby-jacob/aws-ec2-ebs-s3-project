
# AWS EC2 Website + EBS + S3 Backup

![AWS](https://img.shields.io/badge/AWS-EC2%20|%20EBS%20|%20S3-orange?logo=amazon-aws)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-blue?logo=linux)
![Web Server](https://img.shields.io/badge/Nginx-Active-brightgreen?logo=nginx)
![Status](https://img.shields.io/badge/Project-Completed-success)

This project demonstrates hosting a web application on AWS EC2 with persistent storage using EBS and automated backups to S3. It includes secure IAM role configuration, storage setup, and web server configuration.




# AWS EC2 Website with EBS Persistent Storage and S3 Backup

## Overview

This project demonstrates deploying a simple website using AWS EC2 with persistent storage using EBS and automated backup to S3. It includes setting up an IAM role for secure access, configuring Nginx to serve web content, and syncing the site's content to S3.

## Architecture

EC2 (Ubuntu) → Nginx → EBS Mounted Storage → S3 Backup

## Prerequisites

* AWS account
* EC2 instance running Ubuntu
* Security Group allowing SSH (22) and HTTP (80)
* Key pair for SSH access

## Architecture Diagram

![Architecture Diagram](aws_ec2_ebs_s3_architecture.png)


## Steps

### 1. Launch EC2 & Connect

```
chmod 400 Ubuntu.pem
ssh -i Ubuntu.pem ubuntu@<EC2_PUBLIC_IP>
```

### 2. Install Nginx

```
sudo apt update && sudo apt install -y nginx
sudo systemctl enable --now nginx
```

Edit the default index page:

```
echo "Hello, I am Joby. This website is running on AWS EC2." | sudo tee /var/www/html/index.html
```

### 3. Create and Attach an EBS Volume

1. Create volume (gp3, 8GB) in the SAME availability zone as the EC2 instance.
2. Attach volume to instance as `/dev/sdf` (will appear as `/dev/nvme1n1`).

### 4. Format and Mount the Volume

```
lsblk
sudo mkfs -t ext4 /dev/nvme1n1
sudo mkdir -p /webdata/html
sudo mount /dev/nvme1n1 /webdata
```

### 5. Make Mount Persistent

```
sudo blkid /dev/nvme1n1
```

Add entry to `/etc/fstab`:

```
UUID=<PASTE_UUID> /webdata ext4 defaults,nofail 0 2
```

### 6. Move Website File Storage

```
sudo rsync -av /var/www/html/ /webdata/html/
sudo sed -i 's|root /var/www/html;|root /webdata/html;|' /etc/nginx/sites-available/default
sudo systemctl reload nginx
```

### 7. Install AWS CLI v2

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

### 8. Create S3 Bucket

Name example:

```
projecta-web-backup-joby
```

### 9. Create and Attach IAM Role

* IAM → Roles → Create Role → EC2
* Add `AmazonS3FullAccess`
* Name: `projectA-ec2-s3-role`
* Attach role to EC2 instance.

### 10. Backup Website to S3

```
aws s3 sync /webdata/html s3://projecta-web-backup-joby
```

Verify in AWS S3 Console.

## Challenges & Learning Notes

* Nitro EC2 instances detect attached EBS volumes as `/dev/nvme1n1` instead of `/dev/xvdf`.
* AWS CLI must be installed manually on Ubuntu 24 due to package repository changes.
* Cannot detach the root EBS volume while the instance is running.
* Always match EBS volume AZ to EC2 instance AZ.

## Conclusion

This project reinforces practical AWS cloud administration and DevOps concepts including storage provisioning, secure authentication, service configuration, and data backup.

## Tools Used

* AWS EC2, EBS, S3, IAM
* Linux (Ubuntu)
* AWS CLI v2
* Nginx Web Server

## Author

Joby Jacob
