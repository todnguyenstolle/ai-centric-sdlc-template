# Deployment Process

## Environments

1. **Development (Dev)** - Local/feature branches
2. **QA** - Integration testing
3. **Stage** - Production-like testing
4. **Production (Prod)** - Live environment

## Deployment Flow
```
Dev → QA → Stage → Production
     ↓      ↓        ↓
   Tests  Tests   Tests
```

## Requirements

### QA Deployment
- [ ] All tests passing
- [ ] Code reviewed
- [ ] Feature complete

### Stage Deployment
- [ ] QA testing complete
- [ ] Performance tested
- [ ] Security reviewed

### Production Deployment
- [ ] Stage tested 7+ days
- [ ] Gate approved
- [ ] Rollback tested
- [ ] Monitoring ready

## Rollback

Must be able to rollback in <5 minutes.

Test rollback procedure in Stage before Production.
