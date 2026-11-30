# production-simulation

## Architecture

The deployment and operations architecture provides Linkly's six engineering squads with a standardised approach to deploying, monitoring and operating applications on Amazon EKS.

The platform supports HTTP applications and background workers, with automated GitOps deployments, HTTPS, observability and rollback capabilities.

![Architecture Diagram](docs/assets/architecture.png)

### Core Components

- **Amazon EKS:** Kubernetes orchestration for application workloads.
- **Amazon ECR:** Container image storage and immutable image promotion.
- **Helm:** Standardised deployment templates for application workloads.
- **Argo CD:** GitOps-based deployment and reconciliation.
- **ApplicationSets:** Automated application discovery and generation.
- **Network Load Balancer:** External entry point for application traffic.
- **Traefik:** TLS termination and hostname-based traffic routing.
- **Route 53:** DNS management.
- **cert-manager:** Automated TLS certificate issuance and renewal.
- **EKS Pod Identity:** Workload-specific AWS authentication.
- **Prometheus:** Metrics collection and alert evaluation.
- **Grafana:** Application and infrastructure dashboards.
- **Alertmanager:** Alert routing and notifications.
- **CloudWatch Exporter:** Collection of AWS service metrics.

### Kubernetes Workloads

Development and production workloads run in separate namespaces within a shared EKS cluster.

```text
EKS Cluster
├── dev
│   ├── link-api
│   ├── redirector
│   └── click-worker
│
├── prod
│   ├── link-api
│   ├── redirector
│   └── click-worker
│
└── Platform Namespaces
    ├── argocd
    ├── traefik
    ├── cert-manager
    └── monitoring
```

HTTP applications receive traffic through Kubernetes Services and Ingress resources. Background workers communicate directly with their designated SQS queues without requiring public ingress.

## Deployment & Operations

### 1. Shared Helm Chart

All application workloads are deployed using a single reusable Helm chart with service-specific and environment-specific values.

```text
charts/
└── golden-path/
    ├── Chart.yaml
    ├── values.yaml
    ├── values.schema.json
    └── templates/
        ├── deployment.yaml
        ├── service.yaml
        ├── ingress.yaml
        ├── serviceaccount.yaml
        ├── servicemonitor.yaml
        ├── podmonitor.yaml
        ├── prometheusrule.yaml
        └── dashboard-configmap.yaml
```

#### Proposed Approach

- Separate values files for each service and environment.
- Conditional templates to accommodate HTTP applications and SQS workers.
- Semantic Versioning starting at `0.1.0`.
- Services pinned to tested chart versions.
- Standardised health checks, resource requests and limits, service accounts and monitoring.
- Configuration validation through `values.schema.json`.

Conditional templates determine which resources are generated for each workload.

| Kubernetes Resource | HTTP Application | SQS Worker |
|---|---|---|
| Deployment | Yes | Yes |
| Service | Yes | Optional |
| Ingress | Yes | No |
| ServiceAccount | Yes | Yes |
| ServiceMonitor | Yes | No |
| PodMonitor | Optional | Yes |
| PrometheusRule | Yes | Yes |
| Dashboard ConfigMap | Yes | Yes |

#### Reasoning

Configurable values and conditional templates balance standardisation with developer flexibility, addressing the different workload requirements identified in the stakeholder interviews.

Version pinning allows services to remain on validated chart versions rather than automatically inheriting potentially breaking changes.

#### Alternatives & Trade-offs

- Separate charts for HTTP applications and workers would provide greater workload-specific flexibility but introduce duplication and conflict with the shared chart requirement.
- Changes to the shared chart could affect multiple services. Version pinning and testing in dev before prod reduce this blast radius.
- KEDA could provide queue-based autoscaling for workers, but fixed replicas reduce initial operational complexity.
- Fixed replicas cannot automatically respond to increases in queue demand.

### 2. Argo CD & ApplicationSets

Argo CD manages application deployments by continuously reconciling Kubernetes workloads against their desired state stored in Git.

Separate ApplicationSets manage development and production workloads.

#### Proposed Repository Structure

```text
gitops/
├── applicationsets/
│   ├── dev.yaml
│   └── prod.yaml
│
├── projects/
│   ├── dev.yaml
│   └── prod.yaml
│
├── environments/
│   ├── dev/
│   │   ├── link-api/
│   │   │   └── values.yaml
│   │   └── click-worker/
│   │       └── values.yaml
│   │
│   └── prod/
│       ├── link-api/
│       │   └── values.yaml
│       └── click-worker/
│           └── values.yaml
│
└── platform/
    ├── traefik/
    ├── cert-manager/
    └── monitoring/
```

#### Proposed Approach

