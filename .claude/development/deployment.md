# Deployment Guide

## Environments

1. **QA** - Testing environment
2. **Stage** - Production-like
3. **Production** - Live system

## Deployment Process

See `.claude/methodology/deployment-process.md`

## Deployment Commands
```bash
# QA
./deploy.sh qa

# Stage
./deploy.sh stage

# Production (requires approval)
./deploy.sh production
```

## Rollback
```bash
./rollback.sh [environment] [version]
```

## Monitoring

After deployment:
- Check health endpoints
- Monitor logs
- Watch metrics
- Verify functionality
