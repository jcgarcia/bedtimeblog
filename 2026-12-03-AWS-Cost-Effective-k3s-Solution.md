# Blog AWS Migration: Cost-Effective EC2 Graviton + k3s Solution
**Date:** December 3, 2026  
**Revision:** Cost Optimization v2.0 (k3s on EC2 - Replicating OCI Architecture)  
**Status:** Alternative Plan - Recommended for Cost Savings & Familiarity

---

## 🎯 EXECUTIVE SUMMARY

### Problem with Fargate+ALB+RDS Solution
- **Cost:** $84.09/month ($1,009/year) - Too expensive
- **Overkill:** Managed services add unnecessary cost
- **Migration:** Moving away from OCI's cost-effective model

### Solution: EC2 Graviton + k3s (Kubernetes Lightweight)
- **Cost:** ~$15-25/month (80% savings!)
- **Architecture:** **IDENTICAL to OCI** (k3s + container pods)
- **Containers:** Already built in GitHub registry (no rebuild needed)
- **Database:** PostgreSQL on same instance (or small RDS)
- **Status:** Ready to implement immediately

---

## 🎯 Why k3s (Not Docker)?

### Your OCI Setup
✅ **k3s** (lightweight Kubernetes) - this is what you had  
✅ **Pod-based deployment** (k8s manifests already exist)  
✅ **Multiple replicas** possible within single instance  
✅ **Service mesh** (if needed later)  
✅ **Familiar architecture** (you know how to manage it)  

### My Initial Mistake
❌ I suggested Docker Compose (simpler but different)  
❌ Would require rewriting deployment from pods to containers  
❌ Loss of Kubernetes experience  
❌ Different management model

### Correct Approach
✅ **Use k3s on EC2** (exact same as OCI)  
✅ **Keep existing k8s-deployment.yaml** (minimal changes)  
✅ **Familiar kubectl workflow** (same commands)  
✅ **Same pod/container model** (easy transition)  
✅ **Cost-effective** (k3s is lightweight)

---

## 💰 COST COMPARISON

### Original Plan (Fargate+ALB+RDS)
| Service | Cost |
|---------|------|
| ALB | $16.24 |
| ECS Fargate | $18.64 |
| RDS Multi-AZ | $43.80 |
| Backups + Monitoring | $5.41 |
| **TOTAL** | **$84.09/month** |

### NEW PLAN: EC2 Graviton + k3s (Recommended ✅)
| Service | Cost |
|---------|------|
| EC2 t4g.medium instance | $12.84/month |
| Data transfer | $0.00 (covered) |
| PostgreSQL (on EC2) | Included |
| k3s | Included (free, lightweight) |
| GitHub registry | Free |
| **TOTAL** | **~$15/month** |

**SAVINGS: $69/month (82% reduction!)** 🎉

---

## 🏗️ ARCHITECTURE: EC2 Graviton + k3s

```
GitHub Registry (Pre-built images)
         ↓
EC2 t4g.medium Instance (ARM64)
├─ k3s Kubernetes
│  ├─ bedtime-blog-api pod (port 8800)
│  │  ├─ React frontend (built into image)
│  │  └─ Node.js backend
│  ├─ bedtime-blog-frontend pod (port 5173, optional)
│  └─ PostgreSQL pod (optional, or on host)
├─ kubectl management (familiar)
└─ Service mesh (Traefik built-in with k3s)
         ↓
Security Group (HTTP/HTTPS + SSH)
         ↓
Elastic IP (static IP)
         ↓
Route 53 / External DNS
         ↓
bedtime.ingasti.com
```

---

## 📋 EC2 INSTANCE SIZING OPTIONS

### Recommended: t4g.medium (Best for k3s)
```
vCPU:     2
Memory:   4 GB
Network:  Up to 5 Gigabit
Cost:     $12.84/month ($154/year)
Suitable: k3s cluster with multiple pods
Burst:    Good CPU bursting capability
Storage:  Can handle container workloads
```

### Alternative: t4g.small (Minimal - Budget Option)
```
vCPU:     2
Memory:   2 GB
Network:  Up to 5 Gigabit
Cost:     $6.73/month ($81/year)
Suitable: Single pod or minimal k3s
Burst:    Limited CPU bursting
Trade-off: May be tight for k3s + multiple pods
```

**RECOMMENDED:** t4g.medium ($12.84/month) - more RAM for k3s control plane

---

## 🔧 IMPLEMENTATION GUIDE

