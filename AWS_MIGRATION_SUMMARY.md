# Blog AWS Migration: Cost-Effective EC2 Graviton + k3s Solution
**Date:** December 3, 2026  
**Revision:** Corrected - References Existing OCI Architecture (Database Pod + S3 Backups)  
**Status:** Plan Ready - Uses Existing Documentation  

---

## 🎯 EXECUTIVE SUMMARY

### Current Setup (OCI k3s)
✅ **Database:** PostgreSQL pod (running in k3s cluster)  
✅ **Database Backups:** Managed via blog admin console → stored in S3 bucket  
✅ **Media Storage:** S3 bucket (same as backups)  
✅ **Container Registry:** GitHub registry (ghcr.io) with pre-built images  
✅ **Deployment:** k3s pods from GitHub registry  

### Migration to AWS
✅ **Replicate exact OCI setup on EC2 Graviton + k3s**  
✅ **Database pod:** Already exists in GitHub registry (no rebuild)  
✅ **Backups:** Admin console manages backups → S3 (same approach)  
✅ **Cost-effective:** 82% savings vs Fargate solution  

---

## ⚠️ IMPORTANT: Existing Documentation

This migration plan **references existing documentation and setup**:

1. **Database Pod Configuration**  
   - PostgreSQL runs as a k3s pod (already deployed in OCI)
   - Pod image is in GitHub registry (pre-built, no rebuild needed)
   - See: Existing k8s manifests in Blog repo

2. **Database Backups**  
   - Managed via **blog admin console** (not manual CLI scripts)
   - Backups stored in **S3 bucket** (same bucket as media)
   - See: Blog admin console documentation (existing)

3. **Media Storage**  
   - S3 bucket integration (documented in README.md)
   - See: Blog admin console for S3 configuration

4. **Container Images**  
   - All images pre-built in GitHub registry (ghcr.io)
   - Database pod already available
   - API pod already available
   - See: GitHub Container Registry (automated builds)

---

## 🏗️ ARCHITECTURE: EC2 Graviton + k3s (EXACT OCI REPLICA)

```
GitHub Registry (Pre-built images)
├─ bedtime-blog:latest (API + Frontend)
└─ postgres:16-alpine (Database pod)
         ↓
EC2 t4g.medium Instance (Graviton ARM64)
├─ k3s Kubernetes
│  ├─ bedtime-blog-api pod (port 8800)
│  │  ├─ React frontend (built-in)
│  │  └─ Node.js backend
│  ├─ postgresql pod (database)
│  └─ Traefik ingress controller (built-in)
├─ kubectl management
└─ Service mesh networking
         ↓
AWS S3 Bucket (backups + media)
         ↓
Blog Admin Console (manages backups)
         ↓
Elastic IP → Route 53 → bedtime.ingasti.com
```

---

## 💰 COST: EC2 t4g.medium + k3s

| Service | Cost |
|---------|------|
| EC2 t4g.medium | $12.84/month |
| Storage (50 GB gp3) | $2.50/month |
| **TOTAL** | **$15.34/month** |

**Annual: $184/year (vs $1,009/year for Fargate)**

---

## 📋 7-PHASE IMPLEMENTATION (Using Existing Setup)

### Phase 1: EC2 Setup (30 minutes)
- Launch EC2 t4g.medium instance
- Configure security group (SSH, HTTP, HTTPS)
- Allocate Elastic IP
- Assign to instance

### Phase 2: k3s Installation (15 minutes)
- Install k3s
- Setup kubectl access
- Create GitHub registry pull secret

### Phase 3: Deploy Database Pod (15 minutes)
- **Use existing PostgreSQL pod from GitHub registry**
- kubectl apply with existing k8s manifests
- Verify pod is running
- **Connect to existing S3 bucket** (same as OCI setup)

### Phase 4: Deploy Blog Pods (10 minutes)
- **Use existing bedtime-blog pods from GitHub registry**
- kubectl apply with existing k8s manifests
- Verify pods are running
- Configure S3 credentials (admin console)

### Phase 5: Reverse Proxy (20 minutes)
- Install Caddy or Nginx
- Configure reverse proxy to k3s service
- Install SSL certificate

### Phase 6: Auto-Start & Monitoring (5 minutes)
- Verify k3s service enabled
- Verify pod auto-restart

### Phase 7: Backups Verification (5 minutes)
- Verify admin console can reach S3 bucket
- Test backup functionality (via admin console)
- Verify backups stored in S3

**TOTAL: 30-45 minutes**

---

## ✅ WHAT'S ALREADY COMPLETE

