# Blog AWS Migration Summary: Cost-Effective EC2 Graviton Solution

**Last Updated:** December 3, 2026 (Revised - Cost Optimization)  
**Status:** Cost-Effective Plan Ready ✅  
**Recommended Approach:** EC2 Graviton (82% cost savings)  
**Timeline:** 1-2 hours deployment  

---

## 📊 Executive Summary

The Blog website (bedtime.ingasti.com) is currently running on OCI Kubernetes infrastructure. This document outlines the **cost-effective AWS migration strategy** using EC2 Graviton instances, replicating the OCI architecture with **80%+ cost savings**.

### Key Facts
- **Current:** OCI Kubernetes + PostgreSQL (always-free tier, no longer available)
- **New Solution:** AWS EC2 Graviton + Docker containers ✅ **RECOMMENDED**
- **Alternative (Rejected):** Fargate + ALB + RDS ($84/month - too expensive)
- **Timeline:** 1-2 hours deployment
- **Cost:** $9-15/month (vs $84/month Fargate)
- **Status:** Ready for implementation

---

## 🎯 Recommended Solution: EC2 Graviton + Docker

**Estimated Monthly Cost: $9-15/month** ($111-184/year)

**Cost Savings: $825-900/year (82-92% reduction!)**

### Why This Approach (vs Expensive Fargate)
✅ **80%+ cost savings** ($9-15/month vs $84/month)  
✅ **Graviton ARM64** (better price/performance)  
✅ **Containers ready** (pull from GitHub registry, no rebuild)  
✅ **Same architecture as OCI** (familiar single-instance model)  
✅ **Quick deployment** (1-2 hours to running)  
✅ **Full control** (self-managed but flexible)  
✅ **Can upgrade later** (instance resize or multi-instance setup)  

### Architecture
```
GitHub Container Registry (Pre-built images)
         ↓
EC2 t4g.small or t4g.medium (Graviton ARM64)
├─ Docker Runtime
├─ Blog Container (port 8800)
│  ├─ React frontend (built-in)
│  └─ Node.js backend
├─ PostgreSQL (container or on-host)
└─ Reverse Proxy (Caddy or Nginx)
         ↓
Elastic IP (Static IP)
         ↓
Route 53 / DNS
         ↓
bedtime.ingasti.com
```

---

## 💰 Cost Analysis

### Cost Comparison: All Options

| Approach | Monthly | Annual | Comments |
|----------|---------|--------|----------|
| **OCI Always-Free (Current)** | $0 | $0 | ❌ No longer available |
| **EC2 t4g.nano** | $3.68 | $44 | Dev/test only |
| **EC2 t4g.micro** | $4.36 | $52 | Light blog (100-500 daily) |
| **EC2 t4g.small** ⭐ | $9.23 | $111 | **RECOMMENDED** (1-5K daily) |
| **EC2 t4g.medium** | $15.34 | $184 | Higher capacity (5-10K daily) |
| **Fargate+ALB+RDS** | $84.09 | $1,009 | ❌ Too expensive |

### Detailed EC2 Pricing (t4g.small - Recommended)

| Service | Instance | Monthly |
|---------|----------|---------|
| EC2 t4g.small | 2 vCPU, 2 GB RAM | $6.73 |
| Storage (EBS) | 50 GB gp3 | $2.50 |
| Data Transfer | Included | $0.00 |
| **TOTAL** | | **$9.23/month** |

**Annual Cost: $110.76 (saves $898/year vs Fargate)**

### Fargate Solution (Rejected - Too Expensive)

| Service | Instance | Monthly |
|---------|----------|---------|
| ALB | — | $16.24 |
| ECS Fargate | 0.5 vCPU, 1 GB | $18.64 |
| RDS PostgreSQL | db.t4g.micro | $43.80 |
| Data Transfer | — | $5.41 |
| **TOTAL** | | **$84.09/month** |

**Annual Cost: $1,009 (❌ REJECTED)**

---

## 📋 Implementation: 7 Phases

**Complete guide available:** 📖 [2026-12-03-AWS-Cost-Effective-EC2-Solution.md](./activity/sprints/2026-12-03-AWS-Cost-Effective-EC2-Solution.md)

### Phase Overview

| Phase | Task | Duration |
|-------|------|----------|
| 1 | EC2 instance setup (launch, security group, Elastic IP) | 30 min |
| 2 | Docker installation (Docker + Docker Compose) | 15 min |
| 3 | PostgreSQL database (install & configure) | 20 min |
| 4 | Run blog container (pull image, configure env) | 10 min |
| 5 | Reverse proxy (Caddy or Nginx) | 20 min |
| 6 | Auto-start & monitoring (systemd service) | 5 min |
| 7 | Backups (automated daily script) | 5 min |
| **TOTAL** | | **1-2 hours** |

