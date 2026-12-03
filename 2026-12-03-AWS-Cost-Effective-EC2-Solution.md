# Blog AWS Migration: Cost-Effective EC2 Graviton Solution
**Date:** December 3, 2026  
**Revision:** Cost Optimization v2.0 (EC2-based)  
**Status:** Alternative Plan - Recommended for Cost Savings  

---

## 🎯 EXECUTIVE SUMMARY

### Problem with Fargate+ALB+RDS Solution
- **Cost:** $84.09/month ($1,009/year) - Too expensive
- **Overkill:** Managed services add unnecessary cost
- **Migration:** Moving away from OCI's cost-effective model

### Solution: EC2 Graviton + Self-Managed Containers
- **Cost:** ~$15-25/month (80% savings!)
- **Architecture:** Similar to OCI (single instance, containers inside)
- **Containers:** Already built in GitHub registry (no rebuild needed)
- **Database:** PostgreSQL on same instance (or small RDS)
- **Status:** Ready to implement immediately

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

### NEW PLAN: EC2 Graviton-Based (Recommended ✅)
| Service | Cost |
|---------|------|
| EC2 t4g.medium instance | $12.84/month |
| Data transfer | $0.00 (covered) |
| PostgreSQL (on EC2) | Included |
| Docker containers | Included |
| ECR registry | Free |
| **TOTAL** | **~$15/month** |

**SAVINGS: $69/month (82% reduction!)** 🎉

---

## 🏗️ ARCHITECTURE: EC2 Graviton + Containers

```
GitHub Registry (Pre-built images)
         ↓
EC2 t4g.medium Instance (ARM64)
├─ Docker Runtime
├─ Blog Container (port 8800)
│  ├─ React frontend (built into image)
│  └─ Node.js backend
├─ PostgreSQL Container (or on host)
└─ Reverse Proxy (optional Caddy/Nginx)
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

### Option 1: t4g.nano (Minimum - $2.68/month)
```
vCPU:     2
Memory:   0.5 GB
Network:  Up to 5 Gigabit
Cost:     $2.68/month ($32/year)
Suitable: Dev/test only, very low traffic
```

### Option 2: t4g.micro (Small - $3.36/month)
```
vCPU:     2
Memory:   1 GB
Network:  Up to 5 Gigabit
Cost:     $3.36/month ($40/year)
Suitable: Light blog (100-500 daily visitors)
```

### Option 3: t4g.small (Recommended - $6.73/month) ✅
```
vCPU:     2
Memory:   2 GB
Network:  Up to 5 Gigabit
Cost:     $6.73/month ($81/year)
Suitable: Standard blog (1,000-2,000 daily visitors)
Burst:    CPU bursting for traffic spikes
```

### Option 4: t4g.medium (High Performance - $12.84/month)
```
vCPU:     2
Memory:   4 GB
Network:  Up to 5 Gigabit
Cost:     $12.84/month ($154/year)
Suitable: Popular blog (2,000-5,000 daily visitors)
Burst:    Good CPU bursting capability
Storage:  Can handle more concurrent connections
```

**RECOMMENDED:** t4g.small ($6.73/month) or t4g.medium ($12.84/month)

---

## 🔧 IMPLEMENTATION GUIDE

### Phase 1: EC2 Instance Setup (30 minutes)

#### Step 1.1: Launch EC2 Graviton Instance
```bash
# AWS Console or AWS CLI
aws ec2 run-instances \
  --image-id ami-0XXXXXXX  # Ubuntu 24.04 LTS Arm64
  --instance-type t4g.small \
  --region us-east-1 \
  --security-groups blog-sg \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=blog-instance}]'
```

**Configuration:**
- **AMI:** Ubuntu 24.04 LTS (Graviton-optimized)
- **Instance Type:** t4g.small or t4g.medium
- **Storage:** 50 GB gp3 (general purpose SSD)
- **Network:** Default VPC with security group
- **Elastic IP:** Assign static IP

#### Step 1.2: Create Security Group
```bash
aws ec2 create-security-group \
  --group-name blog-sg \
  --description "Blog application security group"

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

### Phase 2: Install Docker & Pull Containers (15 minutes)

#### Step 2.1: Connect to Instance
```bash
ssh -i your-key.pem ubuntu@your-elastic-ip
```

#### Step 2.2: Install Docker & Docker Compose
```bash
# Update system
sudo apt-get update
sudo apt-get upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add user to docker group
sudo usermod -aG docker ubuntu

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Verify
docker --version
docker-compose --version
```

#### Step 2.3: Configure GitHub Registry Access
```bash
# Create PAT (Personal Access Token) in GitHub
# Then authenticate with registry
echo $GITHUB_PAT | docker login ghcr.io -u USERNAME --password-stdin
```