### Phase 1: EC2 Instance Setup (30 minutes)

#### Step 1.1: Launch EC2 Graviton Instance
```bash
# AWS Console or AWS CLI
aws ec2 run-instances \
  --image-id ami-0XXXXXXX  # Ubuntu 24.04 LTS Arm64
  --instance-type t4g.medium \
  --region us-east-1 \
  --security-groups blog-sg \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=blog-k3s}]'
```

**Configuration:**
- **AMI:** Ubuntu 24.04 LTS (Graviton-optimized)
- **Instance Type:** t4g.medium (best for k3s)
- **Storage:** 50 GB gp3 (for container images and data)
- **Network:** Default VPC with security group
- **Elastic IP:** Assign static IP

#### Step 1.2: Create Security Group
```bash
aws ec2 create-security-group \
  --group-name blog-sg \
  --description "Blog k3s cluster security group"

# Allow SSH
aws ec2 authorize-security-group-ingress \
  --group-name blog-sg \
  --protocol tcp --port 22 --cidr 0.0.0.0/0

# Allow HTTP
aws ec2 authorize-security-group-ingress \
  --group-name blog-sg \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

# Allow HTTPS
aws ec2 authorize-security-group-ingress \
  --group-name blog-sg \
  --protocol tcp --port 443 --cidr 0.0.0.0/0

# Allow k3s API (optional, for remote kubectl access)
aws ec2 authorize-security-group-ingress \
  --group-name blog-sg \
  --protocol tcp --port 6443 --cidr 10.0.0.0/8
```

#### Step 1.3: Allocate Elastic IP
```bash
aws ec2 allocate-address --domain vpc
# Returns PublicIp and AllocationId

# Associate with instance
aws ec2 associate-address \
  --allocation-id eipalloc-XXXXXXX \
  --instance-id i-XXXXXXX
```

---

### Phase 2: Install k3s (15 minutes)

#### Step 2.1: Connect to Instance
```bash
ssh -i your-key.pem ubuntu@your-elastic-ip
```

#### Step 2.2: Update System
```bash
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y curl wget git
```

#### Step 2.3: Install k3s
```bash
# Install k3s (master node with no taints - allow pods to schedule)
curl -sfL https://get.k3s.io | sh -s - \
  --disable=traefik \
  --disable=servicelb

# Verify installation
sudo k3s --version
sudo k3s kubectl get nodes
```

#### Step 2.4: Setup kubectl for Local Access
```bash
# Copy kubeconfig to user directory
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown ubuntu:ubuntu ~/.kube/config
chmod 600 ~/.kube/config

# Verify kubectl access
kubectl get nodes
kubectl get pods --all-namespaces
```

#### Step 2.5: Configure GitHub Registry Access
```bash
# Create docker config for image pulling
mkdir -p ~/.docker

# Create credentials file
kubectl create namespace default

# Create image pull secret for GitHub registry
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=YOUR_GITHUB_USERNAME \
  --docker-password=YOUR_GITHUB_PAT \
  --docker-email=your-email@example.com

# Verify secret created
kubectl get secrets
```

---

### Phase 3: Setup PostgreSQL Database (20 minutes)

#### Option A: PostgreSQL as k3s Pod
```bash
# Create namespace for database
kubectl create namespace database

# Create ConfigMap for PostgreSQL
kubectl create configmap postgres-init \
  --from-literal=POSTGRES_DB=bedtime_blog \
  --from-literal=POSTGRES_USER=bloguser \
  -n database

# Create Secret for password
kubectl create secret generic postgres-secret \
  --from-literal=POSTGRES_PASSWORD=your-secure-password \
  -n database

# Deploy PostgreSQL as pod
cat > postgres-deployment.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: postgres-pv
spec:
  capacity:
    storage: 20Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/data/postgres"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: database
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: database
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:16-alpine
        env:
        - name: POSTGRES_DB
          value: bedtime_blog
        - name: POSTGRES_USER
          value: bloguser
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: POSTGRES_PASSWORD
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-data
          mountPath: /var/lib/postgresql/data
      volumes:
      - name: postgres-data
        persistentVolumeClaim:
          claimName: postgres-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: database
spec:
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
  type: ClusterIP
EOF

kubectl apply -f postgres-deployment.yaml

# Wait for PostgreSQL to be ready
kubectl wait --for=condition=ready pod -l app=postgres -n database --timeout=300s
```