- Separate ApplicationSets for dev and prod.
- Git directory generator for automatic service discovery.
- Automated synchronisation and self-healing.
- Controlled pruning of obsolete Kubernetes resources.
- AppProjects restricting deployment destinations, source repositories and permitted resources.
- GitHub webhooks to accelerate application discovery.

#### Deployment Flow

```text
Service directory created in Git
              |
              v
ApplicationSet discovers service
              |
              v
Argo CD Application generated
              |
              v
Shared Helm chart rendered
              |
              v
Workload deployed to EKS
              |
              v
Monitoring resources provisioned
```

#### Reasoning

The directory generator simplifies service onboarding through a predictable repository structure.

Separate ApplicationSets provide independent deployment control between environments, while AppProjects enforce deployment boundaries.

Automated synchronisation removes the need for manual Kubernetes deployments and self-healing corrects configuration drift.

#### Alternatives & Trade-offs

- A Git file generator offers greater flexibility for metadata-driven deployments but introduces additional configuration complexity.
- A single ApplicationSet would reduce configuration duplication but provide less separation between environment-specific deployment policies.
- Automated pruning introduces the risk of accidental resource deletion.
- Directory-based discovery requires consistent naming conventions and repository structure.

Protected branches, PR reviews and application deletion safeguards help mitigate accidental resource removal.

### 3. Development & Production Environments

Development and production environments are logically separated using Kubernetes namespaces within a shared EKS cluster.

#### Proposed Approach

- Separate Kubernetes namespaces.
- Environment-specific Helm values.
- Separate ApplicationSets and AppProjects.
- Dedicated service accounts for application workloads.
- Environment-specific application configurations and secrets.
- Environment-specific AWS permissions.
- Resource requests, limits and namespace quotas.
- NetworkPolicies restricting unnecessary communication between workloads.

#### Immutable Image Promotion

```text
Image built and scanned
          |
          v
Image published to ECR
          |
          v
Dev configuration updated
          |
          v
Argo CD deploys image to dev
          |
          v
Application validated
          |
          v
Production promotion PR
          |
          v
Same image digest deployed to prod
```

Container images are built once and promoted between environments using their immutable image digests.

#### Reasoning

A shared EKS cluster reduces infrastructure costs while maintaining logical environment separation.

Promoting the same image digest ensures that the application deployed to production is the same version validated in development.

#### Alternatives & Trade-offs

- Separate EKS clusters provide stronger environment isolation but increase infrastructure costs.
- Separate node groups within a shared cluster provide additional compute isolation but increase resource requirements.
- A shared cluster introduces a common infrastructure failure domain.
- Namespace isolation does not provide the same security boundary as separate clusters.
- Shared compute resources introduce potential resource contention between environments.

RBAC, NetworkPolicies, ResourceQuotas and environment-specific AWS permissions reduce these risks.

### 4. Traefik & Traffic Routing

External application traffic enters the platform through a Network Load Balancer and is routed to individual application services by Traefik.

#### Traffic Flow

```text
User
  |
  v
Route 53 DNS Resolution
  |
  v
Network Load Balancer
  |
  v
Traefik
  |
  v
Kubernetes Service
  |
  v
Application Pods
```

#### Proposed Approach

- Hostname-based routing to individual Kubernetes Services.
- TLS termination at Traefik, with the NLB forwarding TCP traffic.
- Traefik replicas distributed across availability zones using topology spread constraints.
- Separate ingress controllers and IngressClasses for dev and prod, subject to budget approval.
- Hostname ownership enforced through naming conventions and admission policies.

Example hostname structure:

| Service | Environment | Hostname |
|---|---|---|
| link-api | dev | link-api.dev.example.com |
| link-api | prod | link-api.prod.example.com |
| reports-api | dev | reports-api.dev.example.com |
| reports-api | prod | reports-api.prod.example.com |

#### Reasoning

Hostname-based routing allows multiple services to share ingress infrastructure without requiring dedicated load balancers.

Distributing Traefik replicas across availability zones improves resilience against node and zonal failures, subject to available cluster capacity.

TLS termination at Traefik centralises certificate management within the Kubernetes platform.

#### Alternatives & Trade-offs

- A shared ingress controller across both environments reduces costs and resource consumption but introduces a shared failure domain.
- Separate ingress controllers improve environment isolation and reduce the blast radius of configuration changes.
- Separate NLBs introduce additional costs that require consideration against the $200 budget.
- Multiple Traefik replicas improve availability but increase compute requirements.

The final ingress topology requires team agreement based on cost and isolation requirements.

### 5. cert-manager & Automated HTTPS

cert-manager automates TLS certificate issuance and renewal using Let's Encrypt and Route 53.

#### Proposed Approach

- Let's Encrypt with DNS-01 challenges through Route 53.
- Separate wildcard certificates for dev and prod.
- EKS Pod Identity for cert-manager authentication.
- Restricted Route 53 permissions.
- Wildcard certificates managed centrally within ingress controller namespaces.
- Traefik configured to use the appropriate wildcard TLS certificates.
- Let's Encrypt staging during repeated infrastructure testing.