#### Step 2.4: Pull Blog Container from Registry
```bash
# Pull the already-built image (no rebuild needed)
docker pull ghcr.io/jcgarcia/blog:latest

# Verify image
docker images | grep blog
```

---

### Phase 3: Setup PostgreSQL Database (20 minutes)

#### Option A: PostgreSQL Container
```bash
# Create docker network
docker network create blog-network

# Run PostgreSQL container
docker run -d \
  --name blog-postgres \
  --network blog-network \
  -e POSTGRES_USER=bloguser \
  -e POSTGRES_PASSWORD=your-secure-password \
  -e POSTGRES_DB=bedtime_blog \
  -v /data/postgres:/var/lib/postgresql/data \
  postgres:16-alpine

# Verify
docker ps | grep postgres
```

#### Option B: PostgreSQL on Host (simpler for small instances)
```bash
# Install PostgreSQL
sudo apt-get install -y postgresql postgresql-contrib

# Start service
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Create database
sudo -u postgres psql -c "CREATE USER bloguser WITH PASSWORD 'your-secure-password';"
sudo -u postgres psql -c "CREATE DATABASE bedtime_blog OWNER bloguser;"
sudo -u postgres psql -c "ALTER USER bloguser SUPERUSER;"
```

#### Step 3.3: Import Existing Database (if migrating from OCI)
```bash
# From backup file
sudo -u postgres psql bedtime_blog < /path/to/backup.sql

# Or using pg_restore
pg_restore -U bloguser -d bedtime_blog /path/to/backup.dump
```

---

### Phase 4: Run Blog Container (10 minutes)

#### Step 4.1: Set Environment Variables
```bash
# Create .env file
cat > /home/ubuntu/blog.env << 'EOF'
NODE_ENV=production
DB_HOST=localhost
DB_USER=bloguser
DB_PASSWORD=your-secure-password
DB_NAME=bedtime_blog
JWT_SECRET=your-jwt-secret
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
API_PORT=8800
CORS_ORIGIN=https://bedtime.ingasti.com
EOF

# Secure permissions
chmod 600 /home/ubuntu/blog.env
```

#### Step 4.2: Run Blog Container
```bash
# Option 1: Direct Docker run
docker run -d \
  --name blog-app \
  --network blog-network \
  --env-file /home/ubuntu/blog.env \
  -p 8800:8800 \
  -v /data/blog:/app/data \
  ghcr.io/jcgarcia/blog:latest

# Option 2: Using Docker Compose
cat > /home/ubuntu/docker-compose.yml << 'EOF'
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    container_name: blog-postgres
    environment:
      POSTGRES_USER: bloguser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: bedtime_blog
    volumes:
      - /data/postgres:/var/lib/postgresql/data
    networks:
      - blog-network
    restart: always

  blog:
    image: ghcr.io/jcgarcia/blog:latest
    container_name: blog-app
    depends_on:
      - postgres
    environment:
      DB_HOST: postgres
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      DB_NAME: bedtime_blog
      JWT_SECRET: ${JWT_SECRET}
      GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID}
      GOOGLE_CLIENT_SECRET: ${GOOGLE_CLIENT_SECRET}
      NODE_ENV: production
    ports:
      - "8800:8800"
    volumes:
      - /data/blog:/app/data
    networks:
      - blog-network
    restart: always

networks:
  blog-network:
    driver: bridge
EOF

# Start containers
docker-compose -f /home/ubuntu/docker-compose.yml up -d
```

#### Step 4.3: Verify Container is Running
```bash
# Check container status
docker ps

# Check logs
docker logs blog-app

# Test API endpoint
curl http://localhost:8800/health
curl http://localhost:8800/api/posts
```

---

### Phase 5: Setup Reverse Proxy (Caddy or Nginx) (20 minutes)

#### Option A: Caddy (Simpler - Recommended)
```bash
# Install Caddy
sudo apt-get install -y caddy

# Create Caddyfile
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

#### Option B: Nginx (More Control)
```bash
# Install Nginx
sudo apt-get install -y nginx certbot python3-certbot-nginx

# Create Nginx config
sudo cat > /etc/nginx/sites-available/blog << 'EOF'
upstream blog_backend {
    server localhost:8800;
}

