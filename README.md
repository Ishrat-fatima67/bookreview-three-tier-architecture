# Book Review App — Production-Grade Three-Tier Architecture on AWS

A production-ready deployment of the **Book Review App** (Next.js + Node.js + MySQL) on AWS using a secure, highly available **three-tier architecture**. The application is split into isolated Web, App, and Database tiers across multiple Availability Zones, fronted by public and internal Application Load Balancers, with Multi-AZ RDS and a read replica for resilience.

---

## 🌐 Live Application

- **URL:** `http://<PUBLIC_ALB_DNS>`
- **Status:** ✅ Working / ⚠️ Partially working *(update as applicable)*

---

## 📐 Architecture Overview

```
                                    ┌────────────────────────── VPC: 10.0.0.0/16 ──────────────────────────┐
                                    │                                                                        │
   Internet ──► Public ALB ─────────┼──► Web Tier (Next.js + Nginx, port 80)                                │
                                    │      AZ-A: 10.0.1.0/24   |   AZ-B: 10.0.2.0/24   (public subnets)     │
                                    │                                                                        │
                          Internal ALB ──► App Tier (Node.js/Express, port 3001/3010)                       │
                                    │      AZ-A: 10.0.11.0/24  |   AZ-B: 10.0.12.0/24  (private subnets)    │
                                    │                                                                        │
                                    │      DB Tier: RDS MySQL (Multi-AZ + Read Replica), port 3306           │
                                    │      AZ-A: 10.0.21.0/24  |   AZ-B: 10.0.22.0/24  (private subnets)    │
                                    │                                                                        │
                                    └────────────────────────────────────────────────────────────────────────┘
```

**Traffic flow:** Internet → Public ALB → Web Tier (EC2/Nginx/Next.js) → Internal ALB → App Tier (EC2/Node.js) → RDS MySQL (Multi-AZ + Read Replica)

---

## 🛠️ Tech Stack

- **Frontend:** Next.js, served via Nginx on port 80
- **Backend:** Node.js / Express, port 3001 (App Tier)
- **Database:** Amazon RDS for MySQL (Multi-AZ, with Read Replica)
- **Load Balancing:** Public ALB (Web Tier), Internal ALB (App Tier)
- **Networking:** Custom VPC, 6 subnets across 2 AZs, security groups for tier isolation
- **OS:** Ubuntu (EC2)

---

## 📋 Infrastructure Details

### 1. VPC & Subnet Layout (10.0.0.0/16)

| Tier | AZ-A | AZ-B | Type |
|---|---|---|---|
| Web Tier | `10.0.1.0/24` | `10.0.2.0/24` | Public |
| App Tier | `10.0.11.0/24` | `10.0.12.0/24` | Private |
| DB Tier | `10.0.21.0/24` | `10.0.22.0/24` | Private |

> See `ip-calculation-sheet.xlsx` for full CIDR breakdown.

Other networking components:
- Internet Gateway attached to VPC
- Public route table → IGW (Web Tier subnets)
- NAT Gateway for outbound internet access from private subnets (no Elastic IPs assigned to EC2 instances)
- Private route tables for App and DB tier subnets

### 2. Security Groups

| SG | Inbound Rules |
|---|---|
| **Web Tier SG** | HTTP (80) from Public ALB; SSH (22) restricted as needed |
| **App Tier SG** | Port 3001/3010 from Web Tier SG / Internal ALB only |
| **DB Tier SG** | MySQL (3306) from App Tier SG only |

### 3. Load Balancers

| ALB | Scheme | Routes Traffic To |
|---|---|---|
| **Public ALB** | Internet-facing | Web Tier EC2 instances (port 80) |
| **Internal ALB** | Internal | App Tier EC2 instances (port 3001/3010) |

### 4. RDS MySQL

- Engine: MySQL
- Deployment: Multi-AZ with automatic failover
- Read Replica: enabled for read scaling
- Location: DB Tier private subnets (DB Subnet Group spanning both AZs)
- Access: only from App Tier SG on port 3306

---

## 🚀 Deployment Steps

### 1. Provision Networking
- Create VPC `10.0.0.0/16`
- Create 6 subnets (2 per tier, across 2 AZs) per the IP calculation sheet
- Attach Internet Gateway, configure public route table
- Create NAT Gateway for private subnet outbound access
- Create and associate route tables for all subnets

