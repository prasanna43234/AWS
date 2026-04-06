Creating a **VPC (Virtual Private Cloud)** in Amazon Web Services is a fundamental step in cloud networking. I’ll explain it in a **very simple, step-by-step way** so it’s easy to understand.

---

# 🌐 What is a VPC? (Simple)

A **VPC** is your **private network inside AWS**, just like your home network but in the cloud.

* You control:

  * IP address range
  * Subnets
  * Routing
  * Security

---

# 🛠️ Step-by-Step: Create VPC in AWS

## ✅ Step 1: Login to AWS Console

* Go to: [https://console.aws.amazon.com/](https://console.aws.amazon.com/)
* Login with your credentials

---

## ✅ Step 2: Open VPC Dashboard

* Search for **VPC** in the top search bar
* Click on **VPC Dashboard**

---

## ✅ Step 3: Create VPC

* Click **Create VPC**
* Select:
  👉 **VPC only** (manual setup – best for learning)

### Fill details:

* **Name tag** → `MyVPC`
* **IPv4 CIDR block** → `10.0.0.0/16`
  (This gives ~65,000 IPs)

👉 Click **Create VPC**

---

## ✅ Step 4: Create Subnets

Subnets divide your VPC into smaller networks.

Go to **Subnets → Create subnet**

### Create 2 subnets:

### 🔹 Public Subnet

* Name → `Public-Subnet`
* VPC → Select your VPC
* CIDR → `10.0.1.0/24`

### 🔹 Private Subnet

* Name → `Private-Subnet`
* CIDR → `10.0.2.0/24`

👉 Click **Create subnet**

---

## ✅ Step 5: Create Internet Gateway (IGW)

This allows internet access.

* Go to **Internet Gateways**
* Click **Create internet gateway**
* Name → `MyIGW`
* Click **Create**

### Attach IGW to VPC

* Select IGW → **Attach to VPC**
* Choose your VPC

---

## ✅ Step 6: Create Route Table

Route table controls traffic.

* Go to **Route Tables**
* Click **Create route table**
* Name → `Public-RT`
* Select your VPC

---

## ✅ Step 7: Add Internet Route

* Select route table → **Edit routes**
* Add:

  * Destination → `0.0.0.0/0`
  * Target → Internet Gateway (MyIGW)

👉 Save

---

## ✅ Step 8: Associate Public Subnet

* Go to **Subnet associations**
* Select **Public Subnet**

👉 Now this subnet has internet access

---

## ✅ Step 9: Enable Auto-Assign Public IP

* Go to **Subnets**
* Select Public Subnet
* Click **Edit settings**
* Enable:
  ✔ Auto-assign public IPv4

---

## ✅ Step 10: Launch EC2 Instance (Test)

* Go to **EC2**
* Launch instance in **Public Subnet**
* Assign:

  * Public IP
  * Security group (allow SSH/HTTP)

👉 Now you can connect from internet

---

# 🔐 Optional (Advanced Step): NAT Gateway for Private Subnet

If you want **private subnet internet (outgoing only)**:

* Create NAT Gateway in Public Subnet
* Update Private Route Table:

  * Route → NAT Gateway

---

# 📊 Final Architecture (Simple View)

```
VPC (10.0.0.0/16)
│
├── Public Subnet (10.0.1.0/24)
│     ├── EC2 (with public IP)
│     └── Internet Gateway
│
└── Private Subnet (10.0.2.0/24)
      └── EC2 (no public IP)
```

---

# 🎯 Key Concepts (Easy)

* **VPC** → Your network
* **Subnet** → Small network inside VPC
* **IGW** → Internet access
* **Route Table** → Traffic rules
* **NAT** → Private internet access

---

# 💡 Real-Time Tip (DevOps)

In real projects:

* Use **2 public + 2 private subnets** (high availability)
* Place:

  * Public → Load Balancer
  * Private → App + DB
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/e06b7209-f943-48fd-b5f9-5bc679a6772b" />