Example wildcard certificates:

```text
*.dev.example.com
*.prod.example.com
```

#### Certificate Issuance Flow

```text
cert-manager
      |
      v
Let's Encrypt ACME API
      |
      v
DNS-01 Challenge
      |
      v
Route 53 TXT Record
      |
      v
DNS Validation
      |
      v
Kubernetes TLS Secret
      |
      v
Traefik
```

#### Reasoning

Wildcard certificates remove the need to issue a new certificate for every service, supporting the 30 minute onboarding target.

DNS-01 enables certificate issuance independently of application availability and supports wildcard certificates.

EKS Pod Identity removes the requirement to store static AWS credentials within Kubernetes.

#### Alternatives & Trade-offs

- HTTP-01 requires a publicly accessible challenge endpoint and does not support wildcard certificates.
- Individual certificates provide better certificate isolation but increase certificate management overhead.
- Wildcard certificates simplify onboarding but increase the impact of a compromised private key.
- DNS-01 requires cert-manager to have permissions to modify DNS records.
- Repeated infrastructure teardown could result in Let's Encrypt rate limits being reached.

Separate certificates per environment, restricted IAM permissions and Let's Encrypt staging reduce these risks.

Staging certificates are not publicly trusted. Production certificates are required when validating the final HTTPS experience.

### 6. Background Workers & AWS Access

Background workers run as Kubernetes Deployments and consume messages directly from their designated SQS queues.

#### Proposed Approach

- Dedicated Kubernetes ServiceAccounts for each workload.
- Per-service IAM roles through EKS Pod Identity.
- Environment-specific SQS queues and permissions.
- No public ingress for background workers.
- Fixed worker replica counts initially.
- Queue depth and message age monitored through CloudWatch metrics.

```text
Worker Pod
    |
    v
Kubernetes ServiceAccount
    |
    v
EKS Pod Identity
    |
    v
Service-specific IAM Role
    |
    v
Amazon SQS
```

#### Reasoning

EKS Pod Identity provides workload-specific AWS authentication without requiring long-lived AWS credentials.

Dedicated IAM roles allow permissions to be restricted to the AWS resources required by each service.

Background workers do not require public ingress because they initiate communication with SQS directly.

#### Alternatives & Trade-offs

- IRSA provides workload-specific AWS authentication but requires additional OIDC provider and IAM trust configuration.
- Per-service IAM roles improve permission isolation but increase the number of IAM resources to manage.
- Pod Identity requires the EKS Pod Identity Agent and compatible AWS SDKs.
- KEDA provides queue-based autoscaling but introduces an additional controller.
- Fixed replicas reduce initial complexity but may struggle with sudden increases in queue demand.

IAM role creation and Pod Identity associations should be automated through the resource provisioning process.

### 7. Observability & Alerting

The platform uses `kube-prometheus-stack`, deployed and managed through Argo CD.

#### Monitoring Components

| Component | Responsibility |
|---|---|
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Application and infrastructure dashboards |
| Alertmanager | Alert grouping and routing |
| Prometheus Operator | Management of Prometheus monitoring resources |
| ServiceMonitor | Discovery of service metrics endpoints |
| PodMonitor | Discovery of Pod metrics endpoints |
| PrometheusRule | Alerting and recording rules |
| CloudWatch Exporter | Collection of AWS service metrics |

#### Proposed Approach

- Deploy `kube-prometheus-stack` through Argo CD.
- Use ServiceMonitor for HTTP applications.
- Use PodMonitor for background workers.
- Automatically provision Grafana dashboards through labelled ConfigMaps generated by the shared Helm chart.
- Define standard alerts using PrometheusRule with configurable thresholds.
- Route alerts through Alertmanager based on squad ownership and severity.
- Use a CloudWatch exporter to monitor SQS queue depth and message age.
- Configure short metrics retention and appropriate resource limits.

#### Application Monitoring

| Metric | HTTP Application | Background Worker |
|---|---|---|
| CPU utilisation | Yes | Yes |
| Memory utilisation | Yes | Yes |
| Available replicas | Yes | Yes |
| Container restarts | Yes | Yes |
| HTTP request rate | Yes | No |
| HTTP error rate | Yes | No |
| Request latency | Yes | No |
| Message processing failures | No | Yes |
| Queue depth | No | Yes |
| Oldest message age | No | Yes |

Application-level metrics require instrumentation within the application.

#### Monitoring Flow

```text
Application Metrics
        |
        v
    Prometheus <----- Grafana queries metrics
        |
        v
    Alertmanager
        |
        v
  Squad Notifications
```

#### SQS Monitoring

```text
Amazon SQS
    |
    v
CloudWatch
    |
    v
CloudWatch Exporter
    |
    v
Prometheus
```

