# Blog AWS Migration - Ready to Deploy ✅

**Date:** December 3, 2026  
**Status:** READY FOR DEPLOYMENT  
**Container Images:** Pre-built and in GitHub registry

---

## 🎯 Objective

Migrate Blog from OCI k3s to AWS EC2 (Graviton ARM64) with k3s. Reuse existing container images from GitHub Container Registry.

---

## ✅ What's Ready

### Container Images (In GitHub Registry)

| Component | Image | Status | Registry |
|-----------|-------|--------|----------|
| **API Backend** | `blog-backend:latest` | ✅ Ready | ghcr.io/jcgarcia |
| **Frontend** | `blog-frontend:latest` | ✅ Ready | ghcr.io/jcgarcia |
| **OIDC Provider** | `oidc-provider:latest` | ✅ Ready | ghcr.io/jcgarcia |
| **PostgreSQL** | `blog-postgres:latest` | ✅ Ready | ghcr.io/jcgarcia |

**Total:** 4 pre-built, production-ready images. No rebuilds needed.

### Kubernetes Manifests

**File:** `k8s-deployment.yaml`

**Contains:**
- API Backend Deployment (port 8800)
- Frontend Deployment (port 5173)
- OIDC Provider Deployment (port 3000)
- PostgreSQL Database Deployment (port 5432)
- Kubernetes Services for pod-to-pod communication
- Secret references for secure configuration

**Uses:**
- `imagePullPolicy: Always` - Ensures latest images from registry
- Kubernetes Secrets for sensitive data (passwords, tokens)
- Service discovery via Kubernetes DNS

---

## 📋 AWS Migration Checklist

### Phase 1: EC2 Setup (30 minutes)

- [ ] Launch EC2 Graviton (t4g.medium or larger)
  - **AMI:** Ubuntu 22.04 ARM64 (or Alpine)
  - **Region:** Same as other services
  - **Storage:** 50GB+ (for database, media, logs)
  
- [ ] Install k3s
  ```bash
  curl -sfL https://get.k3s.io | sh -
  ```

- [ ] Configure kubeconfig locally
  ```bash
  scp ubuntu@ec2-instance:/etc/rancher/k3s/k3s.yaml ~/.kube/config-blog
  ```

### Phase 2: Create Kubernetes Secrets (10 minutes)

```bash
kubectl create secret generic blog-secrets \
  --from-literal=db-password=YOUR_PASSWORD \
  --from-literal=jwt-secret=YOUR_JWT_SECRET \
  --from-literal=google-client-id=YOUR_GOOGLE_CLIENT_ID \
  --from-literal=google-client-secret=YOUR_GOOGLE_CLIENT_SECRET \
  --from-literal=oidc-database-url=YOUR_OIDC_DB_URL
```

### Phase 3: Deploy Applications (5 minutes)

```bash
kubectl apply -f k8s-deployment.yaml
```

**Verify deployment:**
```bash
kubectl get pods
kubectl get svc
kubectl logs -f deployment/bedtime-blog-api
```

### Phase 4: Configure Networking (10 minutes)

**Option A: Caddy Reverse Proxy (Recommended)**
- Route external traffic to EC2 k3s services
- Terminate SSL/TLS
- Load balance across replicas

**Option B: Kubernetes Ingress**
- Use k3s built-in Traefik
- Configure DNS pointing to EC2 instance
- Auto HTTPS via Let's Encrypt

**Option C: AWS ALB** (if using VPC)
- Target group → k3s service
- SSL termination at ALB
- Route53 DNS

### Phase 5: Database Backups (5 minutes)

**Existing System:**
- Blog admin console manages backups
- Backups stored in S3 bucket (same as media)
- No manual PostgreSQL scripts needed

**Verify:**
```bash
# Check S3 bucket access from EC2
aws s3 ls s3://your-blog-bucket/backups/
```

### Phase 6: Media Storage (5 minutes)

**Configuration:**
- S3 bucket access credentials → Backend environment
- Backend pod serves media files via S3
- No local storage needed (use EBS if required)

### Phase 7: DNS & SSL (5 minutes)

