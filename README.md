# AWS VPC Public / Private Subnet Demo

## 📌 Overview

This project demonstrates a basic AWS network architecture using:

* VPC
* Public Subnet
* Private Subnet
* Internet Gateway (IGW)
* Route Tables
* Public EC2
* Private EC2
* Bastion Host access

The goal of this project is to understand how public and private subnets work, how route tables control traffic, and how a private EC2 instance can be accessed through a public EC2 instance inside the same VPC.

---

## 🧾 概要

本プロジェクトでは、AWS上で以下のネットワーク構成を構築した。

* VPC
* Public Subnet
* Private Subnet
* Internet Gateway（IGW）
* Route Table
* Public EC2
* Private EC2
* Bastion Host経由の接続

本検証の目的は、Public / Private Subnet の違い、Route Table による通信制御、および Private EC2 へのアクセス方法を理解することである。

---

## 🏗 Architecture

```id="iqcskl"
Internet
   ↓
Internet Gateway
   ↓
Public Subnet
   └── Public EC2 (Bastion Host)
            ↓
         Private IP
            ↓
Private Subnet
   └── Private EC2
```

---

## ⚙️ Implementation Steps

1. Created a custom VPC
2. Created one public subnet and one private subnet
3. Created and attached an Internet Gateway to the VPC
4. Created route tables for public and private subnets
5. Added `0.0.0.0/0 -> IGW` route to the public route table
6. Associated the public subnet with the public route table
7. Associated the private subnet with the private route table
8. Launched a public EC2 instance with a public IP
9. Launched a private EC2 instance without a public IP
10. Connected to the private EC2 instance from the public EC2 instance using its private IP

---

## 🌐 Network Design

### Public Subnet

* Has a route to Internet Gateway
* Instances in this subnet can access the internet directly
* Public EC2 is placed here

### Private Subnet

* Does not have a route to Internet Gateway
* Instances in this subnet cannot be accessed directly from the internet
* Private EC2 is placed here

---

## 🔐 Security Group Notes

### Public EC2

* SSH (22): allowed
* HTTP (80): optional for testing

### Private EC2

* SSH (22): allowed only from within the VPC / bastion host path
* No public inbound access

---

## 🧪 Verification

### Verified successfully

* Public EC2 could be accessed directly
* Private EC2 could not be accessed directly from the internet
* Private EC2 could be accessed from the public EC2 using private IP

Example:

```bash id="b5nwi2"
ssh -i mykey.pem ec2-user@10.0.2.4
```

### Verified behavior

* Private EC2 had no public IP
* Browser-based EC2 Instance Connect was not available for the private EC2
* `ping google.com` from the private EC2 failed because outbound internet access was not configured yet

---

## ⚠️ Current Limitation

The private subnet instance cannot access the internet yet.

Reason:

```id="1guj8r"
No NAT Gateway is configured
```

This is expected behavior for a private subnet without outbound internet routing.

---

## 📚 Learnings

* Understood the difference between public and private subnets
* Learned how route tables determine internet access
* Understood the role of Internet Gateway
* Verified bastion host style access to private EC2
* Confirmed that private instances are isolated from direct public access

---

## 🚀 Next Step

The next step is to add:

* NAT Gateway
* Private route table update (`0.0.0.0/0 -> NAT Gateway`)
* Verification that the private EC2 can access the internet outbound

---

## 📸 Suggested Screenshots

* VPC overview
<img width="1596" height="736" alt="image" src="https://github.com/user-attachments/assets/e2852ba2-8f5a-4462-bac0-495e45645d85" />

* Subnet list
Public Subnet
<img width="1589" height="738" alt="image" src="https://github.com/user-attachments/assets/1cc7f7d6-45f7-4194-85ce-42d8ba13b3e1" />

Private Subnet
<img width="1619" height="716" alt="image" src="https://github.com/user-attachments/assets/b8bd97db-f88d-429b-a475-28855dc7503b" />

* Public route table
<img width="1581" height="564" alt="image" src="https://github.com/user-attachments/assets/cb6b51b8-e797-44a4-bbc6-4e8f3fddeabb" />

* Private route table
<img width="1572" height="501" alt="image" src="https://github.com/user-attachments/assets/d5bda212-3ace-4571-b23b-045bb7ad0fae" />

* Public EC2 instance details
<img width="1640" height="793" alt="image" src="https://github.com/user-attachments/assets/229b89c8-7458-4d20-8280-425bef927946" />

* Private EC2 instance details
<img width="1640" height="783" alt="image" src="https://github.com/user-attachments/assets/03f050a1-3e24-439a-878d-290497e5bae8" />

* SSH from public EC2 to private EC2
<img width="1194" height="515" alt="temp_1776928197577" src="https://github.com/user-attachments/assets/faa64cc0-d77c-4422-91dd-1879e9198b66" />

* `ping google.com` failed on private EC2,succuced on public EC2
<img width="1194" height="515" alt="temp_1776928197577" src="https://github.com/user-attachments/assets/c51871a1-0269-4fca-b241-acf1faa81976" />


<img width="1883" height="713" alt="temp_1776928251972" src="https://github.com/user-attachments/assets/6505b9fa-8bac-4fea-8b52-259819024c79" />



---

## 🧠 Summary

Built a basic AWS VPC architecture with public and private subnets, configured internet access for the public subnet, and verified bastion-host-based access to a private EC2 instance inside the same VPC.