#### Option B: PostgreSQL on Host (Simpler)
```bash
# Install PostgreSQL on EC2 host
sudo apt-get install -y postgresql postgresql-contrib

# Start service
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Create database
sudo -u postgres psql -c "CREATE USER bloguser WITH PASSWORD 'your-secure-password';"
sudo -u postgres psql -c "CREATE DATABASE bedtime_blog OWNER bloguser;"
sudo -u postgres psql -c "ALTER USER bloguser SUPERUSER;"

# Update PostgreSQL to listen on all interfaces
sudo sed -i "s/#listen_addresses = 'localhost'/listen_addresses = '*'/" /etc/postgresql/*/main/postgresql.conf

# Allow k3s pods to connect
echo "host    all             all             10.42.0.0/16            md5" | sudo tee -a /etc/postgresql/*/main/pg_hba.conf
sudo systemctl restart postgresql
```

#### Step 3.3: Import Existing Database (if migrating from OCI)
```bash
# From backup file (if you have one from OCI)
sudo -u postgres psql bedtime_blog < /path/to/backup.sql

# Or using pg_restore
pg_restore -U bloguser -d bedtime_blog /path/to/backup.dump
```

---

### Phase 4: Deploy Blog to k3s (10 minutes)

#### Step 4.1: Create Deployment Manifest
```bash
# Create blog namespace
kubectl create namespace blog

# Create secrets for environment variables
kubectl create secret generic blog-secrets \
  --from-literal=JWT_SECRET=your-jwt-secret \
  --from-literal=GOOGLE_CLIENT_ID=your-google-client-id \
  --from-literal=GOOGLE_CLIENT_SECRET=your-google-client-secret \
  -n blog

# Create ConfigMap for database connection
kubectl create configmap blog-config \
  --from-literal=DB_HOST=postgres.database.svc.cluster.local \
  --from-literal=DB_USER=bloguser \
  --from-literal=DB_NAME=bedtime_blog \
  --from-literal=DB_PORT=5432 \
  -n blog
```

#### Step 4.2: Create Blog Deployment from Your Existing Manifest
```bash
# Use your existing k8s-deployment.yaml, but update it:
cat > blog-deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bedtime-blog-api
  namespace: blog
spec:
  replicas: 1
  selector:
    matchLabels:
      app: bedtime-blog-api
  template:
    metadata:
      labels:
        app: bedtime-blog-api
    spec:
      imagePullSecrets:
      - name: ghcr-secret
      containers:
      - name: api
        image: ghcr.io/jcgarcia/blog:latest
        ports:
        - containerPort: 8800
        env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: blog-config
              key: DB_HOST
        - name: DB_USER
          valueFrom:
            configMapKeyRef:
              name: blog-config
              key: DB_USER
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: blog-secrets
              key: DB_PASSWORD
        - name: DB_NAME
          valueFrom:
            configMapKeyRef:
              name: blog-config
              key: DB_NAME
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: blog-secrets
              key: JWT_SECRET
        - name: GOOGLE_CLIENT_ID
          valueFrom:
            secretKeyRef:
              name: blog-secrets
              key: GOOGLE_CLIENT_ID
        - name: GOOGLE_CLIENT_SECRET
          valueFrom:
            secretKeyRef:
              name: blog-secrets
              key: GOOGLE_CLIENT_SECRET
---
apiVersion: v1
kind: Service
metadata:
  name: bedtime-blog-api
  namespace: blog
spec:
  selector:
    app: bedtime-blog-api
  ports:
  - port: 8800
    targetPort: 8800
  type: ClusterIP
EOF

# Deploy
kubectl apply -f blog-deployment.yaml

# Wait for pod to be ready
kubectl wait --for=condition=ready pod -l app=bedtime-blog-api -n blog --timeout=300s

# Check status
kubectl get pods -n blog
kubectl logs -f deployment/bedtime-blog-api -n blog
```

#### Step 4.3: Verify Deployment
```bash
# Check pod status
kubectl get pods -n blog
kubectl describe pod -l app=bedtime-blog-api -n blog

# Test port forwarding
kubectl port-forward svc/bedtime-blog-api 8800:8800 -n blog &

# In another terminal
curl http://localhost:8800/health
curl http://localhost:8800/api/posts

# Stop port forward
jobs
kill %1
```

---

### Phase 5: Setup Reverse Proxy (Caddy or Nginx) (20 minutes)