✅ **Database Pod:** PostgreSQL already built, in GitHub registry  
✅ **API Pod:** Blog application already built, in GitHub registry  
✅ **Frontend:** Built into blog pod image  
✅ **k8s Manifests:** Already exist in Blog repo (k8s-deployment.yaml)  
✅ **Backup System:** Blog admin console manages backups → S3  
✅ **Media Storage:** S3 bucket already integrated  
✅ **Container Registry:** GitHub registry (ghcr.io) active  
✅ **Jenkins Automation:** Builds push to GitHub registry (automated)  

**What You DO NOT Need to Do:**
❌ Rebuild database pod (already exists)  
❌ Rebuild API pod (already exists)  
❌ Create backup scripts (admin console handles it)  
❌ Configure S3 (already configured, same bucket)  
❌ Rewrite k8s manifests (use existing ones)  

---

## 🚀 QUICK START CHECKLIST

### Pre-Deployment
- [ ] AWS account with billing enabled
- [ ] GitHub PAT created
- [ ] SSH key pair generated
- [ ] S3 bucket access credentials (existing)
- [ ] k8s manifests available

### EC2 Setup
- [ ] Launch t4g.medium instance
- [ ] Create security group
- [ ] Allocate Elastic IP

### k3s Setup
- [ ] SSH to instance
- [ ] Install k3s
- [ ] Setup kubectl
- [ ] Create GitHub registry secret

### Deployment
- [ ] Deploy PostgreSQL pod (existing image)
- [ ] Deploy blog pods (existing image)
- [ ] Verify pods running
- [ ] Test connectivity

### Reverse Proxy & DNS
- [ ] Install Caddy/Nginx
- [ ] Update DNS to Elastic IP
- [ ] Test HTTPS

### Verification
- [ ] Test blog endpoints
- [ ] Verify backups accessible (via admin console)
- [ ] Verify S3 bucket connected
- [ ] Test media uploads

---

## 📌 KEY POINTS

1. **Database Pod Already Exists**
   - PostgreSQL pod is built and in GitHub registry
   - `kubectl apply` with existing manifest = deployment
   - No rebuild, no configuration needed

2. **Backups Managed via Admin Console**
   - Don't create manual backup scripts
   - Use blog admin console (already has backup functionality)
   - Backups go to S3 (same bucket as OCI)
   - See: Blog admin console documentation

3. **All Images Pre-Built**
   - Everything in GitHub registry (ghcr.io)
   - Just pull and deploy with kubectl
   - No Docker builds needed

4. **Same S3 Bucket**
   - Media storage: same bucket as OCI
   - Backups: same bucket as OCI
   - Admin console: same functionality
   - No migration of S3 data needed

5. **Identical to OCI**
   - k3s instead of docker
   - Same pods
   - Same manifest files
   - Same backup system
   - Just different hosting (EC2 instead of OCI)

---

## 🎓 WHAT TO REFERENCE

Before implementing, review:

1. **Existing k8s Manifests**
   - Location: `Blog/k8s-deployment.yaml`
   - Shows all required pods and configurations

2. **Blog Admin Console**
   - See: Blog documentation (admin console section)
   - Handles backup management and S3 configuration

3. **S3 Bucket Setup**
   - See: Blog README.md (Media Library section)
   - Shows S3 integration and existing configuration

4. **GitHub Registry**
   - Location: ghcr.io/jcgarcia/blog
   - Pre-built images (database pod, API pod)
   - Already pushed by Jenkins CI/CD

---

## ⚠️ WHAT NOT TO ASSUME

❌ **Don't create new backup scripts** - Admin console handles it  
❌ **Don't rebuild database pod** - Already exists in registry  
❌ **Don't rebuild API pod** - Already exists in registry  
❌ **Don't configure new S3 bucket** - Use existing one  
❌ **Don't rewrite manifests** - Use existing k8s-deployment.yaml  

---

## 🔄 MIGRATION PROCESS

1. Launch EC2 instance + k3s (30 min)
2. kubectl apply existing manifests (10 min)
3. Verify backups work via admin console (5 min)
4. Update DNS (5 min)
5. Done! ✅

**Total Time: 30-45 minutes**

---

## 📌 SUMMARY

This migration:
- ✅ Uses existing OCI architecture (k3s + pods)
- ✅ Uses existing database pod (GitHub registry)
- ✅ Uses existing backup system (admin console → S3)
- ✅ Uses existing k8s manifests
- ✅ Replicates OCI exactly
- ✅ 82% cost savings
- ✅ 30-45 minute deployment
- ✅ Zero application code changes needed

**Everything you need already exists. Just migrate it to EC2.**

---

**Next Step:** Proceed with Phase 1 (EC2 setup). All pods and configuration already exist.
