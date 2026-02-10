## 1️⃣ High-level ownership boundary (important context)

```
┌──────────────────────────────┐
│        6sense (You)          │
│  Jenkins CI/CD Infrastructure│
└──────────────┬───────────────┘
               │
               ▼
┌───────────────────────────────┐
│        Client (AWS)           │
│  ECR, ECS Fargate, ALB, VPC   │
└───────────────────────────────┘

```
- 6sense builds and deploys
- Client runs and pays for runtime

## 2️⃣ End-to-end deployment flow (core diagram)

```
Developer
   │
   │  (git push / PR merge)
   ▼
GitHub Repository
   │
   │  Webhook
   ▼
Jenkins (6sense-owned)
   │
   ├─► Checkout code
   ├─► Lint & Tests
   ├─► Docker Build
   ├─► Tag image (git-sha)
   │
   ├─► Authenticate to Client AWS
   │
   ├─► Push Image to Client ECR
   │
   ├─► Render Task Definition
   │     (new image tag)
   │
   ├─► Register ECS Task Definition (new revision)
   │
   ├─► Update ECS Service
   │
   └─► Wait for Service Stability
            │
            ▼
     ECS Fargate Tasks (New)
            │
            ▼
     ALB Target Group Health Check
            │
        ┌───┴─────────┐
        │             │
   Healthy        Unhealthy
        │             │
        ▼             ▼
 Deployment        Rollback
 Success        (previous revision)

```

## 3️⃣ Runtime request flow (after deployment)

```
User / Browser / Client App
          │
          ▼
   DNS (Route53)
          │
          ▼
   Application Load Balancer (ALB)
          │
          ▼
   ECS Fargate Service
   ┌───────────────┐
   │   Task #1     │
   │   Task #2     │  ← autoscaled
   │   Task #N     │
   └───────────────┘
          │
          ▼
     Application Logic
          │
          ▼
   Managed Services
   (RDS / Redis / S3)

```

## 4️⃣ Staging vs Production flow (deployment control)

### Staging

```
beta branch
     │
     ▼
Jenkins
     │
     ▼
ECR → ECS (staging)
     │
     ▼
ALB (staging)

```
- Fully automatic
- No manual approval
- Used for validation

### Production

```
main branch
     │
     ▼
Jenkins
     │
     ├─► Manual Approval Gate
     │
     ▼
ECR → ECS (production)
     │
     ▼
ALB (production)

```
- Manual approval required
- Controlled rollout
- Zero-downtime deployment

## 5️⃣ Rollback flow (critical for trust)

```
Deployment Fails
     │
     ▼
ALB Health Check Fails
     │
     ▼
Jenkins Detects Failure
     │
     ▼
Revert ECS Service
to Previous Task Definition
     │
     ▼
ALB Routes Traffic
to Previous Healthy Tasks

```
- Rollback is instant because ECS keeps old task definitions.
