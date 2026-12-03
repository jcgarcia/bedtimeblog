# Blog Website AWS Migration: Complete Status & Plan
**Date:** December 3, 2026  
**Status:** Planning Phase - Ready for Implementation  
**Effort:** 6-10 hours  
**Cost:** ~$70-100/month  

---

## 📊 MIGRATION STATUS SUMMARY

### ✅ WHAT'S COMPLETE & WORKING (Ready for AWS)
1. **React Frontend** - Vite build to `/client/dist` (production-ready)
2. **Node.js Backend** - Express with Cognito + legacy DB auth
3. **Dockerfile** - Multi-stage build, optimized for production
4. **pnpm Monorepo** - 2 workspaces (api, client) properly configured
5. **PostgreSQL** - Running on OCI (data to be migrated)
6. **Git Workflow** - Public/WIP repos with proper separation
7. **Docker Compose** - Local development ready
8. **Jenkins Pipeline** - Basic structure exists (Checkout, Build stages)

### ⚠️ PARTIALLY COMPLETE
- **Jenkinsfile** - Build stages done, Deploy stage is stubbed ("Deploy step here")
- **Environment Variables** - Template exists, needs AWS-specific values
- **AWS Terraform** - Skeleton in `/docs/archive/AWS_RDS_Migration/` (unused)

### ❌ NOT STARTED / MISSING
- **AWS Infrastructure** (VPC, ALB, ECS, RDS, ECR, ACM)
- **AWS Credentials** in Jenkins
- **Database Migration** from OCI to AWS RDS
- **Jenkinsfile Deploy Stage** (ECR push, ECS update)
- **Health Check Endpoint** (`/health` endpoint)
- **Route 53/DNS** Configuration
- **Activity Logging** for migration tracking

---

## 🎯 KEY DELIVERABLES CREATED

### Documentation Files Created in `activity/sprints/`

1. **2026-12-03-AWS-Migration-Status.md** (7.3 KB)
   - Detailed current vs target architecture
   - What's done/missing breakdown
   - Current OCI Kubernetes diagram
   - Target AWS architecture diagram
   - Dependencies & blockers analysis

2. **2026-12-03-AWS-Migration-Part1-Infrastructure.md** (5.9 KB)
   - Step 1.1: VPC & networking setup
   - Step 1.2: Security groups (ALB, App, RDS)
   - Step 1.3: RDS PostgreSQL creation
   - Step 1.4: ECR repository setup
   - Step 1.5: ACM SSL certificate
   - Step 1.6: IAM roles & policies
   - Step 1.7: Application Load Balancer
   - Step 1.8: Target group configuration
   - **Effort:** 2-3 hours

3. **2026-12-03-AWS-Migration-Part2-Database-Jenkins.md** (7.5 KB)
   - Step 2.1-2.4: PostgreSQL migration (OCI → RDS)
   - Step 3.1-3.4: Jenkins setup & ECS configuration
   - Database backup & restore procedures
   - Environment variables for AWS RDS
   - Updated Jenkinsfile with ECR push & ECS deploy
   - ECS cluster, task definition, service setup
   - **Effort:** 1-2 hours

4. **2026-12-03-AWS-Migration-Part3-DNS-Deployment.md** (9.5 KB)
   - Step 4.1: Get ALB DNS name
   - Step 4.2: Route 53 configuration
   - Step 4.3: HTTPS testing
   - Step 4.4: ALB health check verification
   - Step 5: Smoke tests & performance baseline
   - Step 6: Cutover procedure with rollback plan
   - Step 7: Post-deployment cleanup
   - **Effort:** 1-2 hours

5. **2026-12-03-AWS-Migration-Complete-Checklist.md** (14.3 KB)
   - **Pre-Migration:** Account, code, documentation prep
   - **Phase 1 Checklist:** Infrastructure (VPC, ALB, RDS, ECR, ACM, IAM)
   - **Phase 2 Checklist:** Database migration & Jenkins setup
   - **Phase 3 Checklist:** DNS configuration
   - **Phase 4 Checklist:** Testing & validation
   - **Phase 5 Checklist:** Monitoring & alerting
   - **Phase 6 Checklist:** Cutover preparation
   - **Phase 7 Checklist:** Cutover execution
   - **Post-Migration:** Ongoing monitoring & optimization
   - **Rollback Procedures** with decision tree
   - **Success Criteria** for completed migration