---

## ✅ What's Complete

- [x] Architecture design (EC2 Graviton + Docker)
- [x] Cost analysis (detailed pricing breakdown)
- [x] 7-phase implementation roadmap
- [x] Container deployment guide
- [x] Reverse proxy setup (Caddy/Nginx)
- [x] Backup strategy
- [x] Auto-start configuration
- [x] Complete implementation checklist
- [x] Database migration strategy
- [x] Performance optimization tips

---

## ❌ What's Different From Fargate Approach

| Aspect | Fargate+ALB+RDS | EC2 Graviton |
|--------|---|---|
| **Monthly Cost** | $84.09 | $9-15 |
| **Annual Cost** | $1,009 | $111-184 |
| **Management** | Fully managed | Self-managed |
| **Auto-scaling** | Automatic | Manual |
| **Backups** | Automated | Scripted/manual |
| **High Availability** | Multi-AZ built-in | Single instance |
| **Complexity** | Simple | Moderate |
| **Suitable For** | High-traffic production | Small-medium blogs |
| **Uptime SLA** | 99.99% AWS SLA | No SLA (self-managed) |

**Decision:** Use EC2 Graviton for Blog (cost-effective, same OCI architecture)

---

## 🆚 EC2 Instance Type Options

### Comparison

| Instance | vCPU | Memory | Monthly | Annual | Suitable For |
|----------|------|--------|---------|--------|--------------|
| t4g.nano | 2 | 0.5 GB | $2.68 | $32 | Dev/test only |
| t4g.micro | 2 | 1 GB | $3.36 | $40 | Light blog (100-500 daily) |
| **t4g.small** ⭐ | 2 | 2 GB | $6.73 | $81 | **Standard blog (1-5K daily)** |
| t4g.medium | 2 | 4 GB | $12.84 | $154 | High traffic (5-10K daily) |
| t4g.large | 2 | 8 GB | $25.44 | $305 | Very high traffic (10K+ daily) |

**Recommendation:** t4g.small ($9.23/month) for bedtime.ingasti.com

---

## 🚀 Implementation Timeline

| Phase | Duration | Status |
|-------|----------|--------|
| **1. Planning & Documentation** | ✅ Complete | Done |
| **2. Launch EC2 Instance** | 5-10 min | Ready |
| **3. Install Docker** | 10-15 min | Ready |
| **4. Database Setup** | 15-20 min | Ready |
| **5. Deploy Containers** | 10-15 min | Ready |
| **6. Setup Reverse Proxy** | 15-20 min | Ready |
| **7. Configure DNS** | 5-10 min | Ready |
| **TOTAL** | **1-2 hours** | Ready to start |

---

## ✅ Advantages of EC2 Graviton Solution

✅ **80-85% cost reduction** ($1,009 → $111/year)  
✅ **Graviton ARM64** (better performance per dollar)  
✅ **Containers ready** (pull from GitHub registry, no rebuild)  
✅ **Same as OCI** (familiar architecture + management)  
✅ **Quick deployment** (1-2 hours)  
✅ **Full flexibility** (customize everything)  
✅ **Easy upgrades** (resize instance as traffic grows)  
✅ **No ALB overhead** (direct elastic IP routing)  
✅ **Can add services later** (Lambda, ALB, RDS if needed)  

---

## ⚠️ Tradeoffs of EC2 Solution

⚠️ **No automatic failover** (single instance = potential downtime)  
⚠️ **No auto-scaling** (manual instance resize needed)  
⚠️ **Manual backups** (must configure cron jobs)  
⚠️ **Limited capacity** (max ~5K daily visitors per t4g.medium)  
⚠️ **Self-managed** (monitor + patch OS/software yourself)  
⚠️ **No multi-AZ** (all in one availability zone)  
⚠️ **Storage limits** (50 GB suitable for typical blog)  

**Mitigation:** Can upgrade to t4g.large ($26/month) or add second instance for failover

---

## 📌 Recommended Configuration for Blog

### Deployment Choice: EC2 t4g.small

```
Instance Type:  t4g.small
vCPU:           2
Memory:         2 GB
Storage:        50 GB gp3 SSD
OS:             Ubuntu 24.04 LTS Arm64
Database:       PostgreSQL (container)
Reverse Proxy:  Caddy
Cost:           $9.23/month ($110.76/year)
Suitable:       1,000-5,000 daily visitors
```

**Upgrade Path if Traffic Grows:**
1. t4g.small → t4g.medium (+$6.11/month = $15.34 total)
2. t4g.medium → t4g.large (+$12.60/month = $25.44 total)
3. Add second instance for redundancy (+$9.23/month each)
4. Add ALB load balancer if needed (+$16.24/month)

---

## 🔄 Transition from OCI

