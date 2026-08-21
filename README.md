# k8s_export — GitOps manifests

Argo CD application manifests for the Crosswork AI agent platform, laid out in the
same convention as `apj-sp-agentic-ai-JIO-CICD-Deployment`.

## Layout

```
<service>/application.yaml        Argo CD Application (namespace: argocd)
<service>/k8s/                    manifests Argo syncs
<service>/k8s/<component>/        one directory per workload/component
```

`<service>` folder name == Argo CD Application name == target Kubernetes namespace
(except `agent-config-service`, `agent-flow-ui` and `core-infrastructure`, which
deploy into `default`). File names are the resource kind, lowercase and singular —
`deployment.yaml`, `service.yaml`, `configmap.yaml`, `pvc.yaml`, `hpa.yaml`,
`cronjob.yaml`, `rbac.yaml`, `namespace.yaml`. Disambiguation comes from the
directory, never the filename. Related resources are stacked in one file with
`---` (ClusterIP + NodePort in `service.yaml`, Deployment + PDB in `deployment.yaml`).

## Conventions

- Namespaces carry `ecr-auth: enabled`, which drives ECR credential injection.
- Images come from `252864143672.dkr.ecr.ap-south-1.amazonaws.com/crosswork-e`;
  every pod spec sets `imagePullSecrets: [ecr-registry-secret]`.
- External access is NodePort only — there are no Ingress or LoadBalancer services.
- Deployments roll with `maxSurge: 1, maxUnavailable: 0`.
- No `annotations:` blocks anywhere.

## Secrets

**Secrets are never committed** — `.gitignore` blocks `*secret*.yaml`. Create them
out of band before the first sync. Required per service:

| Service | Namespace | Components | Required secrets |
|---|---|---|---|
| `agent-config-service` | `default` | — | `agent-config-api-keys`, `agent-config-db-secret`, `ecr-registry-secret`, `mongodb-secret`, `nso-mcp-credentials` |
| `agent-dashboard` | `agent-dashboard` | — | `ecr-registry-secret` |
| `agent-flow-ui` | `default` | 2 | `ecr-registry-secret` |
| `alarm-manager` | `alarm-manager` | — | `agent-config-api-keys`, `ecr-registry-secret` |
| `audit-agent` | `audit-agent` | 5 | `audit-agent-secrets`, `ecr-registry-secret`, `electric-secret` |
| `can-aaipe` | `can-aaipe` | 15 | `can-aaipe-db-secrets`, `ecr-registry-secret`, `osupgrade-agent-secrets`, `osupgrade-api-gateway-secret`, `pool-manager-secret`, `specialist-agents-credentials` |
| `cisco-app` | `cisco-app` | — | `ecr-registry-secret` |
| `config-drift` | `config-drift` | 3 | `config-drift-secrets`, `ecr-registry-secret` |
| `config-drift-v3` | `config-drift-v3` | 4 | `config-drift-mongodb-credentials`, `config-drift-secrets`, `ecr-registry-secret` |
| `core-infrastructure` | `default` | 4 | `ecr-registry-secret` |
| `cplaning` | `cplaning` | 10 | `capplan-secrets`, `ecr-registry-secret` |
| `event-correlator` | `event-correlator` | — | — |
| `event-correlator-v1-1` | `event-correlator-v1-1` | 3 | `ecr-registry-secret`, `event-correlator-v11-secrets` |
| `kg-sandbox` | `kg-sandbox` | 6 | `ecr-registry-secret` |
| `kgupdate-v4` | `kgupdate-v4` | 8 | `ecr-registry-secret`, `isis-etl-secrets`, `tbl-sync-secrets` |
| `mcp-inspector` | `mcp-inspector` | — | `ecr-registry-secret`, `mcp-inspector-auth` |
| `mcp-server` | `mcp-server` | 6 | `ecr-registry-secret`, `mcp-cnc-secret`, `mcp-kafka-secret`, `mcp-nso-secret` |
| `netadvisor-agent` | `netadvisor-agent` | 2 | `ecr-registry-secret`, `netadvisor-secrets` |
| `network-health-prediction` | `network-health-prediction` | 2 | `ecr-registry-secret`, `nhp-secrets` |
| `pca` | `pca` | 4 | `ecr-registry-secret`, `pca-mock-secrets`, `pca-webhook-secrets` |
| `pems` | `pems` | 3 | `ecr-registry-secret`, `pems-secrets` |
| `pisert` | `pisert` | 6 | `ecr-registry-secret`, `pisert-agent-secrets` |
| `rag-service` | `rag-service` | 9 | `config-search-secret`, `ecr-registry-secret`, `minio-credentials`, `rag-service-cloud-secrets`, `redis-credentials` |
| `service-netadvisor` | `service-netadvisor` | 8 | `cnc-credentials`, `ecr-registry-secret` |
| `tbfc` | `tbfc` | — | `ecr-registry-secret` |
| `tbfc-eca-compare` | `tbfc-eca-compare` | 2 | `ecr-registry-secret`, `tbfc-eca-compare-secrets` |
| `ticket-dashboard` | `ticket-dashboard` | — | `ecr-registry-secret` |
| `ticketing-system` | `ticketing-system` | 4 | `ai-ticketing-secrets`, `ecr-registry-secret` |
| `toxic-factor` | `toxic-factor` | — | `ecr-registry-secret` |

## Provenance

Generated from a live-cluster export. Runtime-only state was dropped: ReplicaSets,
Events, Endpoints/EndpointSlices, ControllerRevisions, Leases, pod metrics, bound
PersistentVolumes, CronJob-spawned Jobs, StatefulSet-materialised PVCs, and
timestamped ConfigMap snapshots. Live fields (`uid`, `resourceVersion`,
`creationTimestamp`, `status`, `clusterIP`, `ownerReferences`, `last-applied-configuration`)
were stripped from every object.
