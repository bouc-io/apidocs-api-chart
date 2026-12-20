# apidocs-api-chart

Helm chart for **apidocs-api-server**, the aggregated OpenAPI documentation of the bouc.io
platform, served at `https://api.<CLUSTER_DOMAIN>/v1/api-docs`.

## What it deploys

A single stateless Deployment plus a ClusterIP Service. **No database and no Redis**: the service
holds an in-memory spec cache only, which is why this chart has no `dependencies:` (unlike its
`*-api-chart` siblings).

| Object | Name |
|---|---|
| Deployment | `apidocs-api-chart` |
| Service | `apidocs-api-chart` (port 80 to container port `environment.PORT`) |
| ServiceAccount | `apidocs-api-chart` (when `serviceAccount.create`) |
| PodDisruptionBudget | `apidocs-api-chart-pdb` (when `pdb.create`) |
| Ingress | `apidocs-api-chart` (when `ingress.enabled`) |

Names assume FluxCD's `releaseName: apidocs-api-chart`, which is also the Service name other
workloads and Istio route to; any other release name `<release>` gives
`<release>-apidocs-api-chart`. The container is named `apidocs-api-chart` either way, so use `-c
apidocs-api-chart` with `kubectl exec`.

The PodDisruptionBudget covers the app pods and allows one unavailable pod by default, so a node
drain can always evict a single-replica pod.

## Values

Values live in three files. There is no plain `values.yaml`, so always pass `base` plus exactly
one environment file, `helm lint` included.

| File | Purpose |
|---|---|
| `base.values.yaml` | Defaults shared by every environment |
| `lcl.values.yaml` | Local cluster overrides |
| `snbx.values.yaml` | Sandbox cluster overrides |

> In the cluster, FluxCD supplies values from generated ConfigMaps via `valuesFrom:`, not from these
> files directly. They are the source the ConfigMaps are generated from.

### Image

`image.registry` and `image.repository` are separate values, joined by the `apidocs-api-chart.image`
helper, so a relocating operator overrides only the registry half, per release or through
`global.imageRegistry`. A `repository` whose first path segment already looks like a host is used
verbatim. An empty `image.tag` falls back to the chart's `appVersion`. In the cluster, FluxCD image
automation sets the tag on the HelmRelease in `fluxcdboucio`, so the tag in these files only matters
for a manual install.

### App configuration

Non-secret settings are the `environment` block, rendered into the Deployment. What each variable
means is in `apidocs-api-server/.env.example`.

`environment.*_API_URL` selects which services are aggregated. The defaults are the in-cluster
Services of the API releases: `agent-api-chart`, `memory-api-chart`, `admin-api-chart`,
`portal-api-chart` and `memory-distiller-chart`. The UI Services (`agent-chart-service`,
`admin-chart-service` and the like) serve no spec.

Each upstream must expose `/openapi.json`. That traffic is east-west only: those paths are not
routed at the Istio edge and need no CORS entry. `environment.SPEC_TTL_MS` sets how long a fetched
spec is reused and `environment.SPEC_FETCH_TIMEOUT_MS` the per-upstream timeout.

### Annotations

`podAnnotations` carries the Prometheus scrape trio (`prometheus.io/scrape`, `path`, `port`). The
port must match `environment.PORT`, or the metrics are silently never collected.

## Probes

Both probes come from values and hit `/healthz`, which returns 200 whenever the process is up.
This is deliberate: a failing upstream must not fail the pod's probe, because the other specs still
load and the page still renders. Per-upstream state is in the `/healthz` body.

## Edge routing (not part of this chart)

Reaching the docs from outside the cluster depends on three pieces in `infrastructure/`, in both
environments:

1. **Istio api VirtualService** (`boucio-api-virtualservice` in the ingress gateway file): one
   `prefix: /v1/api-docs` route to `apidocs-api-chart.default.svc.cluster.local:80`. That single
   prefix covers the HTML page, the Swagger UI assets, and every `/v1/api-docs/specs/*.json`, and
   there is no rewrite: the app mounts on the same absolute path it is served on.
2. **oauth2-proxy `api_routes`** deliberately leaves `/v1/api-docs` out. Every other API path family
   answers a signed-out caller with a 401; the docs are opened by a browser, so a signed-out
   visitor is sent to the Keycloak login instead.
3. **Istio authorization policy** (`*.authz-apidocs-api.yaml`): a browser call without a bearer is
   checked by ext-authz against oauth2-proxy, which puts the session's access token on the request,
   and the policy then requires that token like on every other backend. `/healthz` and `/metrics`
   stay exempt.

## Local usage

```bash
helm lint . -f base.values.yaml -f lcl.values.yaml
helm template apidocs-api-chart . -f base.values.yaml -f lcl.values.yaml
helm install apidocs-api-chart . -f base.values.yaml -f lcl.values.yaml
```

Swap `lcl.values.yaml` for `snbx.values.yaml` on the sandbox cluster. A bare `helm lint .` fails,
because there is no `values.yaml` to fall back on.

> The chart must be published to the chart registry by CI before FluxCD can reconcile it. Pushing
> chart source to git is not enough.

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
