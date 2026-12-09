# diq-gitops

Argo CD GitOps bootstrap, Istio ambient mesh manifests, Gateway API routes & waypoint, Strimzi Kafka cluster & topics, `ApplicationSet` definitions, environment release manifests (`dev`, `staging`, `prod`), Kargo promotion pipeline, and local 9-service umbrella Helm chart for **DisputeIQ**.

## Repository Structure

- `bootstrap/projects.yaml`: Argo CD `AppProject` definitions (`diq-dev`, `diq-staging`, `diq-prod`) referenced by `appsets/apps.yaml`.
- `bootstrap/root-app.yaml`: Argo CD App-of-Apps entrypoint (`diq-root`).
- `platform/wave-0-crds/gateway-api-crds.yaml`: Sync wave 0 Argo CD Applications for Kubernetes Gateway API CRDs and Strimzi Kafka CRDs.
- `platform/wave-1-operators/istio-ambient.yaml`: Istio ambient mode (`base`, `istiod`, `istio-cni`, `ztunnel`) + `diq-apps` namespace (restricted PSS, `istio.io/dataplane-mode: ambient`, `istio.io/use-waypoint: diq-apps-waypoint`).
- `platform/wave-1-operators/strimzi-kafka-operator.yaml`: `diq-infra` namespace + Strimzi Kafka Operator Argo CD Application (sync wave 1).
- `platform/wave-2-shared/kafka-cluster-and-topics.yaml`: Strimzi KRaft `KafkaNodePool` + `Kafka` cluster (`3.9.0`, internal mesh-encrypted `plain` listener on `9092` and TLS/mTLS listener on `9093`) + all 14 `KafkaTopic` CRs (7 domain topics + 7 `.dlq` topics matching `TopicNames.java`).
- `platform/wave-2-shared/gateway-api.yaml`: Gateway API `Gateway` (`disputeiq-ingress`), Istio Ambient L7 waypoint (`diq-apps-waypoint`), `HTTPRoute` (`disputeiq-routes`), GAMMA `HTTPRoute` (`diq-agent-canary`, defaulting to 100% `diq-agent-service` with a documented 90/10 canary split), and Keycloak `RequestAuthentication`.
- `policies/mesh-mtls-strict.yaml`: Mesh-wide `PeerAuthentication` (`STRICT`) and `diq-apps` `allow-nothing` default-deny baseline. Per-service `<svc>-callers` `AuthorizationPolicy` manifests are owned by each service Helm chart via `diq-helm-library` (`mesh.allowedPrincipals` in `envs/*/values/*.yaml`) to avoid resource-ownership collisions.
- `policies/kafka-authorization.yaml`: `AuthorizationPolicy` (`diq-kafka-clients` in `diq-infra`) scoping TCP port `9092` to `diq-dispute-service` and `diq-notification-service`.
- `appsets/apps.yaml`: `ApplicationSet` scanning `envs/*/apps/*.yaml`.
- `envs/dev/`, `envs/staging/`, `envs/prod/`: Environment release manifests (`apps/*.yaml` + `values/*.yaml`). `dev` and `staging` include all 9 services; `prod` deploys the 8 production services (excluding `diq-network-simulator`).
- `kargo/project.yaml`, `kargo/warehouse.yaml`, `kargo/stages.yaml`: Kargo `Project`, `Warehouse`, and progressive `dev -> staging -> prod` promotion pipeline.
- `charts/diq-stack/`: Local 9-service umbrella Helm chart for kind/local development.

## Declarative Argo CD Bootstrap

Apply the wave-0/1/2 platform manifests, mesh baseline policies, Argo CD `AppProject`s, and root application:

```bash
kubectl apply -f platform/wave-0-crds/
kubectl apply -f platform/wave-1-operators/
kubectl apply -f platform/wave-2-shared/
kubectl apply -f policies/
kubectl apply -f bootstrap/
```

## One-Command `diq-stack` Umbrella Helm Deployment

With all sibling DisputeIQ service repositories checked out alongside `diq-gitops`:

```bash
# Build chart dependencies for each subchart, then the umbrella chart
for svc in diq-gateway diq-tenant-service diq-dispute-service diq-document-service \
           diq-knowledge-service diq-agent-service diq-notification-service \
           diq-network-simulator diq-web; do
  helm dependency update "../$svc/chart"
done
helm dependency update charts/diq-stack

# Deploy all 9 services into diq-apps
helm upgrade --install diq-stack charts/diq-stack \
  --namespace diq-apps \
  --create-namespace
```

## Kargo Progressive Promotion

Apply the Kargo resources to enable automated freight creation and `dev -> staging -> prod` promotion (with manual approval + PR gate on `prod`):

```bash
kubectl apply -f kargo/project.yaml
kubectl apply -f kargo/warehouse.yaml
kubectl apply -f kargo/stages.yaml
```

## Verification (`helm lint` & `helm template`)

Verify the 9-service umbrella chart renders cleanly before committing:

```bash
helm lint charts/diq-stack
helm template diq-stack charts/diq-stack
```

When running locally against sibling checkouts, remove generated `Chart.lock` / `charts/` directories before committing so working trees stay clean.
