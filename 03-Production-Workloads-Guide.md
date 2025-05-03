# Production Resource Allocations: Industry Standards & Examples

## Standard Production Resource Allocations

Real-world production workloads vary considerably based on traffic patterns, but here are typical resource configurations for mid-size applications:

### Frontend Applications (Production Standards)

| Resource | Small | Medium | Large | Enterprise |
|----------|-------|--------|-------|------------|
| CPU Requests | 100-200m | 200-500m | 500m-1000m | 1000m+ |
| CPU Limits | 300-500m | 500m-1000m | 1-2 cores | 2+ cores |
| Memory Requests | 128-256Mi | 256-512Mi | 512Mi-1Gi | 1Gi+ |
| Memory Limits | 256-512Mi | 512Mi-1Gi | 1-2Gi | 2Gi+ |
| Replicas | 2-3 | 3-5 | 5-10 | 10+ with autoscaling |

### Backend APIs (Production Standards)

| Resource | Small | Medium | Large | Enterprise |
|----------|-------|--------|-------|------------|
| CPU Requests | 200-500m | 500m-1000m | 1-2 cores | 2+ cores |
| CPU Limits | 500m-1000m | 1-2 cores | 2-4 cores | 4+ cores |
| Memory Requests | 256-512Mi | 512Mi-1Gi | 1-2Gi | 2Gi+ |
| Memory Limits | 512Mi-2Gi | 2-4Gi | 4-8Gi | 8Gi+ |
| Replicas | 2-3 | 3-5 | 5-10 | 10+ with autoscaling |

## Real-World Examples

### Immich (Photo Management Application)

Immich is a good reference as it's a modern self-hosted application with similar frontend/backend architecture:

**Immich Frontend**:
```yaml
resources:
  requests:
    cpu: 200m
    memory: 256Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```
Replicas: 2-3 for production deployments

**Immich Server (API)**:
```yaml
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 2000m
    memory: 4Gi
```
Replicas: 2-4 based on user load

### Other Popular Applications

**GitLab (Web Frontend)**:
```yaml
resources:
  requests:
    cpu: 500m
    memory: 1.5Gi
  limits:
    cpu: 2
    memory: 3Gi
```
Replicas: 2-4 for medium installations

**Grafana (UI-Heavy Application)**:
```yaml
resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
```
Replicas: 2 for redundancy

**Wordpress (with caching)**:
```yaml
resources:
  requests:
    cpu: 200m
    memory: 256Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```
Replicas: 3-5 for medium traffic sites

## Key Observations from Real-World Deployments

1. **Memory-to-CPU Ratio**: Backend services typically have a 2:1 or 4:1 ratio of memory (in MiB) to CPU (in millicores)

2. **Minimum Replicas**: Production workloads rarely run with fewer than 2 replicas for high availability

3. **Request vs Limits Gap**: Most deployments set limits at 2-4x the request values to allow for traffic spikes

4. **Stateless vs Stateful**: Stateless frontends typically need less memory than stateful APIs

5. **Scaling Approach**: Many production workloads use Horizontal Pod Autoscaling (HPA) instead of fixed replica counts