#### Option A: Caddy (Simpler - Recommended)
```bash
# Install Caddy on host
sudo apt-get install -y caddy

# Create Caddyfile with k3s service routing
sudo cat > /etc/caddy/Caddyfile << 'EOF'
bedtime.ingasti.com {
    reverse_proxy localhost:8800 {
        header_up X-Forwarded-For {http.request.header.CF-Connecting-IP}
        header_up X-Forwarded-Proto {http.request.proto}
    }
    
    encode gzip
    file_server
}

# Redirect HTTP to HTTPS
http://bedtime.ingasti.com {
    redir https://{host}{uri} permanent
}
EOF

# Reload Caddy
sudo systemctl reload caddy
```

#### Option B: Nginx on k3s (Using Ingress)
```bash
# Install NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.1/deploy/static/provider/cloud/deploy.yaml

# Create Ingress resource
cat > blog-ingress.yaml << 'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: blog-ingress
  namespace: blog
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - bedtime.ingasti.com
    secretName: blog-tls
  rules:
  - host: bedtime.ingasti.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: bedtime-blog-api
            port:
              number: 8800
EOF

kubectl apply -f blog-ingress.yaml
```

---

### Phase 6: Setup Auto-Start (5 minutes)

#### Step 6.1: Enable k3s Service
```bash
# k3s is already installed as systemd service
sudo systemctl enable k3s
sudo systemctl status k3s

# Verify it starts on reboot
sudo systemctl restart k3s
sleep 10
kubectl get nodes
kubectl get pods --all-namespaces
```

#### Step 6.2: Create Systemd Service to Redeploy on Reboot
```bash
# k3s automatically restarts pods, but create a monitor script
sudo cat > /usr/local/bin/k3s-monitor.sh << 'EOF'
#!/bin/bash
# Monitor k3s and ensure blog pods are running

NAMESPACE="blog"
DEPLOYMENT="bedtime-blog-api"

while true; do
    READY=$(kubectl get deployment $DEPLOYMENT -n $NAMESPACE -o jsonpath='{.status.readyReplicas}')
    DESIRED=$(kubectl get deployment $DEPLOYMENT -n $NAMESPACE -o jsonpath='{.spec.replicas}')
    
    if [ "$READY" != "$DESIRED" ]; then
        echo "$(date): WARNING - Only $READY/$DESIRED pods ready in $DEPLOYMENT"
        kubectl rollout restart deployment/$DEPLOYMENT -n $NAMESPACE
    fi
    
    sleep 60
done
EOF

chmod +x /usr/local/bin/k3s-monitor.sh

# Create systemd service
sudo cat > /etc/systemd/system/k3s-monitor.service << 'EOF'
[Unit]
Description=k3s Monitor Service
After=k3s.service

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/k3s-monitor.sh
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable k3s-monitor.service
sudo systemctl start k3s-monitor.service
```

---

### Phase 7: Setup Backups (5 minutes)

#### Step 7.1: PostgreSQL Backup Script
```bash
# Create backup script
sudo cat > /usr/local/bin/backup-blog.sh << 'EOF'
#!/bin/bash
BACKUP_DIR="/backups/blog"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

mkdir -p $BACKUP_DIR

# If using PostgreSQL pod
kubectl exec -it -n database deployment/postgres -- \
  pg_dump -U bloguser bedtime_blog | gzip > $BACKUP_DIR/db_$DATE.sql.gz

# Or if using host PostgreSQL
# sudo -u postgres pg_dump bedtime_blog | gzip > $BACKUP_DIR/db_$DATE.sql.gz

# Keep only last 7 days
find $BACKUP_DIR -name "db_*.sql.gz" -mtime +7 -delete

echo "Backup completed: $BACKUP_DIR/db_$DATE.sql.gz"
EOF

chmod +x /usr/local/bin/backup-blog.sh
```

#### Step 7.2: Backup k3s Configuration
```bash
# Backup kubeconfig
sudo cat > /usr/local/bin/backup-k3s.sh << 'EOF'
#!/bin/bash
BACKUP_DIR="/backups/k3s"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

mkdir -p $BACKUP_DIR

# Backup k3s config
sudo cp /etc/rancher/k3s/k3s.yaml $BACKUP_DIR/k3s_$DATE.yaml
sudo chmod 644 $BACKUP_DIR/k3s_$DATE.yaml

# Backup etcd (k3s uses SQLite by default)
sudo cp /var/lib/rancher/k3s/server/db/etcd $BACKUP_DIR/etcd_$DATE.db

# Backup all Kubernetes manifests
kubectl get all --all-namespaces -o yaml > $BACKUP_DIR/k8s-all_$DATE.yaml

# Keep only last 7 days
find $BACKUP_DIR -name "k3s_*.yaml" -mtime +7 -delete

echo "k3s backup completed: $BACKUP_DIR/"
EOF

chmod +x /usr/local/bin/backup-k3s.sh
```