### 2. Create Security Groups
- Web Tier SG, App Tier SG, DB Tier SG (rules as above)

### 3. Deploy Database Layer
- Create DB Subnet Group across DB tier subnets
- Launch RDS MySQL with Multi-AZ enabled
- Create a Read Replica
- Note the writer endpoint and reader endpoint

### 4. Deploy App Tier (Node.js)
- Launch EC2 (Ubuntu) instances in App Tier private subnets
- Install Node.js, clone backend repo, install dependencies
- Configure `.env` with RDS endpoint, credentials, and DB name
- Run backend on port 3001/3010
- Register instances with the Internal ALB target group

### 5. Deploy Web Tier (Next.js)
- Launch EC2 (Ubuntu) instances in Web Tier public subnets
- Install Node.js, Nginx, clone frontend repo, build the Next.js app
- Configure Nginx to serve the app on port 80 and proxy API calls to the Internal ALB DNS
- Register instances with the Public ALB target group

### 6. Validate End-to-End
- Access the app via the Public ALB DNS
- Confirm frontend loads, API calls succeed via Internal ALB
- Verify backend connects to RDS and reads/writes work correctly
- Test failover behavior (Multi-AZ) and read replica connectivity

---

## ✅ Verification Checklist

| Check | Status |
|---|---|
| VPC with 6 subnets across 2 AZs created | ✅ / ❌ |
| Internet Gateway & NAT Gateway configured | ✅ / ❌ |
| Security groups enforce tier isolation | ✅ / ❌ |
| Public ALB routes to Web Tier | ✅ / ❌ |
| Internal ALB routes to App Tier | ✅ / ❌ |
| App Tier not publicly accessible | ✅ / ❌ |
| RDS Multi-AZ + Read Replica running in private subnets | ✅ / ❌ |
| No Elastic IPs used on EC2 instances | ✅ / ❌ |
| App reachable via Public ALB DNS | ✅ / ❌ |
| End-to-end DB connectivity verified | ✅ / ❌ |

---

## 📸 Screenshots

> Add screenshots to `/screenshots`.

- VPC & subnet layout: `screenshots/vpc-subnets.png`
- Security groups: `screenshots/security-groups.png`
- Public & Internal ALB configuration: `screenshots/albs.png`
- EC2 instances (Web & App tiers): `screenshots/ec2-instances.png`
- RDS Multi-AZ & Read Replica: `screenshots/rds-multiaz.png`
- Application running via ALB DNS: `screenshots/app-running.png`

---

## 🔐 Configuration (Masked)

```env
# App Tier .env
DB_HOST=<rds-writer-endpoint>
DB_READ_HOST=<rds-read-replica-endpoint>
DB_USER=admin
DB_PASSWORD=********
DB_NAME=bookreview
DB_PORT=3306
PORT=3001

# Web Tier (Next.js)
NEXT_PUBLIC_API_URL=http://<internal-alb-dns>
```

---

## 🧩 Challenges Faced & Solutions

| Challenge | Solution |
|---|---|
| Example: App Tier had no internet access for `npm install` | Configured NAT Gateway in public subnet with route from private subnets |
| Example: Internal ALB health checks failing | Adjusted App Tier SG to allow traffic from ALB SG on the correct port |
| Example: RDS connection timeout from App Tier | Fixed DB Tier SG to reference App Tier SG, not a CIDR block |

---

## 🧠 What I Learned

*(Short reflection on designing and deploying a multi-tier, multi-AZ architecture, isolating tiers with security groups, working with internal vs. public load balancers, and configuring RDS for high availability.)*

---

## 📂 Repository Structure

```
.
├── frontend/                  # Next.js app (Web Tier)
├── backend/                   # Node.js/Express API (App Tier)
├── ip-calculation-sheet.xlsx
├── README.md
└── screenshots/
```

---

## 📚 References

- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [AWS Application Load Balancer Documentation](https://docs.aws.amazon.com/elasticloadbalancing/)
- [AWS RDS Multi-AZ & Read Replicas](https://docs.aws.amazon.com/rds/)
- [Next.js Documentation](https://nextjs.org/docs)
