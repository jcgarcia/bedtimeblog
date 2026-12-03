# GitHub Container Registry Investigation - Blog Project

**Date:** December 3, 2026  
**Status:** In Progress - Waiting for Factory VM Jenkins

## Objective
Identify what container images exist for the Blog project in GitHub Container Registry (ghcr.io/jcgarcia/).

## Key Findings

### Current Jenkinsfile Status
- **File:** `~/GitProjects/Blog/Jenkinsfile`
- **Current behavior:** Builds Docker image locally (`docker build -t bedtime-blog:latest .`)
- **Missing:** Push to GitHub Container Registry (ghcr.io)
- **Issue:** No `docker push` commands in current Jenkinsfile

### Expected Images in ghcr.io
Based on existing documentation and k8s manifest:

1. **bedtime-blog** (API + Frontend combined)
   - Used in k8s-deployment.yaml
   - Should be tagged with: `latest`, `{BUILD_NUMBER}-{GIT_COMMIT_SHORT}`
   - **Current Status:** ❓ Unknown (pending factory VM Jenkins check)

2. **PostgreSQL Database Pod**
   - Should use: `postgres:16-alpine` from Docker Hub
   - OR custom image if Ingasti built one
   - **Current Status:** ❓ Unknown (pending factory VM Jenkins check)

### How to Check What's in GitHub Registry

#### Option 1: GitHub Web UI (Easiest)
Go to: https://github.com/jcgarcia?tab=packages

#### Option 2: GitHub CLI (needs valid token)
```bash
gh api -H "Accept: application/vnd.github+json" /user/packages?package_type=container
```

#### Option 3: Docker CLI (needs authentication)
```bash
docker pull ghcr.io/jcgarcia/bedtime-blog:latest
docker pull ghcr.io/jcgarcia/postgres:latest
```

#### Option 4: Query Factory VM Jenkins
Once Jenkins is fully running, check:
- Jenkins build history for Blog
- Build artifacts and console logs
- Registry credentials configured
- Image push confirmation in logs

## Next Steps

1. **Wait for Factory VM Jenkins to respond** (currently starting)
2. **Check Jenkins build history** for Blog project
3. **Look for registry push commands** in build logs
4. **Identify what images were actually pushed** to ghcr.io
5. **Update Jenkinsfile if needed** to push images to ghcr.io
6. **Verify images can be pulled** for k3s deployment

## Critical Questions

- [ ] Does factory VM Jenkins have Blog project configured?
- [ ] Has Blog ever been built on factory VM?
- [ ] What images exist in ghcr.io for jcgarcia user?
- [ ] Is ghcr authentication configured in Jenkins?
- [ ] Are database images available in registry?

## Files to Update (Once Registry is Verified)

- `Jenkinsfile` - Add registry push stage if missing
- `k8s-deployment.yaml` - Ensure correct image references
- `AWS_MIGRATION_SUMMARY.md` - Update with actual image information

---
**Created:** December 3, 2026  
**Updated:** Pending factory VM response
