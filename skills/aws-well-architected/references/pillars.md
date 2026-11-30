# Review prompts (local guidance, not official question IDs)

| Pillar | Investigate | Evidence examples |
|---|---|---|
| Operational excellence | ownership, SLOs, telemetry, deployment rollback, incident learning | dashboards, alerts, runbooks, pipelines, postmortems |
| Security | identity, least privilege, network boundaries, data protection, detection, incident response | IAM policies, encryption configuration, access logs, threat model |
| Reliability | failure domains, dependencies, retries, recovery, quotas, backup restoration | topology, failover tests, RTO/RPO results, load tests |
| Performance efficiency | latency, throughput, bottlenecks, scaling, resource selection | p95/p99 metrics, profiles, benchmarks, saturation |
| Cost optimization | allocation, utilization, unit economics, idle resources, pricing options | billing reports, tags, utilization, cost per transaction |
| Sustainability | avoid idle capacity, efficient compute/storage, demand alignment | utilization trends, retention policies, workload volume |

Cloud Foundations: review shared identity, account governance, networking, platform operations, security controls and cost allocation. Cloud Workloads: evaluate individual application design and operations. Identify inherited controls and their owners; verify applicability rather than assuming inheritance.

Choose additional official lenses only when applicable (e.g. financial services, serverless, SaaS). Verify current availability and version. Evaluate trade-offs across pillars, particularly cost versus recovery objectives. Do not silently compromise mandatory security or regulatory constraints.
