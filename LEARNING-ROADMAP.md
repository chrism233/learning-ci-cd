# Learning Roadmap: CI/CD - Continuous Integration & Deployment

## Your Learning Journey

Master **CI/CD** - the automation that gets code from commit to production in minutes instead of weeks. Essential for every modern software team.

## What is CI/CD?

**CI/CD** is the practice of automating software delivery:
- **Continuous Integration (CI)**: Automatically build and test every code change
- **Continuous Deployment (CD)**: Automatically deploy to production after tests pass
- **Continuous Delivery**: Ready to deploy, but manual approval needed

### Why CI/CD?
- ⚡ **Speed**: Deploy 10-100x per day (vs weekly/monthly)
- 🐛 **Quality**: Catch bugs in minutes, not days
- 🚀 **Confidence**: Automated testing gives safety
- 📦 **Reliability**: Consistent, repeatable deployments
- 💼 **Staff+ Requirement**: You'll design CI/CD for your team

## Prerequisites (Week 0)

### Knowledge
- [ ] Git basics (commit, branch, merge)
- [ ] Docker fundamentals
- [ ] Kubernetes basics (completed some K8s exercises)
- [ ] Bash/PowerShell scripting
- [ ] Completed at least Kafka Exercise 01-02

### Tools to Install
- [ ] Docker Desktop
- [ ] kubectl (you have this)
- [ ] Git
- [ ] GitHub/GitLab account

**Time**: 1-2 hours
**Cost**: $0

## Phase 1: CI Fundamentals (Week 1)

### Goal
Automate building and testing code.

### Exercises
1. **Exercise 01: GitHub Actions - Hello World** ⭐ START HERE
   - Create `.github/workflows/ci.yml`
   - Build on push/PR
   - Run tests
   - Matrix builds (multiple versions)
   - **Time**: 2-3 hours
   - **Cost**: $0 (GitHub offers free CI/CD!)

2. **Exercise 02: Docker Build Pipeline**
   - Dockerfile best practices
   - Multi-stage builds
   - Build and push to Docker Hub/ECR
   - Image tagging strategies
   - **Time**: 2-3 hours
   - **Integration**: Use Kafka producer from exercises!

3. **Exercise 03: Automated Testing**
   - Unit tests in pipeline
   - Integration tests
   - Code coverage reports
   - Test result artifacts
   - **Time**: 3-4 hours
   - **Skill**: Write tests for Kafka consumer

4. **Exercise 04: Linting and Code Quality**
   - ESLint, flake8, golangci-lint
   - Security scanning (Snyk, Trivy)
   - Dependency updates (Dependabot)
   - Quality gates
   - **Time**: 2-3 hours

5. **Exercise 05: Build Cache Optimization**
   - Layer caching
   - Dependency caching
   - Build time from 10min → 2min
   - Cost optimization
   - **Time**: 2-3 hours

### Checkpoint
- [ ] Code builds automatically on every commit
- [ ] Tests run in CI
- [ ] Build time optimized
- [ ] Security scanning in place

**Total Time**: 12-16 hours

## Phase 2: CD Fundamentals (Week 2)

### Goal
Automate deployments to Kubernetes.

### Exercises
6. **Exercise 06: Deploy to Kubernetes from CI**
   - kubectl apply from GitHub Actions
   - Kubeconfig secrets
   - Deploy to dev environment
   - Rollout status checks
   - **Time**: 3-4 hours
   - **Integration**: Deploy your Kafka producer!

7. **Exercise 07: GitOps with ArgoCD** ⭐ IMPORTANT
   - Install ArgoCD on k3s
   - Git as source of truth
   - Auto-sync applications
   - Health checks
   - **Time**: 4-5 hours
   - **Integration**: Connects to ArgoCD learning path!

8. **Exercise 08: Helm Charts in CI/CD**
   - Create Helm chart
   - Lint charts in CI
   - Deploy with Helm
   - Values per environment
   - **Time**: 3-4 hours
   - **Integration**: Helm learning path!

9. **Exercise 09: Environment Management**
   - Dev, Staging, Production
   - Branch-based deployments
   - Environment variables
   - Secrets management (Sealed Secrets)
   - **Time**: 3-4 hours

10. **Exercise 10: Rollback Mechanisms**
    - Deployment history
    - Automated rollbacks on failure
    - Canary deployments
    - Blue/green deployments
    - **Time**: 4-5 hours

### Checkpoint
- [ ] Can deploy to Kubernetes automatically
- [ ] Multi-environment setup working
- [ ] Can rollback deployments
- [ ] GitOps workflow implemented

**Total Time**: 17-22 hours