6. **2026-12-03-AWS-Migration-Quick-Reference.md** (6.3 KB)
   - Executive summary (status, effort, cost)
   - What's done/missing table
   - 3-phase quick start guide
   - AWS resources & pricing table
   - Architecture comparison (OCI vs AWS)
   - Credentials reference
   - Testing checklist
   - Troubleshooting quick links

---

## 🏗️ AWS INFRASTRUCTURE OVERVIEW

### Target Architecture
```
GitHub Repo (Webhook)
        ↓
    Jenkins Build
        ↓
   AWS ECR Registry
        ↓
AWS Application Load Balancer (HTTPS:443)
        ↓
   ECS Fargate (2-4 tasks)
   Blog App (Port 8800)
        ↓
   AWS RDS PostgreSQL
   (Multi-AZ, Automated backups)
        ↓
Route 53 / External DNS
bedtime.ingasti.com
```

### AWS Resources Required
| Resource | Name | Type | Est. Cost |
|----------|------|------|-----------|
| Networking | blog-vpc | VPC | Free |
| Load Balancer | blog-alb | ALB (1,000 req/day) | $16.24/month |
| Container Runtime | blog-cluster | ECS Fargate (0.5 vCPU, 1 GB, 2-4 tasks) | $18.64/month |
| Database | blog-db | RDS PostgreSQL t4g.micro (Multi-AZ, 50GB) | $43.80/month |
| Data Transfer | Egress | <10 GB/month | $0.00/month* |
| CloudWatch | Logs | 5 GB retention (30 days) | $0.16/month |
| Backups | Snapshots | 50 GB monthly snapshot | $4.75/month |
| Registry | blog | ECR | Free (< 1GB) |
| SSL/TLS | - | ACM | Free |
| DNS | - | Route 53 | $0.50/month |
| **Total Monthly Estimate** | - | - | **$84.09/month** |
| **Total Annual Estimate** | - | - | **$1,009/year** |

*Covered by AWS free tier (100 GB/month included)

---

## 📋 IMPLEMENTATION ROADMAP

### Phase 1: Infrastructure Setup (2-3 hours)
- [ ] Create VPC with public & private subnets
- [ ] Create 3 security groups (ALB, App, RDS)
- [ ] Provision RDS PostgreSQL instance
- [ ] Create ECR repository
- [ ] Request ACM certificate
- [ ] Create IAM roles for ECS
- [ ] Create ALB with HTTPS listener
- [ ] Create target group with health checks

### Phase 2: Database & Jenkins (1-2 hours)
- [ ] Export database from OCI (pg_dump)
- [ ] Restore database to RDS (pg_restore)
- [ ] Add AWS credentials to Jenkins
- [ ] Update Jenkinsfile with ECR push & ECS deploy
- [ ] Create ECS cluster
- [ ] Register ECS task definition
- [ ] Create ECS service with 2 tasks

### Phase 3: DNS & Deployment (1-2 hours)
- [ ] Configure Route 53 or external DNS
- [ ] Test HTTPS connection
- [ ] Verify ALB health checks
- [ ] Run smoke tests
- [ ] Execute cutover (DNS switch)
- [ ] Monitor for 1-4 hours
- [ ] Archive or scale down OCI deployment

### Phase 4: Post-Deployment (Ongoing)
- [ ] Monitor CloudWatch for 24+ hours
- [ ] Optimize ECS task size if needed
- [ ] Review actual AWS costs
- [ ] Configure cost alerts
- [ ] Document runbook for AWS operations
- [ ] Train team on new AWS deployment

---

## ✅ QUICK CHECKLIST TO START

**Prerequisites:**
- [ ] AWS account with billing enabled
- [ ] IAM user created (ECR + ECS permissions)
- [ ] `psql` (PostgreSQL client) installed
- [ ] `aws` CLI installed
- [ ] Jenkins access
- [ ] GitHub access to Blog-wip
- [ ] 3-5 hours available for infrastructure setup

**To Begin:**
1. Read: `2026-12-03-AWS-Migration-Status.md` (understand current state)
2. Follow: `2026-12-03-AWS-Migration-Part1-Infrastructure.md` (AWS setup)
3. Use: `2026-12-03-AWS-Migration-Complete-Checklist.md` (track progress)
4. Reference: `2026-12-03-AWS-Migration-Quick-Reference.md` (quick answers)

---

## 💰 DETAILED AWS COST BREAKDOWN

### Monthly Recurring Costs (Recommended Configuration)