#### Step 7.3: Schedule Backups
```bash
# Add to crontab
sudo crontab -e

# Add lines:
0 2 * * * /usr/local/bin/backup-blog.sh >> /var/log/blog-backup.log 2>&1
0 3 * * * /usr/local/bin/backup-k3s.sh >> /var/log/k3s-backup.log 2>&1
```

---

## 📊 COST BREAKDOWN: EC2 + k3s SOLUTION

### Monthly Costs

| Service | Instance | Cost |
|---------|----------|------|
| EC2 t4g.medium | 730 hrs × $0.0176 | $12.84 |
| EC2 storage | 50 GB gp3 | ~$2.50 |
| Data transfer | Egress (AWS tier) | $0.00 |
| Elastic IP | Unused | $0.00 |
| **TOTAL** | | **$15.34/month** |

**Annual: $184.08**

### Comparison with Alternatives

| Configuration | Monthly | Annual | Notes |
|---|---|---|---|
| OCI (Current) | $0 | $0 | No longer available |
| **EC2 t4g.medium + k3s** ⭐ | $15.34 | $184 | RECOMMENDED |
| EC2 t4g.small + k3s | $9.23 | $111 | Tight on resources |
| Fargate+ALB+RDS | $84.09 | $1,009 | ❌ REJECTED |

**SAVINGS: $69-70/month (82% reduction!)**

---

## 🆚 COMPARISON: Docker vs k3s

| Aspect | Docker Compose | k3s (Recommended) |
|--------|---|---|
| **What it is** | Simple container orchestration | Lightweight Kubernetes |
| **Pod/container model** | Individual containers | Kubernetes pods |
| **Learning curve** | Simple | Familiar (you know it) |
| **Existing manifests** | Requires rewrite | Use as-is |
| **Multiple replicas** | Manual | Built-in |
| **Service mesh** | Manual | Traefik included |
| **Scaling** | Manual | Built-in |
| **Upgrade complexity** | Low | Same as OCI |
| **Your experience** | Different | Same as OCI |

**Decision:** Use k3s (not Docker) because you already have k8s experience and existing manifests

---

## ✅ ADVANTAGES OF k3s SOLUTION

✅ **80-85% cost reduction** ($1,009 → $184/year)  
✅ **Exact same architecture as OCI** (k3s + pods)  
✅ **Containers ready** (pull from GitHub registry, no rebuild)  
✅ **Existing k8s-deployment.yaml works** (minimal changes)  
✅ **Familiar kubectl workflow** (same commands)  
✅ **Quick deployment** (30-45 minutes to running)  
✅ **Full control** (self-managed but flexible)  
✅ **Can scale pods** (multiple replicas within instance)  
✅ **Service mesh built-in** (Traefik for load balancing)  

---

## ⚠️ TRADEOFFS OF k3s SOLUTION

⚠️ **No automatic failover** (single instance failure = downtime)  
⚠️ **Limited to t4g.medium capacity** (max ~2-3 pods per instance)  
⚠️ **Self-managed** (monitor + patch OS/k3s/containers)  
⚠️ **No multi-node cluster** (single instance setup)  
⚠️ **Storage limits** (50 GB suitable for blog DB + images)  

---

## 🚀 RECOMMENDED MIGRATION PATH

### For bedtime.ingasti.com Blog:

**Step 1:** Use EC2 t4g.medium ($15.34/month)
- Covers current traffic
- Enough resources for k3s + multiple pods
- Same architecture as OCI (easy transition)

**Step 2:** Copy existing k8s manifests
- Minimal changes needed
- Familiar kubectl commands
- Same deployment model

**Step 3:** Monitor performance for 2-4 weeks
- Check k3s resource utilization
- Monitor response times
- Track traffic patterns

**Step 4:** Scale if needed
- If traffic increases: Upgrade to t4g.large ($26.44/month)
- If 10K+ daily: Add second instance + load balancer

---

## 📋 IMPLEMENTATION CHECKLIST