## Phase 3: Advanced Deployment Strategies (Week 3)

### Goal
Implement progressive delivery patterns.

### Exercises
11. **Exercise 11: Blue/Green Deployment**
    - Two identical environments
    - Traffic switching (service selector)
    - Zero-downtime deployments
    - **Time**: 3-4 hours

12. **Exercise 12: Canary Deployment**
    - 10% traffic to new version
    - Monitor metrics
    - Progressive rollout (10% → 50% → 100%)
    - Automated rollback on errors
    - **Time**: 4-5 hours
    - **Integration**: Use Istio/Flagger!

13. **Exercise 13: Feature Flags**
    - LaunchDarkly or Unleash
    - Deploy code disabled
    - Enable features independently
    - A/B testing
    - **Time**: 3-4 hours

14. **Exercise 14: Database Migrations**
    - Flyway or Liquibase
    - Run migrations in pipeline
    - Backward-compatible changes
    - Migration testing
    - **Time**: 3-4 hours
    - **Integration**: PostgreSQL from your path!

15. **Exercise 15: Smoke Tests**
    - Post-deployment verification
    - Health check endpoints
    - Automated testing after deploy
    - Alert on failure
    - **Time**: 2-3 hours

### Checkpoint
- [ ] Multiple deployment strategies mastered
- [ ] Zero-downtime deployments reliable
- [ ] Can deploy databases safely
- [ ] Automated verification in place

**Total Time**: 15-20 hours

## Phase 4: Observability & Monitoring (Week 4)

### Goal
Know what's happening in your pipeline and deployments.

### Exercises
16. **Exercise 16: Pipeline Metrics**
    - Build success rate
    - Build duration trends
    - Test flakiness tracking
    - Deployment frequency
    - **Time**: 2-3 hours

17. **Exercise 17: Deployment Metrics** ⭐ KEY DORA METRICS
    - Lead time for changes
    - Deployment frequency
    - Mean time to recovery
    - Change failure rate
    - **Time**: 3-4 hours
    - **Skill**: These are Staff+ interview topics!

18. **Exercise 18: Alerts and Notifications**
    - Slack notifications
    - Failed build alerts
    - Deployment announcements
    - On-call integration (PagerDuty)
    - **Time**: 2-3 hours

19. **Exercise 19: Pipeline Logs**
    - Centralized logging (Elasticsearch)
    - Log retention
    - Search failed builds
    - Debugging pipelines
    - **Time**: 3-4 hours
    - **Integration**: ELK stack!

20. **Exercise 20: Post-Deployment Monitoring**
    - Prometheus metrics
    - Grafana dashboards
    - SLO/SLI tracking
    - Automated rollback on SLO violation
    - **Time**: 4-5 hours
    - **Integration**: Prometheus/Grafana path!

### Checkpoint
- [ ] Full pipeline visibility
- [ ] DORA metrics tracked
- [ ] Alerts configured
- [ ] Can debug failed deployments quickly

**Total Time**: 14-19 hours

## Phase 5: Security & Compliance (Week 5)

### Goal
Build secure, compliant pipelines.

### Exercises
21. **Exercise 21: Secrets Management**
    - Never commit secrets!
    - GitHub Secrets / HashiCorp Vault
    - Rotate secrets automatically
    - Limit secret scope
    - **Time**: 3-4 hours
    - **Integration**: Vault learning path!

22. **Exercise 22: Container Security Scanning**
    - Trivy, Snyk, Aqua
    - Block high-severity vulnerabilities
    - SBOM (Software Bill of Materials)
    - License compliance
    - **Time**: 3-4 hours

23. **Exercise 23: Code Security (SAST)**
    - Static analysis (SonarQube)
    - Dependency scanning
    - Secret scanning (git-secrets)
    - CodeQL for GitHub
    - **Time**: 3-4 hours

24. **Exercise 24: Compliance as Code**
    - Open Policy Agent (OPA)
    - Policy checks in pipeline
    - Block non-compliant deployments
    - Audit trail
    - **Time**: 4-5 hours

25. **Exercise 25: Signing and Verification**
    - Sign Docker images (Cosign)
    - Verify signatures before deploy
    - Supply chain security
    - SLSA compliance
    - **Time**: 3-4 hours

### Checkpoint
- [ ] No secrets in code
- [ ] Security scanning automated
- [ ] Compliance checks in pipeline
- [ ] Signed artifacts

**Total Time**: 16-21 hours

## Phase 6: Multi-Cloud & Advanced (Week 6)

### Goal
Work with multiple platforms and advanced patterns.