| Service | Instance Type | Usage | Monthly Cost |
|---------|--------------|-------|--------------|
| Application Load Balancer | ALB | 1,000 req/day avg | $16.24 |
| ECS Fargate | 0.5 vCPU, 1 GB (2-4 tasks) | 24/7 running | $18.64 |
| RDS PostgreSQL | db.t4g.micro Multi-AZ | 50 GB database | $43.80 |
| Data Transfer | Egress | <10 GB/month | $0.00* |
| CloudWatch Logs | Log storage | 30-day retention | $0.16 |
| RDS Snapshots | Manual backups | 50 GB monthly | $4.75 |
| Route 53 | DNS queries | 50K queries/month | $0.50 |
| **TOTAL** | | | **$84.09** |

*Covered by 100 GB/month AWS free tier

### Cost by Traffic Level

| Traffic Level | Daily Visitors | Monthly Cost | Annual Cost |
|---|---|---|---|
| **Light (Dev/Test)** | ~100 | $19 | $228 |
| **Standard (Blog)** | 1,000-2,000 | $84 | $1,009 |
| **High Load** | 5,000+ | $126 | $1,512 |

### Cost Drivers & Optimization
- **ALB:** Minimum $16/month (even idle). No way to reduce without removing it.
- **ECS:** Scale automatically 2→4 tasks on demand. Adjust vCPU/memory if needed.
- **RDS:** Multi-AZ adds $31/month but ensures 99.99% uptime. Single-AZ saves money.
- **Data Transfer:** Covered by free tier for typical blog traffic.
- **Free Services:** ECR, ACM certificates, cluster management included.

**Quick Savings Options:**
- Use Cloudflare DNS instead of Route 53: **-$0.50/month**
- Single-AZ RDS (risky): **-$31.54/month**
- Smaller tasks (0.25 vCPU): **-$5/month** but slower performance

### Cost Comparison

| Infrastructure | Monthly Cost | Annual Cost | Scaling Limit |
|---|---|---|---|
| **OCI Always Free** | $0 | $0 | Low (~1-2K visits/day) |
| **AWS Production** | $84 | $1,009 | Unlimited |
| **Additional Investment** | +$84 | +$1,009 | Access to full AWS ecosystem |

### Detailed Cost Analysis Document
For complete cost breakdown by service, optimization strategies, and cost tracking setup:
👉 **See:** `2026-12-03-AWS-Cost-Analysis.md` (14 KB, comprehensive pricing details)

---

**No Critical Blockers** - All code is ready, infrastructure just needs setup.

**Important Considerations:**
1. **Database Migration:** Plan for downtime or use read replica for zero-downtime
2. **DNS Cutover:** Requires Cloudflare/Route 53 access, affects traffic routing
3. **Cost:** AWS ALB is $0.006/hour ($16/month minimum), budget accordingly
4. **Team Training:** Team should understand new AWS deployment workflow
5. **Monitoring:** Set up CloudWatch alarms for errors, latency, database connections

---

## 📞 NEXT STEPS

1. **Review Status Document**
   ```bash
   cat ~/GitProjects/Blog-wip/activity/sprints/2026-12-03-AWS-Migration-Status.md
   ```

2. **Follow Infrastructure Guide (Phase 1)**
   ```bash
   cat ~/GitProjects/Blog-wip/activity/sprints/2026-12-03-AWS-Migration-Part1-Infrastructure.md
   ```

3. **Use Complete Checklist**
   ```bash
   cat ~/GitProjects/Blog-wip/activity/sprints/2026-12-03-AWS-Migration-Complete-Checklist.md
   ```

4. **Quick Reference** (anytime you need quick answers)
   ```bash
   cat ~/GitProjects/Blog-wip/activity/sprints/2026-12-03-AWS-Migration-Quick-Reference.md
   ```

---

## 🎓 LEARNING RESOURCES

- AWS Fargate: https://docs.aws.amazon.com/fargate/
- AWS RDS: https://docs.aws.amazon.com/rds/
- Application Load Balancer: https://docs.aws.amazon.com/elasticloadbalancing/
- ECS: https://docs.aws.amazon.com/ecs/
- ACM: https://docs.aws.amazon.com/acm/

---

**Migration Status:** 🟡 Ready for Planning Phase  
**Last Updated:** December 3, 2026  
**Documents:** 6 files, ~50 KB of detailed instructions  
**Estimated Time to Execute:** 6-10 hours  
**Estimated Monthly Cost:** $70-100

---