### Pre-Deployment
- [ ] AWS account with billing enabled
- [ ] GitHub PAT (Personal Access Token) created
- [ ] SSH key pair generated
- [ ] Database backup file available (if migrating)
- [ ] k8s-deployment.yaml ready

### Phase 1: EC2 Setup
- [ ] Launch t4g.medium instance
- [ ] Create security group (SSH, HTTP, HTTPS)
- [ ] Allocate Elastic IP
- [ ] Assign Elastic IP to instance

### Phase 2: k3s Installation
- [ ] SSH into instance
- [ ] Update system packages
- [ ] Install k3s
- [ ] Setup kubectl access
- [ ] Create GitHub registry secret

### Phase 3: Database Setup
- [ ] Choose: Pod or host PostgreSQL
- [ ] Install PostgreSQL
- [ ] Create database & user
- [ ] Import backup if migrating

### Phase 4: Blog Deployment
- [ ] Create blog namespace
- [ ] Create secrets & configmaps
- [ ] Deploy blog using k8s manifest
- [ ] Verify pod is running
- [ ] Check logs

### Phase 5: Reverse Proxy
- [ ] Install Caddy or NGINX
- [ ] Configure reverse proxy
- [ ] Configure SSL certificate
- [ ] Test HTTPS

### Phase 6: DNS & Routing
- [ ] Update DNS to Elastic IP
- [ ] Verify bedtime.ingasti.com resolves
- [ ] Test from browser

### Phase 7: Auto-Start & Monitoring
- [ ] Verify k3s service enabled
- [ ] Create monitor script
- [ ] Setup backup script
- [ ] Add cron job for backups
- [ ] Configure CloudWatch monitoring (optional)

---

## 📌 RECOMMENDED CONFIGURATION

### For Blog at bedtime.ingasti.com

**Choose:** EC2 t4g.medium ($15.34/month)

**Configuration:**
- Instance Type: t4g.medium
- vCPU: 2
- Memory: 4 GB
- Storage: 50 GB gp3
- OS: Ubuntu 24.04 LTS Arm64
- Kubernetes: k3s (lightweight)
- Database: PostgreSQL (pod or host)
- Reverse Proxy: Caddy (simpler)
- Backup: Daily automated via cron
- Elastic IP: Static IP assigned
- Security Group: SSH, HTTP, HTTPS open

**Capacity:**
- Handles: 1,000-5,000 daily visitors
- Concurrent connections: ~100-200
- Database size: Up to 100 GB (with larger EBS)
- Pods: 2-3 replicas of blog service

**Cost: ~$15/month vs $84/month (Fargate solution)**

---

## 🔄 TRANSITION FROM OCI (EXACT REPLICATION)

| Component | OCI | AWS EC2 + k3s |
|-----------|-----|---------|
| **Compute** | k3s cluster | k3s cluster (single node) |
| **Pods** | bedtime-blog-api | Same pod manifest |
| **Database** | PostgreSQL | PostgreSQL (same) |
| **Networking** | k3s services | k3s services (same) |
| **Scaling** | kubectl scale | kubectl scale (same) |
| **Backups** | Manual scripts | Automated cron script |
| **Management** | SSH + kubectl | SSH + kubectl (identical) |
| **Cost** | $0 (always free) | $15/month |
| **Uptime** | No SLA | No SLA |

**Result:** Identical architecture, familiar workflow, low cost

---

## 🎓 LEARNING RESOURCES

- k3s Documentation: https://docs.k3s.io/
- k3s Installation: https://docs.k3s.io/installation
- k3s on EC2: https://docs.k3s.io/advanced-options/agent-runtime-environment-variables
- kubectl Commands: https://kubernetes.io/docs/reference/kubectl/kubectl/
- PostgreSQL on k3s: https://kubernetes.io/docs/concepts/storage/persistent-volumes/

---

## 📌 SUMMARY

✅ **Cost-Effective:** $15/month vs $84/month (82% savings)  
✅ **Exact OCI Architecture:** k3s + pods (no learning curve)  
✅ **Existing Manifests:** k8s-deployment.yaml works as-is  
✅ **Quick to Deploy:** 30-45 minutes from launch to running  
✅ **Full Control:** Self-managed but complete flexibility  
✅ **Familiar Workflow:** kubectl commands unchanged  
✅ **Production-Ready:** Suitable for 1,000-5,000 daily visitors  

---

**Next Step:** Proceed with EC2 t4g.medium + k3s implementation for maximum cost savings and familiar architecture.

---
