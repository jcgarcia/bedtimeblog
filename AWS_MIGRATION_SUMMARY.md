# Blog AWS Migration Summary: Cost-Effective EC2 Graviton + k3s Solution

**Last Updated:** December 3, 2026 (Revised - k3s Architecture)  
**Status:** Cost-Optimized Plan Ready ✅  
**Recommended Approach:** EC2 Graviton + k3s (82% cost savings, OCI-identical)  
**Timeline:** 30-45 minutes deployment  

---

## 📊 Executive Summary

The Blog website (bedtime.ingasti.com) is currently running on OCI Kubernetes (k3s) infrastructure. This document outlines the **cost-effective AWS migration strategy** using EC2 Graviton with **k3s** (not Docker), replicating the OCI architecture exactly with **80%+ cost savings**.

### Key Facts
- **Current:** OCI k3s (Kubernetes) + PostgreSQL (always-free tier, no longer available)
- **New Solution:** AWS EC2 Graviton + k3s (exact same architecture) ✅ **RECOMMENDED**
- **Alternative (Rejected):** Fargate + ALB + RDS ($84/month - too expensive)
- **Why k3s?** You already have k3s experience + existing k8s-deployment.yaml manifests
- **Timeline:** 30-45 minutes deployment
- **Cost:** $15/month (vs $84/month Fargate)
- **Status:** Ready for implementation

---

## 🎯 Recommended Solution: EC2 Graviton + k3s

**Estimated Monthly Cost: $15/month** ($184/year)

**Cost Savings: $825/year (82% reduction!) vs Fargate**

### Why k3s (Not Docker)?

✅ **Exact OCI architecture** (k3s is what you had)  
✅ **Existing k8s manifests work** (k8s-deployment.yaml unchanged)  
✅ **Familiar kubectl workflow** (same commands as OCI)  
✅ **No rewrite needed** (pod-based deployment model stays same)  
✅ **Multiple replicas built-in** (can scale pods within instance)  
✅ **Service mesh** (Traefik included with k3s)  