server {
    listen 80;
    server_name bedtime.ingasti.com;
    
    location / {
        proxy_pass http://blog_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
EOF

# Enable site
sudo ln -s /etc/nginx/sites-available/blog /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Setup SSL
sudo certbot --nginx -d bedtime.ingasti.com
```

---

### Phase 6: Setup Auto-Start (5 minutes)

#### Step 6.1: Create Systemd Service for Docker Compose
```bash
# Create service file
sudo cat > /etc/systemd/system/blog.service << 'EOF'
[Unit]
Description=Blog Application (Docker Compose)
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/ubuntu
ExecStart=/usr/local/bin/docker-compose up -d
ExecStop=/usr/local/bin/docker-compose down
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable blog.service
sudo systemctl start blog.service

# Check status
sudo systemctl status blog.service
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

# Backup PostgreSQL
docker exec blog-postgres pg_dump -U bloguser bedtime_blog | gzip > $BACKUP_DIR/db_$DATE.sql.gz

# Keep only last 7 days
find $BACKUP_DIR -name "db_*.sql.gz" -mtime +7 -delete

echo "Backup completed: $BACKUP_DIR/db_$DATE.sql.gz"
EOF

chmod +x /usr/local/bin/backup-blog.sh
```

#### Step 7.2: Schedule Daily Backups
```bash
# Add to crontab
sudo crontab -e

# Add line:
0 2 * * * /usr/local/bin/backup-blog.sh >> /var/log/blog-backup.log 2>&1
```

---

## 📊 COST BREAKDOWN: EC2 SOLUTION

### Monthly Costs

| Service | Instance | Cost |
|---------|----------|------|
| EC2 t4g.small | 730 hrs × $0.0092 | $6.73 |
| EC2 storage | 50 GB gp3 | ~$2.50 |
| Data transfer | Egress (AWS tier) | $0.00 |
| Elastic IP | Unused | $0.00 |
| **TOTAL** | | **$9.23/month** |

**With t4g.medium:**
- EC2 instance: $12.84/month
- Storage: $2.50/month
- **TOTAL: $15.34/month**

### Annual Costs

| Configuration | Monthly | Annual |
|---|---|---|
| t4g.nano | $3.68 | $44 |
| t4g.micro | $4.36 | $52 |
| t4g.small | $9.23 | $111 |
| t4g.medium | $15.34 | $184 |

**vs Original Fargate Solution: $1,009/year**

**TOTAL SAVINGS: $825-900/year (82-92% reduction!)**

---

## 🆚 COMPARISON: Fargate vs EC2

| Aspect | Fargate+ALB+RDS | EC2 Graviton |
|--------|---|---|
| **Monthly Cost** | $84.09 | $9-15 |
| **Annual Cost** | $1,009 | $111-184 |
| **Uptime SLA** | 99.99% | No SLA (self-managed) |
| **Auto-scaling** | Yes (automatic) | No (manual) |
| **Backups** | Automated | Manual/scripted |
| **Monitoring** | CloudWatch | Custom (or CloudWatch agents) |
| **Multi-AZ** | Built-in | No (single instance) |
| **Disaster Recovery** | Automated | Manual |
| **Complexity** | Simple (managed) | Moderate (self-managed) |
| **Suitable For** | High-traffic production | Small-medium blogs |

---

## ✅ ADVANTAGES OF EC2 SOLUTION

✅ **80-85% cost reduction** ($1,009 → $111-184/year)  
✅ **Graviton ARM64** (better price/performance)  
✅ **Containers ready** (pull from GitHub registry, no rebuild)  
✅ **Same architecture as OCI** (familiar management)  
✅ **Flexible scaling** (upgrade instance type as traffic grows)  
✅ **Full control** (can customize everything)  
✅ **Quick deployment** (15-30 minutes to running)  
✅ **Easy backup/restore** (standard PostgreSQL tools)  
✅ **Can add services** (Lambda, RDS, ALB later if needed)  

---

## ⚠️ TRADEOFFS OF EC2 SOLUTION

⚠️ **No automatic failover** (single instance failure = downtime)  
⚠️ **No auto-scaling** (manual instance resize if traffic spikes)  
⚠️ **No automatic backups** (must manually configure)  
⚠️ **Limited to t4g.medium** (max ~5K daily visitors per instance)  
⚠️ **Self-managed** (need to monitor + patch OS/software)  
⚠️ **No multi-AZ** (all in one availability zone)  
⚠️ **Storage limits** (50 GB suitable for typical blog DB)  

---

## 🚀 RECOMMENDED MIGRATION PATH

### For bedtime.ingasti.com Blog:

**Step 1:** Use EC2 t4g.small ($9.23/month)
- Covers current 1,000-2,000 daily visitors
- Saves $75/month vs Fargate solution
- Same architecture as OCI (familiar)

**Step 2:** Monitor performance for 2-4 weeks
- Check CPU/memory utilization
- Monitor response times
- Track traffic patterns

**Step 3:** Scale up if needed
- If traffic increases: Upgrade to t4g.medium ($15.34/month)
- If traffic explodes: Add Fargate + ALB for load distribution

**Step 4 (Optional):** Add redundancy later
- Create second EC2 instance for backup
- Setup Route 53 health checks for failover
- Cost: +$9-15/month for redundancy

---

## 📋 IMPLEMENTATION CHECKLIST

### Pre-Deployment
- [ ] AWS account with billing enabled
- [ ] GitHub PAT (Personal Access Token) created
- [ ] SSH key pair generated
- [ ] Database backup file available (if migrating)

### Phase 1: EC2 Setup
- [ ] Launch t4g.small instance
- [ ] Create security group (SSH, HTTP, HTTPS)
- [ ] Allocate Elastic IP
- [ ] Assign Elastic IP to instance

### Phase 2: Docker Setup
- [ ] SSH into instance
- [ ] Install Docker + Docker Compose
- [ ] Authenticate with GitHub registry
- [ ] Pull blog image

### Phase 3: Database Setup
- [ ] Install PostgreSQL (or run container)
- [ ] Create database & user
- [ ] Import backup if migrating

### Phase 4: Blog Container
- [ ] Create .env file with secrets
- [ ] Run blog container
- [ ] Verify API responses (curl localhost:8800)
- [ ] Check logs

### Phase 5: Reverse Proxy
- [ ] Install Caddy or Nginx
- [ ] Configure reverse proxy
- [ ] Configure SSL certificate
- [ ] Test HTTPS

### Phase 6: DNS & Routing
- [ ] Update DNS to point to Elastic IP
- [ ] Verify bedtime.ingasti.com resolves
- [ ] Test from browser

### Phase 7: Auto-Start & Monitoring
- [ ] Create systemd service
- [ ] Test auto-start on reboot
- [ ] Setup backup script
- [ ] Add cron job for backups
- [ ] Configure CloudWatch monitoring (optional)

### Post-Deployment
- [ ] Monitor CloudWatch for 24 hours
- [ ] Verify daily backup runs
- [ ] Test health checks
- [ ] Document admin procedures
- [ ] Archive OCI configuration

---

## 📌 RECOMMENDED CONFIGURATION

### For Blog at bedtime.ingasti.com

**Choose:** EC2 t4g.small ($9.23/month)

**Configuration:**
- Instance Type: t4g.small
- vCPU: 2
- Memory: 2 GB
- Storage: 50 GB gp3
- OS: Ubuntu 24.04 LTS Arm64
- Database: PostgreSQL container or on-host
- Reverse Proxy: Caddy (simpler)
- Backup: Daily automated via cron
- Elastic IP: Static IP assigned
- Security Group: SSH, HTTP, HTTPS open

**Capacity:**
- Handles: 1,000-5,000 daily visitors
- Concurrent connections: ~100-200
- Database size: Up to 100 GB (with larger EBS)
- CPU bursting: Good for traffic spikes

**Cost: ~$9-15/month vs $84/month (Fargate solution)**

---

## 🔄 TRANSITION FROM OCI

Since OCI is no longer available, this EC2 solution replicates the OCI architecture:

| Component | OCI | AWS EC2 |
|-----------|-----|---------|
| **Compute** | Kubernetes pods | Docker containers |
| **Database** | PostgreSQL | PostgreSQL (same) |
| **Networking** | Subnet + VPC | EC2 security group |
| **Scaling** | Manual pod replicas | Manual instance upgrade |
| **Backups** | Manual scripts | Automated cron script |
| **Cost** | $0 (always free) | $9-15/month |
| **Management** | SSH + kubectl | SSH + docker |

---

## 🎓 LEARNING RESOURCES

- AWS EC2 Graviton: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html#ec2-graviton
- Docker on EC2: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html
- PostgreSQL Backups: https://www.postgresql.org/docs/current/backup.html
- Caddy Reverse Proxy: https://caddyserver.com/docs/getting-started
- Systemd Services: https://www.freedesktop.org/software/systemd/man/systemd.service.html

---

## 📌 SUMMARY

✅ **Cost-Effective:** $9-15/month vs $84/month (82% savings)  
✅ **Familiar Architecture:** Similar to OCI (single instance + containers)  
✅ **Quick to Deploy:** 15-30 minutes from launch to running  
✅ **Ready to Scale:** Can upgrade instance or add more instances  
✅ **Full Control:** Self-managed but complete flexibility  
✅ **Production-Ready:** Suitable for 1,000-5,000 daily visitors  

---

**Next Step:** Proceed with EC2 Graviton implementation for maximum cost savings.

---
