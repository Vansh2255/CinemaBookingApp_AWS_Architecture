# AWS Architecture for Cinema Booking App
## Original Design, Constraints, and Why We Could Not Proceed

**Date:** December 2026  
**Project:** Cinema Booking Application  
**Repository:** [CinemaBookingApp_AWS_Architecture](https://github.com/Vansh2255/CinemaBookingApp_AWS_Architecture)

---

## 1. Overview of the Original Architecture

The goal was to deploy the Cinema Booking application on AWS using a **fully private, production-grade architecture** with the following principles:

- **No public exposure** of backend resources (EKS nodes, ALB, databases)
- **CloudFront** as the single public entry point
- Frontend served from a **private S3 bucket** using Origin Access Control (OAC)
- Backend traffic routed privately through **CloudFront VPC Origins** to an **Internal Application Load Balancer**
- All application workloads (including PostgreSQL and Redis) running inside **Amazon EKS** in private subnets
- Admin access via **Client VPN** (no Bastion host)
- Outbound internet access from private subnets via **NAT Gateway**

### High-Level Traffic Flow

```
Internet
   │
   ▼
Amazon CloudFront (Global Edge) + AWS WAF
   │
   ├── Path A: Frontend (/)
   │     └── Origin Access Control (OAC)
   │           └── Private S3 Bucket
   │
   └── Path B: Backend (/api/*)
         └── CloudFront VPC Origin (Private Connection)
               └── Internal ALB (Private Subnets)
                     └── EKS Service → Pods (Private Subnets)
                           ├── PostgreSQL (Pod + PVC)
                           └── Redis (Pod)
```

**Admin Access Path:**
```
Laptop → Client VPN → VPC → Private Resources (EKS API, Pods, EC2)
```

---

## 2. Detailed Component Breakdown

| Component                  | Purpose                                      | Network Placement     | Public Access |
|---------------------------|----------------------------------------------|-----------------------|---------------|
| **CloudFront**            | Global CDN + Single entry point              | AWS Edge              | Yes (only public component) |
| **AWS WAF**               | Protection against common web attacks        | Attached to CloudFront| —             |
| **Private S3 Bucket**     | Hosts frontend static files                  | Private               | No (OAC only) |
| **Origin Access Control** | Secure CloudFront → S3 access                | —                     | —             |
| **CloudFront VPC Origin** | Private connection from CloudFront to VPC    | —                     | —             |
| **Internal ALB**          | Routes traffic to EKS backend pods           | Private subnets       | No            |
| **Amazon EKS**            | Runs backend API, PostgreSQL, Redis          | Private subnets       | No            |
| **NAT Gateway**           | Outbound internet for private resources      | Public subnet         | —             |
| **Client VPN**            | Secure administrative access                 | VPC                   | —             |
| **EBS CSI Driver**        | Persistent storage for PostgreSQL            | —                     | —             |

---

## 3. Why We Could Not Proceed with This Architecture

### AWS Account Verification Failure

We were **unable to create the Amazon CloudFront distribution** because of an **AWS account verification failure**.

- AWS requires additional verification for certain services (especially CloudFront) on newer or unverified accounts.
- Despite multiple attempts, the account remained in a restricted state for CloudFront creation.
- Without CloudFront, the core design principle of having a **single public entry point** with private origins could not be implemented.

### Direct Impact

| Planned Component              | Status          | Reason                          |
|-------------------------------|-----------------|---------------------------------|
| CloudFront Distribution       | ❌ Blocked      | Account verification failure    |
| Origin Access Control (OAC)   | ❌ Blocked      | Depends on CloudFront           |
| CloudFront VPC Origins        | ❌ Blocked      | Depends on CloudFront           |
| Private S3 + CloudFront setup | ❌ Blocked      | Depends on CloudFront           |

---

## 4. Resulting Architecture Changes

Because CloudFront could not be created, we had to adapt the architecture:

### What Changed
- Removed CloudFront as the public entry point
- Removed Origin Access Control and VPC Origins
- Frontend is currently not served through the private S3 + CloudFront pattern
- Backend exposure strategy had to be reconsidered (temporary public access or alternative methods)

### What Remained
- EKS cluster in private subnets
- Internal ALB concept (via AWS Load Balancer Controller)
- PostgreSQL and Redis running as pods inside EKS
- NAT Gateway for outbound traffic
- Client VPN for admin access
- EBS CSI Driver for persistent volumes

---

## 5. Current Status Summary

| Area                    | Original Plan                  | Current Reality                          |
|-------------------------|--------------------------------|------------------------------------------|
| Public Entry Point      | CloudFront only                | Not possible (verification failure)      |
| Frontend Hosting        | Private S3 + OAC + CloudFront  | Blocked                                  |
| Backend Exposure        | CloudFront → Internal ALB      | Blocked                                  |
| Compute                 | EKS (private)                  | Implemented                              |
| Database & Cache        | Pods in EKS                    | Implemented (manifests ready)            |
| Admin Access            | Client VPN                     | Planned                                  |
| Persistent Storage      | EBS CSI Driver                 | Implemented                              |

---

## 6. Conclusion

The original architecture was a solid, secure, and production-ready design. However, due to **AWS account verification restrictions**, we were unable to create the CloudFront distribution — which was the central component enabling private origins.

As a result, the project had to proceed with a modified architecture focused on the components that could be successfully deployed (EKS, Internal ALB controller, storage, and application manifests).

This document serves as a record of the intended design and the constraint that prevented its full implementation.

---

**Document Owner:** Vansh  
**Last Updated:** December 21, 2026