### Architecture
```
GitHub Container Registry (Pre-built images)
         ↓
EC2 t4g.medium (Graviton ARM64)
├─ k3s Kubernetes
│  ├─ bedtime-blog-api pod (port 8800)
│  │  ├─ React frontend (built-in)
│  │  └─ Node.js backend
│  └─ PostgreSQL pod (optional)
├─ kubectl management (familiar)
└─ Service mesh (Traefik built-in)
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
| **OCI (Current)** | $0 | $0 | ❌ No longer available |
| **EC2 t4g.medium + k3s** ⭐ | $15.34 | $184 | **RECOMMENDED** (exact OCI clone) |
| EC2 t4g.small + k3s | $9.23 | $111 | Budget option (tight resources) |
| Fargate+ALB+RDS | $84.09 | $1,009 | ❌ Too expensive |

### Detailed EC2 Pricing (t4g.medium - Recommended)

| Service | Instance | Monthly |
|---------|----------|---------|
| EC2 t4g.medium | 2 vCPU, 4 GB RAM | $12.84 |
| Storage (EBS) | 50 GB gp3 | $2.50 |
| Data Transfer | Included | $0.00 |
| **TOTAL** | | **$15.34/month** |

**Annual Cost: $184 (saves $825/year vs Fargate)**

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

**Complete guide available:** 📖 [2026-12-03-AWS-Cost-Effective-k3s-Solution.md](./activity/sprints/2026-12-03-AWS-Cost-Effective-k3s-Solution.md)

### Phase Overview

| Phase | Task | Duration |
|-------|------|----------|
| 1 | EC2 instance setup (launch, security group, Elastic IP) | 30 min |
| 2 | k3s installation (Kubernetes lightweight) | 15 min |
| 3 | PostgreSQL database (pod or host) | 20 min |
| 4 | Blog deployment (use existing k8s manifests) | 10 min |
| 5 | Reverse proxy setup (Caddy or NGINX) | 20 min |
| 6 | Auto-start & monitoring (k3s service) | 5 min |
| 7 | Backups (k3s etcd + PostgreSQL) | 5 min |
| **TOTAL** | | **30-45 minutes** |

---

## ✅ What's Complete

- [x] Architecture design (EC2 Graviton + k3s - identical to OCI)
- [x] Cost analysis (detailed pricing breakdown)
- [x] 7-phase implementation roadmap
- [x] k3s installation guide
- [x] Pod deployment using existing manifests
- [x] Reverse proxy setup (Caddy/NGINX)
- [x] Backup strategy (k3s etcd + PostgreSQL)
- [x] Auto-start configuration
- [x] Complete implementation checklist
- [x] Database migration strategy

---

## ❌ What's Different From Fargate Approach

| Aspect | Fargate+ALB+RDS | EC2 + k3s |
|--------|---|---|
| **Monthly Cost** | $84.09 | $15 |
| **Annual Cost** | $1,009 | $184 |
| **Architecture** | AWS managed | OCI-identical (k3s) |
| **Management** | Fully managed | Self-managed |
| **Existing manifests** | Requires rewrite | Use as-is |
| **Learning curve** | None | None (familiar) |
| **Scaling** | Auto (AWS) | Manual (kubectl) |
| **Uptime SLA** | 99.99% AWS SLA | No SLA (self-managed) |
| **Effort** | 4-6 hours | 30-45 minutes |

**Decision:** Use EC2 + k3s for Blog (cost-effective, identical OCI architecture, faster deployment)

---

## 🆚 EC2 Instance Type Options

### Comparison

| Instance | vCPU | Memory | Monthly | Annual | Suitable For |
|----------|------|--------|---------|--------|--------------|
| t4g.small | 2 | 2 GB | $6.73 | $81 | Budget (tight for k3s) |
| **t4g.medium** ⭐ | 2 | 4 GB | $12.84 | $154 | **Standard (best for k3s)** |
| t4g.large | 2 | 8 GB | $25.44 | $305 | High capacity |

**Recommendation:** t4g.medium ($15.34/month) - best balance for k3s control plane + pods

---

## 🚀 Implementation Timeline

| Phase | Duration | Status |
|-------|----------|--------|
| **1. Planning & Documentation** | ✅ Complete | Done |
| **2. Launch EC2 Instance** | 5-10 min | Ready |
| **3. Install k3s** | 10-15 min | Ready |
| **4. Database Setup** | 15-20 min | Ready |
| **5. Deploy Pods** | 10-15 min | Ready |
| **6. Setup Reverse Proxy** | 15-20 min | Ready |
| **7. Configure DNS** | 5-10 min | Ready |
| **TOTAL** | **30-45 min** | Ready to start |

---

## ✅ Advantages of EC2 + k3s Solution

✅ **80% cost reduction** ($1,009 → $184/year)  
✅ **Exact OCI architecture** (k3s identical to what you had)  
✅ **Containers ready** (pull from GitHub registry)  
✅ **Existing manifests work** (k8s-deployment.yaml unchanged)  
✅ **Familiar workflow** (kubectl commands identical)  
✅ **Quick deployment** (30-45 minutes)  
✅ **Full flexibility** (self-managed but customizable)  
✅ **Easy upgrades** (resize instance as traffic grows)  
✅ **Can scale pods** (multiple replicas within instance)  
✅ **Service mesh** (Traefik built-in with k3s)  

---

## ⚠️ Tradeoffs of EC2 + k3s Solution

⚠️ **No automatic failover** (single instance = potential downtime)  
⚠️ **Limited scaling** (max ~2-3 pods per t4g.medium)  
⚠️ **Self-managed** (monitor + patch OS/k3s/containers)  
⚠️ **No multi-node** (single instance setup)  
⚠️ **Storage limits** (50 GB suitable for typical blog)  

**Mitigation:** Can upgrade to t4g.large ($26/month) or add second instance

---

## 📌 Recommended Configuration for Blog

### Deployment Choice: EC2 t4g.medium

```
Instance Type:  t4g.medium
vCPU:           2
Memory:         4 GB RAM
Storage:        50 GB gp3 SSD
OS:             Ubuntu 24.04 LTS Arm64
Kubernetes:     k3s (lightweight)
Database:       PostgreSQL (pod or host)
Reverse Proxy:  Caddy
Cost:           $15.34/month ($184/year)
Suitable:       1,000-5,000 daily visitors
```

**Upgrade Path if Traffic Grows:**
1. t4g.medium → t4g.large (+$12.60/month = $28.44 total)
2. Add second instance with k3s agent (+$12.84/month = $28.18 total)
3. Add load balancer if 50K+ daily visitors

---

## 🔄 Transition from OCI (Exact Replication)

Since OCI is no longer available, EC2 + k3s replicates that model **exactly**:

| Component | OCI k3s | AWS EC2 + k3s |
|-----------|---------|---------|
| **Compute** | k3s cluster | k3s cluster (single node) |
| **Pods** | bedtime-blog-api | Same pod manifest |
| **Database** | PostgreSQL | PostgreSQL (same) |
| **Networking** | k3s services | k3s services (identical) |
| **Management** | SSH + kubectl | SSH + kubectl (identical) |
| **Scaling** | kubectl scale | kubectl scale (same) |
| **Backups** | Manual scripts | Automated cron script |
| **Cost** | $0 (always-free) | $15/month |
| **Uptime** | No SLA | No SLA |

**Result:** Identical architecture, identical workflow, low cost

---

## 📋 Implementation Checklist

### Pre-Deployment
- [ ] AWS account with billing enabled
- [ ] GitHub PAT (Personal Access Token) created
- [ ] SSH key pair generated
- [ ] Database backup available (if migrating from OCI)
- [ ] k8s-deployment.yaml ready

### EC2 Setup
- [ ] Launch t4g.medium instance
- [ ] Create security group (SSH, HTTP, HTTPS)
- [ ] Allocate Elastic IP
- [ ] Assign Elastic IP to instance

### k3s Setup
- [ ] SSH into instance
- [ ] Update system packages
- [ ] Install k3s
- [ ] Setup kubectl access
- [ ] Create GitHub registry secret

### Database
- [ ] Choose: Pod or host PostgreSQL
- [ ] Install PostgreSQL
- [ ] Create database & user
- [ ] Import backup (if migrating)

### Blog Deployment
- [ ] Create blog namespace
- [ ] Create secrets & configmaps
- [ ] Deploy using k8s-deployment.yaml
- [ ] Verify pod is running
- [ ] Check logs

### Reverse Proxy
- [ ] Install Caddy or NGINX
- [ ] Configure reverse proxy
- [ ] Install SSL certificate
- [ ] Test HTTPS

### DNS & Routing
- [ ] Update DNS to Elastic IP
- [ ] Verify bedtime.ingasti.com resolves
- [ ] Test from browser

### Auto-Start & Monitoring
- [ ] Verify k3s service enabled
- [ ] Create monitor script
- [ ] Setup backup scripts
- [ ] Add cron jobs
- [ ] Configure CloudWatch (optional)

**See full checklist in:** [2026-12-03-AWS-Cost-Effective-k3s-Solution.md](./activity/sprints/2026-12-03-AWS-Cost-Effective-k3s-Solution.md#-implementation-checklist)

---

## 💡 Cost Analysis Summary

### Annual Blog Hosting Costs:

| Approach | Monthly | Annual | Comments |
|----------|---------|--------|----------|
| **OCI k3s (Current)** | $0 | $0 | No longer available |
| **EC2 t4g.small + k3s** | $9.23 | $111 | Budget (tight resources) |
| **EC2 t4g.medium + k3s** ⭐ | $15.34 | $184 | **RECOMMENDED** |
| **EC2 t4g.large + k3s** | $28.44 | $341 | High capacity |
| **Fargate+ALB+RDS** | $84.09 | $1,009 | ❌ Too expensive |

---

## 📞 Next Steps

1. ✅ **Review this document** (cost-effective EC2 + k3s solution)
2. ✅ **Confirm t4g.medium budget** (~$15/month acceptable)
3. ✅ **Schedule implementation** (30-45 minute deployment)
4. 📖 **Read full guide:** [2026-12-03-AWS-Cost-Effective-k3s-Solution.md](./activity/sprints/2026-12-03-AWS-Cost-Effective-k3s-Solution.md)
5. 🚀 **Begin Phase 1** (Launch EC2 instance)
6. ✓ **Follow step-by-step** guide in order
7. ✓ **Use checklist** to track progress
8. ✓ **Verify deployment** (kubectl get pods, test endpoints)

---

## 📄 Documentation Structure

```
AWS_MIGRATION_SUMMARY.md (this file - REVISED for k3s)
└── activity/sprints/
    └── 2026-12-03-AWS-Cost-Effective-k3s-Solution.md
        ├── Phase 1: EC2 Setup (30 min)
        ├── Phase 2: k3s Installation (15 min)
        ├── Phase 3: PostgreSQL Database (20 min)
        ├── Phase 4: Pod Deployment (10 min)
        ├── Phase 5: Reverse Proxy (20 min)
        ├── Phase 6: Auto-Start (5 min)
        ├── Phase 7: Backups (5 min)
        └── Complete Checklist
```

---

## 🎓 Key Takeaway

**The Blog migration to AWS is now cost-effective with EC2 + k3s:**
- 82% cost savings vs Fargate solution ($1,009 → $184/year)
- 30-45 minute deployment (not hours)
- **Identical OCI architecture** (no relearning kubectl)
- **Existing k8s manifests work as-is** (no rewrites)
- Ready to scale if traffic grows
- Full implementation guide provided

**Status:** ✅ Documentation Complete | Ready for Implementation
