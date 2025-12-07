# Deployments Directory

This directory contains deployment configurations and scripts for various environments.

## Structure

- **`docker/`** - Docker configurations for containerization
- **`kubernetes/`** - Kubernetes manifests (if using K8s)
- **`scripts/`** - Deployment and infrastructure scripts

## Deployment Files

### Docker

```
deployments/docker/
├── Dockerfile           # Production Docker image
├── Dockerfile.dev      # Development Docker image
├── docker-compose.yml  # Multi-container orchestration
└── .dockerignore       # Exclude files from Docker build
```

**Build:**
```bash
docker build -t myapp:latest -f deployments/docker/Dockerfile .
docker-compose -f deployments/docker/docker-compose.yml up -d
```

### Kubernetes (if applicable)

```
deployments/kubernetes/
├── deployment.yaml     # Deployment manifest
├── service.yaml        # Service manifest
├── ingress.yaml        # Ingress configuration
└── configmap.yaml      # Configuration storage
```

**Deploy:**
```bash
kubectl apply -f deployments/kubernetes/deployment.yaml
kubectl apply -f deployments/kubernetes/service.yaml
```

### Scripts

```
deployments/scripts/
├── deploy.sh           # Main deployment script
├── rollback.sh         # Rollback script
├── health-check.sh     # Post-deployment verification
├── backup-database.sh  # Database backup
└── restore-database.sh # Database restore
```

**Usage:**
```bash
./deployments/scripts/deploy.sh --version v1.2.0 --env production
./deployments/scripts/rollback.sh --env production
```

## Deployment Environments

| Environment | Purpose | Data | Updated |
|------------|---------|------|---------|
| **Local** | Development | Fake/fresh | Continuous |
| **Staging** | Pre-production testing | Copy of prod (anonymized) | Before release |
| **Production** | Live users | Real | Only approved releases |

## Deployment Process

See `DEPLOYMENT.md` for complete deployment procedures including:

- **Pre-deployment checklist**
- **Blue-green deployment** (recommended)
- **Canary deployment** (gradual rollout)
- **Rolling deployment** (server-by-server)
- **Smoke tests** (post-deployment validation)
- **Rollback procedures** (if needed)

## Configuration Management

### Environment Variables

Never commit secrets! Use environment configuration:

```bash
# .env (local, in .gitignore)
DATABASE_URL=postgresql://localhost:5432/myapp
API_KEY=test-key-123

# Production (managed by deployment platform)
# AWS: Environment variables in ECS/Lambda
# Heroku: Config vars in dashboard
# K8s: Secrets and ConfigMaps
```

### Database Migrations

Migrations should be version-controlled:

```
deployments/migrations/
├── 001_create_users_table.sql
├── 002_add_email_index.sql
└── 003_add_profile_fields.sql
```

Run before deployment:

```bash
./deployments/scripts/run-migrations.sh --version v1.2.0
```

## Cloud Deployment Providers

### AWS

```bash
# Deploy to EC2
aws ec2 run-instances --image-id ami-12345 --instance-type t2.micro

# Deploy to ECS
aws ecs update-service --cluster prod --service myapp --force-new-deployment

# Deploy to Lambda
aws lambda update-function-code --function-name myapp --s3-bucket deploy --s3-key myapp.zip
```

### Heroku

```bash
# Deploy
git push heroku main

# View logs
heroku logs -t

# Scale dynos
heroku ps:scale web=2
```

### Azure

```bash
# Deploy
az webapp up --name myapp --resource-group mygroup

# View logs
az webapp log tail --name myapp --resource-group mygroup
```

### Google Cloud

```bash
# Deploy
gcloud app deploy

# View logs
gcloud app logs read
```

## Post-Deployment

### Monitoring

Set up monitoring for:
- Error rates
- Response times
- CPU/Memory usage
- Database load
- Disk space

### Logging

Collect and analyze logs:
- Application logs
- Database query logs
- API request/response logs
- Error traces

### Health Checks

Regular verification:
- Application responds to requests
- Database is accessible
- External APIs are reachable
- Scheduled jobs run successfully

## Troubleshooting

See `DEPLOYMENT.md` and `TROUBLESHOOTING.md` for:
- Common deployment issues
- Debugging failed deployments
- Rollback procedures
- Performance optimization

## CI/CD Integration

Deployments are triggered via GitHub Actions. See `.github/workflows/` for:
- Automated testing on every commit
- Automated build on every merge
- Manual approval for production deployment
- Automatic rollback on failed tests

