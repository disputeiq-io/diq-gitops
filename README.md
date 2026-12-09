# diq-gitops

Argo CD GitOps bootstrap, Istio ambient mesh manifests, Gateway API routes, Strimzi Kafka cluster & topics, `ApplicationSet` definitions, environment release manifests (`dev`, `staging`, `prod`), Kargo promotion pipeline, and local 9-service umbrella Helm chart for **DisputeIQ**.

## Repository Structure

- `bootstrap/root-app.yaml`: Argo CD App-of-Apps entrypoint (`diq-root`).
- `platform/wave-0-crds/gateway-api-crds.yaml`: Sync wave 0 Argo CD Applications for Kubernetes Gateway API CRDs and Strimzi Kafka CRDs.
- `platform/wave-1-operators/istio-ambient.yaml`: Istio ambient mode (`base`, `istiod`, `istio-cni`, `ztunnel`) + `diq-apps` namespace (restricted PSS + `istio.io/dataplane-mode: ambient`).
- `platform/wave-1-operators/strimzi-kafka-operator.yaml`: `diq-infra` namespace + Strimzi Kafka Operator Argo CD Application (sync wave 1).
- `platform/wave-2-shared/kafka-cluster-and-topics.yaml`: Strimzi KRaft `KafkaNodePool` + `Kafka` cluster (`3.9.0`, TLS/mTLS listener on `9093`) + `KafkaTopic` CRs (`.v1` and `.dlq`).
- `platform/wave-2-shared/gateway-api.yaml`: Gateway API `Gateway`, `HTTPRoute` (`/api/v1` -> `diq-gateway`, `/` -> `diq-web`), illustrative Istio Ambient GAMMA canary `HTTPRoute` (`90%` `diq-agent-service` / `10%` `diq-agent-service-canary`), and Keycloak `RequestAuthentication`.
- `policies/mesh-mtls-strict.yaml`: Mesh-wide `PeerAuthentication` (`STRICT`), `allow-nothing` default-deny, and SPIFFE `AuthorizationPolicy` allow-lists for all 8 production services.
- `appsets/apps.yaml`: `ApplicationSet` scanning `envs/*/apps/*.yaml`.
- `envs/dev/`, `envs/staging/`, `envs/prod/`: Environment release manifests (`apps/*.yaml` + `values/*.yaml`). `dev` and `staging` include all 9 services; `prod` deploys the 8 production services (excluding `diq-network-simulator`).
- `kargo/project.yaml`, `kargo/warehouse.yaml`, `kargo/stages.yaml`: Kargo `Project`, `Warehouse`, and progressive `dev -> staging -> prod` promotion pipeline.
- `charts/diq-stack/`: Local 9-service umbrella Helm chart for kind/local development.

## Declarative Argo CD Bootstrap

Apply the wave-0/1/2 platform manifests, mesh policies, and Argo CD root application:

```bash
kubectl apply -f platform/wave-0-crds/
kubectl apply -f platform/wave-1-operators/
kubectl apply -f platform/wave-2-shared/
kubectl apply -f policies/mesh-mtls-strict.yaml
kubectl apply -f bootstrap/root-app.yaml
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
