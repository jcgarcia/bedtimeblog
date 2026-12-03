# GitHub Container Registry Setup for Blog AWS Migration

**Date:** December 3, 2026  
**Status:** Factory VM has SSH issues - proceeding without it  
**Goal:** Ensure Blog container images are built and pushed to ghcr.io

## Current Situation

**Jenkinsfile Status:**
- ✅ Builds Docker image locally: `docker build -t bedtime-blog:latest .`
- ❌ Does NOT push to GitHub Container Registry (ghcr.io)
- ❌ No registry credentials configured

**What We Need for AWS Migration:**
- ✅ Blog Docker image in ghcr.io (for k3s pod)
- ✅ PostgreSQL database image (postgres:16-alpine or custom)
- ✅ Proper k8s manifests with correct image references

## Action Plan

### Phase 1: Update Jenkinsfile to Push to Registry

**File:** `~/GitProjects/Blog/Jenkinsfile`

**Add this stage after "Build Docker Image":**

```groovy
stage('Push to Registry') {
  when {
    branch 'main'  // Only push from main branch
  }
  steps {
    script {
      withCredentials([usernamePassword(credentialsId: 'ghcr-credentials', usernameVariable: 'GHCR_USER', passwordVariable: 'GHCR_TOKEN')]) {
        // Login to GitHub Container Registry
        sh 'echo $GHCR_TOKEN | docker login ghcr.io -u $GHCR_USER --password-stdin'
        
        // Tag image with version and commit hash
        sh '''
          docker tag bedtime-blog:latest ghcr.io/jcgarcia/blog:latest
          docker tag bedtime-blog:latest ghcr.io/jcgarcia/blog:${BUILD_NUMBER}-${GIT_COMMIT:0:7}
        '''
        
        // Push to registry
        sh '''
          docker push ghcr.io/jcgarcia/blog:latest
          docker push ghcr.io/jcgarcia/blog:${BUILD_NUMBER}-${GIT_COMMIT:0:7}
        '''
        
        // Logout from registry
        sh 'docker logout ghcr.io || true'
      }
    }
  }
}
```

### Phase 2: Verify Registry Credentials in Jenkins

**Location:** Jenkins UI → Credentials → System → Global credentials

**Required credential:** `ghcr-credentials`
- **Type:** Username/Password
- **Username:** GitHub username (jcgarcia)
- **Password:** GitHub Personal Access Token (PAT) with `write:packages` scope

**If credential doesn't exist:**
1. Create GitHub PAT: https://github.com/settings/tokens
2. Add `write:packages` scope
3. Add credential to Jenkins UI with ID `ghcr-credentials`

### Phase 3: Update k8s Deployment Manifest

**File:** `~/GitProjects/Blog/k8s-deployment.yaml`

**Current (broken):**
```yaml
image: bedtime-blog:latest
```

**Update to:**
```yaml
image: ghcr.io/jcgarcia/blog:latest
```

**Also add image pull secret for private registry (if needed):**
```yaml
imagePullSecrets:
  - name: ghcr-credentials
```

### Phase 4: Handle Database Pod

**Option A: Use Official PostgreSQL Image**
```yaml
image: postgres:16-alpine
```

**Option B: Create Custom Database Image (if needed)**
If you need custom initialization or tools, create a Dockerfile in `database/`:
```dockerfile
FROM postgres:16-alpine
# Custom setup here
```

Then build and push:
```bash
docker build -t ghcr.io/jcgarcia/blog-db:latest database/
docker push ghcr.io/jcgarcia/blog-db:latest
```

## Files to Modify

### 1. Jenkinsfile (ADD registry push stage)
- **Path:** `~/GitProjects/Blog/Jenkinsfile`
- **Change:** Add "Push to Registry" stage
- **Impact:** Images will now be pushed to ghcr.io

### 2. k8s-deployment.yaml (UPDATE image references)
- **Path:** `~/GitProjects/Blog/k8s-deployment.yaml`
- **Change:** `bedtime-blog:latest` → `ghcr.io/jcgarcia/blog:latest`
- **Impact:** k3s will pull from GitHub registry instead of local

### 3. AWS_MIGRATION_SUMMARY.md (UPDATE with actual registry info)
- **Path:** `~/GitProjects/Blog/AWS_MIGRATION_SUMMARY.md`
- **Change:** Add actual image names/tags
- **Impact:** Migration docs match actual setup

## Testing Registry Push

After updating Jenkinsfile:

1. **Trigger a build on factory VM Jenkins**
   ```bash
   ssh factory 'docker ps | grep jenkins'
   ```

2. **Monitor build progress**
   - Wait for build to complete
   - Check "Push to Registry" stage logs

3. **Verify images in registry**
   ```bash
   docker pull ghcr.io/jcgarcia/blog:latest
   ```

4. **Check GitHub packages page**
   - https://github.com/jcgarcia?tab=packages
   - Should see `blog` package with tags

## AWS Migration Impact

Once registry is set up:

1. **EC2 k3s setup** can pull images directly:
   ```bash
   kubectl apply -f k8s-deployment.yaml
   ```

2. **No need to rebuild** - images already in registry

3. **Fast deployment** - 30-45 minutes total (vs Fargate 4-6 hours)

4. **Cost savings** - $15.34/month vs $84/month

## Current Blockers

- ⚠️ Factory VM SSH issues (working around)
- ? GitHub registry credentials in Jenkins (need to verify)
- ? Database image location (need to decide: official or custom)

## Next Steps

1. **Fix Jenkinsfile** to push to registry ← **START HERE**
2. **Verify registry credentials** in Jenkins UI
3. **Update k8s-deployment.yaml** with correct image refs
4. **Test registry push** with a manual build
5. **Proceed with AWS migration** Phase 1

---
**Created:** December 3, 2026  
**Status:** Ready to implement
**Estimated Time:** 1-2 hours (Jenkinsfile + k8s manifest updates)