Since OCI is no longer available, EC2 Graviton replicates that model:

| Component | OCI | AWS EC2 |
|-----------|-----|---------|
| **Compute** | Kubernetes pods | Docker containers |
| **Database** | PostgreSQL | PostgreSQL (same) |
| **Networking** | Subnet/VPC | Security group |
| **Management** | SSH + kubectl | SSH + docker |
| **Scaling** | Manual pod replicas | Manual instance resize |
| **Backups** | Manual scripts | Automated cron script |
| **Cost** | $0 (always-free) | $9-15/month |
| **Uptime** | No SLA | No SLA |

**Result:** Familiar architecture, low cost, easy migration

---

## 📋 Implementation Checklist

### Pre-Deployment
- [ ] AWS account with billing enabled
- [ ] GitHub PAT (Personal Access Token) created
- [ ] SSH key pair generated
- [ ] Database backup available (if migrating from OCI)

### EC2 Setup
- [ ] Launch t4g.small instance
- [ ] Create security group (SSH, HTTP, HTTPS)
- [ ] Allocate Elastic IP
- [ ] Assign Elastic IP to instance

### Docker Setup
- [ ] SSH into instance
- [ ] Install Docker + Docker Compose
- [ ] Authenticate with GitHub registry
- [ ] Pull blog image (ghcr.io)

### Database
- [ ] Install PostgreSQL
- [ ] Create database & user
- [ ] Import backup (if migrating)
- [ ] Verify connectivity

### Application
- [ ] Create environment variables file
- [ ] Run blog container
- [ ] Verify API responses
- [ ] Check logs

### Reverse Proxy
- [ ] Install Caddy or Nginx
- [ ] Configure reverse proxy to port 8800
- [ ] Install SSL certificate
- [ ] Test HTTPS

### DNS & Routing
- [ ] Update DNS to Elastic IP
- [ ] Verify bedtime.ingasti.com resolves
- [ ] Test from browser

### Auto-Start & Monitoring
- [ ] Create systemd service
- [ ] Test auto-start on reboot
- [ ] Setup backup script
- [ ] Add cron job for backups
- [ ] Configure CloudWatch monitoring (optional)

**See full checklist in:** [2026-12-03-AWS-Cost-Effective-EC2-Solution.md](./activity/sprints/2026-12-03-AWS-Cost-Effective-EC2-Solution.md#-implementation-checklist)

---

## 💡 Cost Analysis Summary

### Annual Blog Hosting Costs:

| Approach | Monthly | Annual | Comments |
|----------|---------|--------|----------|
| **OCI Always-Free (Current)** | $0 | $0 | No longer available |
| **EC2 t4g.nano** | $3.68 | $44 | Dev/test only |
| **EC2 t4g.micro** | $4.36 | $52 | Light blog |
| **EC2 t4g.small** ⭐ | $9.23 | $111 | **RECOMMENDED** |
| **EC2 t4g.medium** | $15.34 | $184 | Higher capacity |
| **Fargate+ALB+RDS** | $84.09 | $1,009 | ❌ Too expensive |

---

## 📞 Next Steps

1. ✅ **Review this document** (cost-effective EC2 solution)
2. ✅ **Confirm t4g.small budget** (~$9-15/month)
3. ✅ **Schedule implementation** (1-2 hour deployment)
4. 📖 **Read full guide:** [2026-12-03-AWS-Cost-Effective-EC2-Solution.md](./activity/sprints/2026-12-03-AWS-Cost-Effective-EC2-Solution.md)
5. 🚀 **Begin Phase 1** (Launch EC2 instance)
6. ✓ **Follow step-by-step** guide in order
7. ✓ **Use checklist** to track progress
8. ✓ **Verify deployment** (health checks, curl endpoints)

---

## 📄 Documentation Structure

```
AWS_MIGRATION_SUMMARY.md (this file - REVISED)
└── activity/sprints/
    └── 2026-12-03-AWS-Cost-Effective-EC2-Solution.md
        ├── Phase 1: EC2 Setup (30 min)
        ├── Phase 2: Docker Installation (15 min)
        ├── Phase 3: PostgreSQL Database (20 min)
        ├── Phase 4: Blog Container (10 min)
        ├── Phase 5: Reverse Proxy (20 min)
        ├── Phase 6: Auto-Start (5 min)
        ├── Phase 7: Backups (5 min)
        └── Complete Checklist
```

---

## 🎓 Key Takeaway

**The Blog migration to AWS is now cost-effective with EC2 Graviton:**
- 82-92% cost savings vs Fargate solution
- 1-2 hour deployment (vs 4-6 hours for Fargate)
- Familiar OCI-style architecture
- Ready to scale if traffic grows
- Full implementation guide provided

**Status:** ✅ Documentation Complete | Ready for Implementation
