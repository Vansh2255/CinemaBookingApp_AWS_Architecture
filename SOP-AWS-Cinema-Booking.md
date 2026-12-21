# SOP: How to Build the Cinema Booking Application on AWS

**Region used:** ap-southeast-2 (Sydney)  
**VPC:** LEETAM-VPC (`vpc-00755b9302920c20d`)  
**EKS Cluster:** LEETAM-EKS  
**Admin Access:** Client VPN + Linux EC2 with Private IP only  
**Frontend:** S3 static website (`leetams3bucket`)  
**Backend Image:** Private ECR (`leetam-ecr-cinema-booking`)

---

## What We Are Building

We are hosting a movie ticket booking website with these parts:

1. **Frontend** — The website the user sees in the browser. Hosted on Amazon S3 as a static website.
2. **Backend** — The server that handles login, movies, bookings, etc. Runs inside Amazon EKS.
3. **Database** — PostgreSQL. Runs as a pod inside EKS with a persistent EBS volume.
4. **Cache** — Redis. Runs as a pod inside EKS.
5. **Load Balancer** — An internal Application Load Balancer that sits in front of the backend.

All application workloads (backend, database, cache, EKS nodes) run in **private subnets** and have no public IP addresses.  
Administration is done through **Client VPN** connected to a Linux EC2 instance that also has only a private IP.

---

## 1. Networking Foundation (VPC)

### Components

| Resource              | Purpose                                      | Internet Access                  |
|-----------------------|----------------------------------------------|----------------------------------|
| VPC `LEETAM-VPC`      | Isolated private network                     | -                                |
| Public Subnet         | NAT Gateway only                             | Via Internet Gateway             |
| Private Subnets (2+)  | EKS nodes, pods, and Admin EC2               | Via NAT Gateway (outbound only)  |
| Internet Gateway      | Public subnet connectivity                   | Yes                              |
| NAT Gateway           | Outbound internet for private subnets        | Outbound only                    |
| Client VPN Endpoint   | Secure admin access into the VPC             | -                                |

### Steps

1. Create VPC `LEETAM-VPC` with CIDR `10.0.0.0/16`.
2. Create:
   - One public subnet (for NAT Gateway).
   - At least two private subnets in different Availability Zones (for EKS and the admin EC2).
3. Create and attach an Internet Gateway.
4. Create a NAT Gateway in the public subnet.
5. Route tables:
   - Public subnet: `0.0.0.0/0` → Internet Gateway.
   - Private subnets: `0.0.0.0/0` → NAT Gateway.
6. Tag the private subnets:
   - `kubernetes.io/role/internal-elb = 1`
   - `kubernetes.io/cluster/LEETAM-EKS = shared`

---

## 2. Client VPN + Private Admin EC2

### Why this design
We do **not** give the admin machine a public IP. Access is only through AWS Client VPN.

### Client VPN
1. Create a Client VPN endpoint in the VPC.
2. Associate it with the private subnet(s).
3. Configure authentication (certificate-based, as we prepared earlier).
4. Add authorization rules so VPN clients can reach the VPC CIDR.
5. Download the Client VPN configuration file and connect from your local machine.

### Admin Linux EC2 (Private IP only)

1. Launch an Amazon Linux 2023 EC2 instance.
2. Place it in a **private subnet**.
3. **Do not** assign a public IP.
4. Attach the IAM role `LeetamIAMRoleforLinuxVM` (permissions for SSM + EKS).
5. Security group: allow SSH (port 22) only from the Client VPN CIDR.
6. After the Client VPN is connected, you can SSH to the private IP of this instance.

### Tools installed on the EC2

```bash
# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# AWS CLI is usually pre-installed on Amazon Linux 2023
# Docker
sudo dnf install -y docker
sudo systemctl enable --now docker
sudo usermod -aG docker ec2-user

# Configure kubectl
aws eks update-kubeconfig --region ap-southeast-2 --name LEETAM-EKS
```

---

## 3. EKS Cluster

1. Create EKS cluster `LEETAM-EKS` using the private subnets.
2. Create a managed node group with **t3.small** (t3.micro was too small and caused “Too many pods”).
3. Install AWS Load Balancer Controller (Helm + IRSA).
4. Install Amazon EBS CSI Driver add-on with Pod Identity.
5. Create the default StorageClass `gp3` (ebs.csi.aws.com, WaitForFirstConsumer).