#### Alert Ownership

Alerts include labels identifying the responsible squad and affected service.

| Label | Example |
|---|---|
| team | analytics |
| service | click-worker |
| environment | prod |
| severity | critical |

Alertmanager uses these labels to route notifications to the appropriate engineering squad.

#### Reasoning

Centralised monitoring provides consistent operational visibility across all squads.

Automated dashboard and alert provisioning ensures services are monitored from their initial deployment without requiring developers to configure monitoring manually.

Queue-specific metrics provide visibility into background workers beyond standard Kubernetes health checks.

#### Alternatives & Trade-offs

- AWS managed monitoring reduces maintenance overhead but introduces additional service costs.
- Self-managed Prometheus and Grafana provide greater configuration control but require operational maintenance.
- A single Prometheus instance reduces resource consumption but introduces a single point of failure within the monitoring stack.
- Short metrics retention reduces storage requirements but limits historical analysis.
- CloudWatch metric collection introduces additional API usage and potential costs.

GitOps-based management, controlled retention and appropriate resource limits reduce operational overhead and resource consumption.

### 8. Deployment Health & Rollback

Application workloads use native Kubernetes rolling updates with standardised health checks and GitOps-based rollback procedures.

#### Proposed Approach

- Kubernetes rolling updates with configurable `maxSurge` and `maxUnavailable`.
- Standardised startup, readiness and liveness probes through the shared Helm chart.
- Deployment progress deadlines to detect stalled releases.
- GitOps rollbacks by restoring previously validated image digests or configuration.
- Retention of previous container images in ECR.
- Monitoring application error rates and latency to detect failures beyond Kubernetes health checks.

#### Health Checks

| Probe | Responsibility |
|---|---|
| Startup | Determines whether the application has completed initialisation |
| Readiness | Determines whether the application can receive traffic |
| Liveness | Detects unhealthy containers requiring a restart |

Example rolling update configuration for an HTTP workload:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0

progressDeadlineSeconds: 300
```

#### Rollback Process

```text
New version deployed
          |
          v
Application failure detected
          |
          v
Alert generated
          |
          v
Previous validated digest restored in Git
          |
          v
Rollback PR merged
          |
          v
Argo CD reconciles previous configuration
          |
          v
Application health verified
```

#### Reasoning

Rolling updates provide controlled deployments without introducing additional deployment controllers.

GitOps rollbacks maintain an auditable deployment history and prevent conflicts with Argo CD reconciliation.

Retaining previous images in ECR ensures previously validated application versions remain available for recovery.

#### Alternatives & Trade-offs

- Argo Rollouts provides canary deployments and automated recovery based on application metrics but introduces additional operational complexity.
- Blue/green deployments provide greater control over traffic switching but require additional compute capacity.
- Native Kubernetes rolling updates do not automatically roll back failed deployments.
- Rolling updates can temporarily increase compute requirements through `maxSurge`.
- Manual Kubernetes rollbacks introduce configuration drift when Git remains unchanged.
- GitOps rollbacks require a Git change and subsequent reconciliation.

Effective alerting, application-level monitoring, image retention and a documented rollback procedure are essential.

## Integration Dependencies

| Area | Required Integration |
|---|---|
| AWS Infrastructure | EKS capacity, networking, namespaces, NLB configuration, Route 53 and teardown |
| Build & Release | ECR image digests, vulnerability scanning, image promotion and retention |
| Developer Self-Service | Generated service directories, Helm values, ownership metadata and service accounts |
| AWS Resource Provisioning | IAM roles, permissions boundaries, Pod Identity associations and environment-specific resources |

## Requirements Covered

- One shared Helm chart with service-specific values.
- Automated GitOps deployments through Argo CD ApplicationSets.
- HTTPS on a custom domain using Traefik and cert-manager.
- Dedicated service accounts supporting per-service Pod Identity.
- Promotion of the same immutable container image from dev to prod.
- Automatically provisioned Grafana dashboards and alerts for every service.
- Support for HTTP applications and background queue workers.
- No manual Kubernetes deployments.
- Consistent health checks and GitOps rollback procedures.
- Automated deployment configuration supporting the 30 minute service onboarding target.

## Outstanding Decisions

The following decisions require agreement before implementation:

- Shared or separate ingress controllers and NLBs.
- Helm chart distribution through Git or an OCI registry.
- Final GitOps repository structure and naming conventions.
- ExternalDNS or wildcard DNS records.
- Certificate management during infrastructure teardown.
- Fixed worker replicas or KEDA autoscaling.
- Alert notification channels and ownership conventions.
- Production promotion and rollback approval requirements.
- Application deletion safeguards.
- ECR image retention policies.

## Project Status

Architecture proposal under review. Implementation and validation will begin following agreement on the target architecture.
