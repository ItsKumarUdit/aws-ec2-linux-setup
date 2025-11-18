# aws-ec2-linux-setup

# AWS EC2 Linux Setup & SSH Access Guide

This repository provides a complete, beginner-friendly guide on how to **launch a Linux Virtual Machine (EC2 Instance) in AWS** and **access it from a local Linux machine using SSH**.

---

## Overview

You will learn:

* How to launch a Linux EC2 instance on AWS
* How to create and use an SSH key pair
* How to configure security groups
* How to connect from a local Linux machine
* Basic post-login commands for Linux setup

This guide works for **Ubuntu**, **Amazon Linux**, **Debian**, **CentOS**, and other common AMIs.

---

## Architecture Diagram

```
[Local Linux Machine]  <-- SSH (Port 22) -->  [AWS EC2 Linux Instance]
                    Internet / AWS Network
```

---

##  1. Launching a Linux EC2 Instance

### Step 1: Open AWS EC2 Dashboard

AWS Console → EC2 → **Launch Instance

### Step 2: Choose an AMI

Recommended:

Amazon Linux 2
Ubuntu Server 22.04 LTS

### Step 3: Choose Instance Type

* `t2.micro` (Free-tier eligible)
* or `t3.micro`

### Step 4: Create a Key Pair

* Click Create new key pair
* Download the `.pem` file
* Keep it safe — you need it for SSH

### Step 5: Configure Security Group

Allow:

| Port | Protocol | Source  | Purpose    |
| ---- | -------- | ------- | ---------- |
| 22   | TCP      | Your IP | SSH Access |

> Recommended: Do NOT open port 22 to 0.0.0.0/0.

### **Step 6: Launch**

Click Launch Instance and note the **Public IPv4 address.

---

##  2. Prepare SSH Key on Local Linux Machine

Move the `.pem` file into your SSH directory:

```bash
mkdir -p ~/.ssh
mv ~/Downloads/my-key.pem ~/.ssh/
chmod 400 ~/.ssh/my-key.pem
```

---

##  3. Connect to EC2 Using SSH

Username depends on AMI:

| AMI Type       | SSH Username |
| -------------- | ------------ |
| Ubuntu         | `ubuntu`     |
| Amazon Linux 2 | `ec2-user`   |
| CentOS         | `centos`     |
| Debian         | `admin`      |

### SSH Command

```bash
ssh -i ~/.ssh/my-key.pem ubuntu@<PUBLIC_IP>
```

Replace `<PUBLIC_IP>` with the EC2 instance's public IP address.

Example:

```bash
ssh -i ~/.ssh/my-key.pem ec2-user@13.232.155.40
```

---

## 4. Basic Setup After Logging In

### Check OS version:

```bash
cat /etc/os-release
```

### Update system:

For Ubuntu:

```bash
sudo apt update && sudo apt upgrade -y
```

For Amazon Linux:

```bash
sudo yum update -y
```

Install essential tools:

```bash
sudo apt install -y git curl unzip
```

---

##  5. Troubleshooting

###  SSH: Permission Denied

* Wrong username
* Key not CHMOD 400
* Wrong IP in Security Group

###  Connection Timed Out

* Port 22 not open
* Instance in private subnet
* No public IP assigned

###  Key Pair Lost

AWS cannot recover a lost key.
You must create a new instance or attach the disk to another instance.

---

##  Summary

By following this guide, you can:

✔ Launch a Linux EC2 VM
✔ Securely access it via SSH from Linux
✔ Configure networking and security correctly
✔ Perform basic setup tasks

---

##  License

This project is released under MIT License.
