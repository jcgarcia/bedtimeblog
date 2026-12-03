# Factory VM Status & Impact on Blog Migration

**Date:** December 3, 2026  
**Status:** SSH Connection Issue (non-blocking for AWS migration)

---

## Current Situation

### Factory VM Status
- ✓ QEMU VM process running
- ✗ SSH service not responding (timeout during banner exchange)
- ✗ Jenkins not accessible
- ✗ Docker not accessible via SSH
- ✓ SSL certificate renewed

### What This Means

**For AWS Migration:** ✅ **NO IMPACT** - Images already built and in registry

**For Future Changes:** ⚠️ **BLOCKED** - Would need factory VM to rebuild images

---

## Why Factory VM Issues Don't Block AWS Migration

### Container Images Status ✅

All 4 production images already built and available:

| Image | Location | Status | Built |
|-------|----------|--------|-------|
| blog-backend | ghcr.io/jcgarcia | ✅ Ready | Previously |
| blog-frontend | ghcr.io/jcgarcia | ✅ Ready | Previously |
| blog-postgres | ghcr.io/jcgarcia | ✅ Ready | Previously |
| oidc-provider | ghcr.io/jcgarcia | ✅ Ready | Previously |

**Key fact:** These images were built by factory VM Jenkins in the past and are already in GitHub registry. They don't need to be rebuilt to deploy to AWS.

### AWS Deployment Path

```
1. GitHub Registry (pre-built images) ✅
       ↓
2. EC2 k3s cluster
       ↓
3. kubectl apply -f k8s-deployment.yaml
       ↓
4. Pods pull images from GitHub registry
       ↓
5. Blog running on AWS ✅
```

**No factory VM needed for this flow.** ✅

---

## Two Strategies

### Strategy A: Fix Factory VM First (Time-consuming)

**Timeline:** 30-60+ minutes

**Steps:**
1. Troubleshoot Alpine Linux SSH issue
2. Possibly rebuild VM from scratch
3. Verify Jenkins and Docker working
4. Then proceed with AWS migration

**Drawback:** Delays AWS migration by 1-2 hours

**Benefit:** Factory VM available for future image changes

---

### Strategy B: Deploy Now, Fix VM Later (Recommended)

**Timeline for AWS:** ~1 hour

**Steps:**
1. Launch EC2 Graviton + k3s
2. Deploy images from GitHub registry
3. Test and verify Blog running on AWS
4. Fix factory VM later when needed

**Benefit:** AWS migration complete in 1 hour, Blog live

**When to fix factory VM later:**
- Need to rebuild images
- Update application code
- Change container configuration
- Security updates

---

## Recommended Action

### ✅ **PROCEED WITH AWS MIGRATION NOW**

**Reason:**
- All images are ready in GitHub registry
- No rebuilds needed
- AWS deployment can happen immediately
- Factory VM can be fixed anytime (doesn't affect live Blog)

### After AWS Migration is Live

**Then fix factory VM:**
1. Determine root cause of SSH timeout
2. Rebuild if necessary
3. Verify Jenkins and Docker working
4. Test image building/pushing

---

## Troubleshooting Factory VM (For Reference)

If we decide to fix the VM now, here are potential causes:

### Possible Issues

1. **Alpine SSH daemon crashed**
   - SSH port listening but service not responding
   - Solution: SSH into serial console (if available) and restart

2. **Network/QEMU issue**
   - Port forwarding not working properly
   - Solution: Restart VM with fresh network config

3. **Disk corruption**
   - VM boot incomplete or filesystem corrupted
   - Solution: Rebuild from installation media

4. **Certificate renewal conflict**
   - Certificate renewal may have interrupted services
   - Solution: Restart SSH service, check Caddy logs

### Quick Recovery Attempts (if proceeding with fix)

```bash
# 1. Full VM restart
cd ~/vms/factory
./stop-factory.sh
sleep 10
./start-factory.sh
sleep 60

# 2. Try SSH with longer timeout
ssh -o ConnectTimeout=30 -o ConnectionAttempts=3 factory 'echo OK'

# 3. If still failing, check QEMU logs
ps aux | grep qemu-system-aarch64

# 4. As last resort, rebuild
cd ~/vms/factory
./stop-factory.sh
rm -f factory.qcow2  # Keep cache and data disks
./start-factory.sh   # Will recreate system disk
```

---

## Decision Matrix

| Scenario | Recommendation | Timeline |
|----------|---|----------|
| **Need Blog on AWS NOW** | Deploy immediately (Strategy B) | 1 hour |
| **Blog stability critical** | Deploy first, fix VM later | 1 hour + later |
| **Have time for full setup** | Fix VM first, then deploy | 2-3 hours |
| **Just curious about VM** | Skip for now, focus on AWS | 1 hour |

---

## AWS Migration Path (Strategy B - Recommended)

```
NOW:
  1. Launch EC2 (10 min)
  2. Install k3s (10 min)
  3. Create secrets (5 min)
  4. Deploy (5 min)
  5. Configure DNS/SSL (10 min)
  6. Verify (5 min)
  
TOTAL: ~1 hour → Blog Live on AWS ✅

LATER (If needed):
  - Fix factory VM SSH
  - Rebuild container images
  - Update Jenkinsfile
  - Set up CI/CD pipeline
```

---

## Files Ready for AWS

✅ k8s-deployment.yaml  
✅ AWS_MIGRATION_READY.md  
✅ DEPLOYMENT_SUMMARY.md  
✅ All 4 container images in registry  

**Everything needed. Ready to deploy.** 🚀

---

## Recommendation Summary

### ✅ **GO WITH AWS DEPLOYMENT NOW**

- Images ready ✅
- Manifests ready ✅
- Documentation ready ✅
- Blog can be live in 1 hour ✅
- Factory VM issue is non-blocking ✅
- Can fix VM anytime later ✅

**Next step:** Launch EC2 Graviton instance

---

**Prepared by:** Julio Cesar  
**Date:** December 3, 2026  
**Status:** Ready for AWS deployment despite factory VM issues