---

## 4. PostgreSQL and Redis

- PostgreSQL: Deployment + PVC (5Gi) + ClusterIP Service named `postgres`.
- Redis: Deployment + ClusterIP Service named `redis`.

Both are only reachable from inside the cluster.

---

## 5. Backend

1. Build and push the image to private ECR `leetam-ecr-cinema-booking`.
2. Create Kubernetes Secret `cinema-backend-secret` containing:
   - `DATABASE_URL`
   - `REDIS_URL`
   - `JWT_SECRET`
   - `JWT_REFRESH_SECRET`
   - `JWT_EXPIRES_IN=1d`
   - `JWT_REFRESH_EXPIRES_IN=7d`
   - `NODE_ENV=production`
   - Other required variables
3. Deploy the backend Deployment using the ECR image and `envFrom` the secret.
4. Create a Service of type LoadBalancer with internal annotations.  
   The AWS Load Balancer Controller creates the **Internal ALB**.

**Note:** Login was failing with 500 until `JWT_EXPIRES_IN` and `JWT_REFRESH_EXPIRES_IN` were added to the secret.

---

## 6. Frontend on S3 (Detailed)

### Create the S3 bucket

1. Go to **S3** → **Create bucket**.
2. Bucket name: `leetams3bucket`.
3. Region: ap-southeast-2.
4. Block all public access: **Uncheck** “Block all public access” (required for static website hosting).
5. Create the bucket.

### Enable static website hosting

1. Open the bucket → **Properties**.
2. Scroll to **Static website hosting** → **Edit**.
3. Enable it.
4. Index document: `index.html`.
5. Save.

### Build the frontend

On the admin EC2 (or any machine with Node.js):

```bash
cd frontend
echo "VITE_API_BASE_URL=http://<your-internal-alb-dns-name>" > .env
npm install
npm run build
```

This creates a `dist/` folder containing:
- `index.html`
- `assets/` folder (JS and CSS files)

### Upload to S3

Upload **the contents** of the `dist/` folder (not the `dist` folder itself):

- Upload `index.html` to the root of the bucket.
- Upload the `assets/` folder to the root of the bucket.

You can do this from the AWS Console (Upload → drag and drop) or with the AWS CLI:

```bash
aws s3 sync dist/ s3://leetams3bucket/ --delete
```

### Access the website

After upload, the site is available at:

`http://leetams3bucket.s3-website-ap-southeast-2.amazonaws.com`

**Important:** `VITE_API_BASE_URL` is baked in at build time. If the ALB DNS changes, rebuild and re-upload `index.html` + `assets/`.

---

## 7. How Everything Connects

```
User Browser
    │
    ▼
S3 Static Website (index.html + assets/)
    │
    └── JavaScript calls ──► Internal ALB
                                │
                                ▼
                         Backend Pods (VPC CNI IPs)
                                │
                 ┌──────────────┴──────────────┐
                 ▼                             ▼
          postgres Service              redis Service
                 │                             │
                 ▼                             ▼
          PostgreSQL Pod                Redis Pod
          (EBS volume)

Admin access:
Local machine → Client VPN → Private EC2 (private IP) → kubectl / Docker
```

- Private subnets reach the internet only via NAT Gateway.
- Pods get real private VPC IPs via Amazon VPC CNI.
- Internal ALB targets pod IPs directly.
- Database and Redis are ClusterIP only.

---

## 8. Verification

From the private EC2 (after connecting via Client VPN):

```bash
kubectl get nodes
kubectl get pods -A
kubectl get svc
kubectl get pvc
```

Then open the S3 website endpoint and test signup/login.

---

## 9. Common Issues We Fixed

| Issue                                | Fix                                              |
|--------------------------------------|--------------------------------------------------|
| Load Balancer Controller Pending     | Upgraded node group from t3.micro to t3.small    |
| Login 500 error                      | Added JWT_EXPIRES_IN and JWT_REFRESH_EXPIRES_IN  |
| PostgreSQL PVC Pending               | Installed EBS CSI Driver + gp3 StorageClass      |
| Frontend cannot call backend         | Rebuilt with correct VITE_API_BASE_URL           |

---

**End of SOP**
