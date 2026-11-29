# diq-gitops

Argo CD GitOps bootstrap, Istio ambient mesh manifests, Gateway API routes, `ApplicationSet` definitions, environment release manifests, and local demo umbrella chart for **DisputeIQ**.

## Repository Structure

- `bootstrap/root-app.yaml`: Argo CD App-of-Apps entrypoint.
- `platform/wave-1-operators/istio-ambient.yaml`: Istio ambient mode + `diq-apps` namespace.
- `platform/wave-2-shared/gateway-api.yaml`: Gateway API `Gateway`, `HTTPRoute`, and Keycloak `RequestAuthentication`.
- `policies/mesh-mtls-strict.yaml`: Mesh-wide `PeerAuthentication` (`STRICT`) and SPIFFE `AuthorizationPolicy` allow-lists.
- `appsets/apps.yaml`: `ApplicationSet` scanning `envs/*/apps/*.yaml`.
- `charts/diq-stack/`: Local demo umbrella chart.
- `envs/`, `kargo/`: Environment promotion and release configs.