- [ ] Update DNS to point to EC2 instance IP
- [ ] SSL certificate (Let's Encrypt auto or existing)
- [ ] Test HTTPS connection

---

## 🚀 Deployment Commands

### Quick Deploy (All-in-One)

```bash
# 1. SSH to EC2 instance
ssh ubuntu@your-ec2-instance

# 2. Copy kubeconfig locally
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config-blog
sudo chown $USER:$USER ~/.kube/config-blog

# 3. Create secrets (replace with real values)
kubectl --kubeconfig ~/.kube/config-blog create secret generic blog-secrets \
  --from-literal=db-password='your-secure-password' \
  --from-literal=jwt-secret='your-jwt-secret' \
  --from-literal=google-client-id='your-google-id' \
  --from-literal=google-client-secret='your-google-secret' \
  --from-literal=oidc-database-url='postgresql://localhost:5432/oidc'

# 4. Deploy applications
kubectl --kubeconfig ~/.kube/config-blog apply -f k8s-deployment.yaml

# 5. Verify deployment
kubectl --kubeconfig ~/.kube/config-blog get pods
kubectl --kubeconfig ~/.kube/config-blog get svc
```

### Verify Each Component

```bash
# Check all pods are running
kubectl get pods -A

# Check services
kubectl get svc -A

# View API logs
kubectl logs -f deployment/bedtime-blog-api

# View Frontend logs
kubectl logs -f deployment/bedtime-blog-frontend

# View Database logs
kubectl logs -f deployment/bedtime-blog-postgres

# Check OIDC provider
kubectl logs -f deployment/oidc-provider
```

### Test Connectivity

```bash
# From EC2 instance - test internal DNS
kubectl run -it --rm debug --image=alpine --restart=Never -- \
  wget -O- http://bedtime-blog-api:8800

# Test frontend
kubectl port-forward svc/bedtime-blog-frontend 5173:5173
# Then access http://localhost:5173

# Test API
kubectl port-forward svc/bedtime-blog-api 8800:8800
# Then access http://localhost:8800

# Test OIDC
kubectl port-forward svc/oidc-provider 3000:3000
# Then access http://localhost:3000
```

---

## 💰 Cost Analysis

| Component | Hourly | Monthly | Annual |
|-----------|--------|---------|--------|
| **EC2 t4g.medium** | $0.0084 | $15.34 | $184 |
| **EBS Storage** (50GB) | - | $5.00 | $60 |
| **Networking** (est.) | - | $2.00 | $24 |
| **Data Transfer** (est.) | - | $5.00 | $60 |
| **Total** | **$0.0084** | **~$27/mo** | **~$328/year** |

**vs Fargate Solution:**
- Fargate + ALB + RDS = $84/month ($1,009/year)
- EC2 k3s = $27/month ($328/year)
- **Savings: 68%** ✅

**Cost Notes:**
- EC2 Graviton (ARM64) is 20% cheaper than x86
- k3s is lightweight (no Kubernetes control plane costs)
- Shared resources = lower overhead
- S3 for media/backups billed separately (same as before)

---

## 🔍 Troubleshooting

### Pod Won't Start

```bash
# Check pod status
kubectl describe pod bedtime-blog-api

# Check image pull errors
kubectl logs bedtime-blog-api

# Common issues:
# - Image not found in registry → check image name/tag
# - Secret not found → verify kubectl create secret ran
# - Port already in use → check for conflicts
```

### Database Connection Failed

```bash
# Check PostgreSQL pod
kubectl logs deployment/bedtime-blog-postgres

# Verify service DNS resolution
kubectl run -it --rm debug --image=alpine --restart=Never -- \
  nslookup bedtime-blog-postgres

# Test connection from API
kubectl exec -it deployment/bedtime-blog-api -- \
  psql -h bedtime-blog-postgres -U postgres -d bedtime_blog
```

### Image Pull Errors

```bash
# Verify image exists in registry
docker pull ghcr.io/jcgarcia/blog-backend:latest

# Check image pull secrets (if private registry)
kubectl get secrets

# Re-create secrets if needed
kubectl delete secret blog-secrets
kubectl create secret generic blog-secrets ...
```

### Services Not Communicating

```bash
# Test DNS from pod
kubectl run -it --rm debug --image=alpine --restart=Never -- sh
nslookup bedtime-blog-api
nslookup bedtime-blog-postgres

# Test from pod to pod
kubectl exec -it deployment/bedtime-blog-api -- \
  curl http://bedtime-blog-postgres:5432
```

---

## 📊 Pre-Deployment Checklist

- [ ] AWS Account & EC2 instance launched
- [ ] EC2 security groups allow ports: 22 (SSH), 80 (HTTP), 443 (HTTPS)
- [ ] k3s installed and running on EC2
- [ ] kubeconfig copied to local machine
- [ ] GitHub Container Registry images verified (4 images present)
- [ ] S3 bucket access configured (for backups/media)
- [ ] Kubernetes secrets created with real values
- [ ] DNS records ready to update
- [ ] SSL certificate acquired (Let's Encrypt or existing)
- [ ] Backup plan verified (S3 integration working)

---

## ✨ Post-Deployment Verification

1. **API Health Check**
   ```bash
   curl http://your-domain:8800/health
   ```

2. **Frontend Load**
   ```bash
   curl http://your-domain:5173
   ```

3. **Database Connection**
   ```bash
   kubectl exec -it deployment/bedtime-blog-postgres -- \
     psql -U postgres -d bedtime_blog -c "SELECT version();"
   ```

4. **OIDC Configuration**
   ```bash
   curl http://your-domain:3000/.well-known/openid-configuration
   ```

5. **S3 Access from API**
   - Upload media via blog admin console
   - Verify file appears in S3 bucket

6. **Database Backup**
   - Trigger backup from blog admin console
   - Verify backup file in S3 bucket

---

## 📚 Reference Files

- **k8s Manifests:** `k8s-deployment.yaml` (complete deployment spec)
- **Previous Docs:** `AWS_MIGRATION_SUMMARY.md` (migration strategy)
- **Cost Analysis:** `AWS_MIGRATION_SUMMARY.md` (detailed breakdown)

---

## ⏱️ Estimated Timeline

| Phase | Time | Cumulative |
|-------|------|-----------|
| EC2 Setup | 30 min | 30 min |
| Secrets | 10 min | 40 min |
| Deploy | 5 min | 45 min |
| Networking | 10 min | 55 min |
| Verify | 10 min | 65 min |
| **Total** | | **~1 hour** |

Compare to Fargate solution: **4-6 hours** ✅

---

## 🎯 Success Criteria

- [ ] All 4 pods running: `kubectl get pods` → all RUNNING
- [ ] All services have ClusterIP: `kubectl get svc`
- [ ] API responds to requests
- [ ] Frontend loads in browser
- [ ] Database accessible from API
- [ ] S3 backups working
- [ ] DNS resolves to EC2 instance
- [ ] HTTPS works with valid certificate

---

**Created:** December 3, 2026  
**Status:** READY FOR DEPLOYMENT  
**Maintainer:** Julio Cesar  
**Last Updated:** December 3, 2026

---

## Next Steps

1. Launch EC2 Graviton instance
2. Install k3s
3. Configure kubeconfig
4. Create secrets
5. Deploy with `kubectl apply -f k8s-deployment.yaml`
6. Configure DNS and SSL
7. Verify all components working

Ready? 🚀