### Exercises
26. **Exercise 26: Multi-Environment CI/CD**
    - Deploy to AWS EKS
    - Deploy to GCP GKE
    - Deploy to Azure AKS
    - Consistent workflows
    - **Time**: 4-5 hours
    - **Integration**: AWS, GCP, Azure paths!

27. **Exercise 27: Terraform in CI/CD**
    - Plan on PR
    - Apply on merge
    - Drift detection
    - Cost estimation (Infracost)
    - **Time**: 4-5 hours
    - **Integration**: Terraform path!

28. **Exercise 28: Multi-Repo Pipelines**
    - Monorepo vs multirepo
    - Shared pipeline templates
    - Dependency management
    - Coordinated releases
    - **Time**: 3-4 hours

29. **Exercise 29: CI/CD for Data Pipelines**
    - Test data transformations
    - Deploy Kafka consumers
    - dbt in CI/CD
    - Data quality checks
    - **Time**: 4-5 hours
    - **Integration**: Kafka, dbt paths!

30. **Exercise 30: Pipeline as Code Best Practices**
    - DRY (Don't Repeat Yourself)
    - Reusable workflows
    - Composite actions
    - Custom GitHub Actions
    - **Time**: 3-4 hours

### Checkpoint
- [ ] Multi-cloud deployments working
- [ ] Infrastructure automation in place
- [ ] Reusable pipeline components
- [ ] Data pipeline CI/CD

**Total Time**: 18-23 hours

## Phase 7: Platform Engineering (Week 7-8)

### Goal
Build internal developer platforms (IDP).

### Exercises
31. **Exercise 31: Self-Service Deployments**
    - Developer portal (Backstage)
    - One-click deployments
    - Template repositories
    - Automated environment creation
    - **Time**: 6-8 hours

32. **Exercise 32: Pipeline Security & Compliance**
    - RBAC for pipelines
    - Audit logging
    - SOC 2 compliance
    - Pipeline approval workflows
    - **Time**: 4-5 hours

33. **Exercise 33: Cost Optimization**
    - Build minute tracking
    - Spot instances for CI
    - Cache everything
    - Parallel vs sequential trade-offs
    - **Time**: 3-4 hours

34. **Exercise 34: Pipeline Testing**
    - Test pipelines locally (act)
    - Mock external dependencies
    - Pipeline unit tests
    - Integration tests for pipelines
    - **Time**: 4-5 hours

35. **Exercise 35: Disaster Recovery**
    - Backup pipeline definitions
    - Multi-region CI/CD
    - Failover strategies
    - Recovery time objectives
    - **Time**: 3-4 hours

### Checkpoint
- [ ] Developer self-service platform
- [ ] Cost-optimized pipelines
- [ ] Testable, reliable pipelines
- [ ] DR plan in place

**Total Time**: 20-26 hours

## Phase 8: Complete Project (Week 9-10)

### Goal
Build production-grade CI/CD for microservices platform.

### Project: Complete CI/CD for Kafka + ClickHouse Platform

**Setup**:
- 3 services: Kafka producer, consumer, ClickHouse
- Deploy to Kubernetes
- Full automation

**Pipeline Features**:
1. **CI Pipeline** (8-10 hours)
   - Build all services
   - Run unit + integration tests
   - Security scanning
   - Build Docker images
   - Push to registry

2. **CD Pipeline** (8-10 hours)
   - Deploy to dev automatically
   - Deploy to staging on tag
   - Manual approval for production
   - Smoke tests after each
   - Rollback on failure

3. **GitOps Setup** (6-8 hours)
   - ArgoCD for all environments
   - Helm charts for services
   - Sealed Secrets for credentials
   - Auto-sync enabled

4. **Observability** (6-8 hours)
   - DORA metrics dashboard
   - Build failure alerts
   - Deployment notifications
   - SLO monitoring post-deploy

5. **Documentation** (4-6 hours)
   - README with architecture
   - Runbook for on-call
   - Troubleshooting guide
   - Developer onboarding docs

### Checkpoint
- [ ] Complete microservices platform with CI/CD
- [ ] Full automation working
- [ ] Zero-downtime deployments
- [ ] Documentation complete
- [ ] Team could use this!

**Total Time**: 32-42 hours

## Total Learning Time

| Phase | Hours | Weeks | Key Focus |
|-------|-------|-------|-----------|
| Prerequisites | 1-2 | 0.5 | Setup |
| Phase 1: CI | 12-16 | 1 | Build & Test |
| Phase 2: CD | 17-22 | 1 | Deploy |
| Phase 3: Advanced Deploy | 15-20 | 1 | Blue/Green, Canary |
| Phase 4: Observability | 14-19 | 1 | Metrics |
| Phase 5: Security | 16-21 | 1 | Secure |
| Phase 6: Multi-Cloud | 18-23 | 1 | Advanced |
| Phase 7: Platform | 20-26 | 2 | IDP |
| Phase 8: Project | 32-42 | 2 | Complete System |
| **Total** | **145-191** | **10-12** | **Production Ready** |

## Integration with Other Paths

### Kafka
- CI/CD for Kafka applications
- Test consumers in pipeline
- Deploy Strimzi via GitOps

### AWS
- Deploy to EKS
- ECR for images
- CodePipeline comparison

### Terraform
- Infrastructure CI/CD
- Plan/Apply automation
- Drift detection

### Kubernetes
- GitOps for K8s
- Deployment strategies
- Helm in pipelines

## CI/CD Tools Comparison

### GitHub Actions ⭐ RECOMMENDED FOR LEARNING
**Pros**: Free, integrated with GitHub, huge marketplace
**Cons**: Limited to GitHub
**Use when**: Starting out, small-medium projects

### GitLab CI/CD
**Pros**: All-in-one platform, powerful features
**Cons**: Self-hosting can be complex
**Use when**: Want full DevOps platform

### Jenkins
**Pros**: Most flexible, huge plugin ecosystem
**Cons**: Maintenance overhead, aging UI
**Use when**: Complex enterprise requirements

### CircleCI
**Pros**: Fast, good Docker support
**Cons**: Can get expensive
**Use when**: Need speed, willing to pay

### ArgoCD (GitOps) ⭐ BEST FOR KUBERNETES
**Pros**: Declarative, K8s-native
**Cons**: Learning curve
**Use when**: Kubernetes deployments

### AWS CodePipeline
**Pros**: Integrated with AWS
**Cons**: AWS-only
**Use when**: All-in on AWS

## Best Practices

### Pipeline Design
✅ Fast feedback (<10 min)
✅ Fail fast (run fast tests first)
✅ Parallel execution where possible
✅ Idempotent (can run multiple times)
✅ Secrets never in logs
✅ Clear error messages

### Deployment
✅ Automated rollbacks
✅ Canary > blue/green > rolling
✅ Database migrations tested
✅ Health checks before traffic
✅ Smoke tests after deploy

### Security
✅ Scan everything (code, containers, dependencies)
✅ Signed artifacts
✅ Least-privilege access
✅ Audit all changes
✅ Rotate secrets regularly

## DORA Metrics (Staff+ Interview Favorite!)

The four key metrics from "Accelerate" book:

1. **Deployment Frequency**: How often you deploy
   - Elite: Multiple per day
   - High: Once per day to once per week
   - Medium: Once per week to once per month
   - Low: Less than once per month

2. **Lead Time for Changes**: Commit to production
   - Elite: Less than one hour
   - High: One day to one week
   - Medium: One week to one month
   - Low: More than one month

3. **Mean Time to Recovery (MTTR)**: How fast you fix production
   - Elite: Less than one hour
   - High: Less than one day
   - Medium: One day to one week
   - Low: More than one week

4. **Change Failure Rate**: % of deployments causing issues
   - Elite: 0-15%
   - High: 16-30%
   - Medium: 31-45%
   - Low: 46-60%

## Resources

### Official Docs
- **GitHub Actions** - actions docs
- **ArgoCD** - argoproj.github.io
- **GitLab CI/CD** - docs.gitlab.com

### Books ⭐
- **"Accelerate"** by Nicole Forsgren (MUST READ! DORA metrics)
- **"Continuous Delivery"** by Jez Humble
- **"The Phoenix Project"** (DevOps novel)

### Courses
- **GitHub Actions Tutorial** (free on GitHub Learning Lab)
- **ArgoCD Tutorial** (free on Codefresh)

### Blogs
- **Netflix Tech Blog** (deployment at scale)
- **AWS DevOps Blog**
- **GitLab Blog**

## Success Metrics

You've mastered CI/CD when:

✅ Can set up complete CI/CD from scratch in 1 day  
✅ Deployments are boring (fully automated)  
✅ Team deploys 10+ times per day  
✅ MTTR under 1 hour  
✅ Zero-downtime deployments working  
✅ Can explain trade-offs: CI tools, deployment strategies  
✅ Understand GitOps principles  
✅ Can design CI/CD for any tech stack  

## You've Got This! 🚀

CI/CD seems complex, but it's just automation! You already know the pieces (Git, Docker, Kubernetes).

**Start with Phase 1, automate your Kafka exercises, and you'll be deploying like Netflix in 2-3 months!** ⚙️✨
