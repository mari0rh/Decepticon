# 0021. Multi-tenant Kubernetes deployment: one namespace per engagement

- **Status:** Proposed
- **Date:** 2026-12-01
- **Deciders:** (pending review)
- **Related:** [ADR-0006](0006-agent-driven-container-lifecycle.md) (plans `KubernetesBackend` and `OPS_BACKEND=kubernetes`), [ADR-0002](0002-pr-tiering-and-blast-radius.md) (tier of this change), `docker-compose.yml` (`decepticon-net` / `sandbox-net` invariant, the "user == host owner" multi-tenant note), PR #1211 (per-run proxy credential binding), `middleware/budget.py` (spend tags), `model-catalog/README.md` (OSS/SaaS catalog split and SaaS admission)

## Context

Decepticon OSS is deployed with Docker Compose: one host, one operator, a single
management plane (`decepticon-net`: `postgres`, `litellm`, `skillogy`, `cli`) and
a single execution plane (`sandbox-net`: `sandbox`, `c2-sliver`, `rea-mcp`), with
`langgraph` and `neo4j` as the only services on both. The compose file states the
tenant assumption in one line — *"OSS scope: user == host owner. Multi-tenant
deployments never expose the docker socket to a tenant CLI"* — and leaves the
multi-tenant path to a downstream override. There is no chart, no manifest and no
`KubernetesBackend`; ADR-0006 declares the backend as future work behind
`OPS_BACKEND=kubernetes`.

The hosted product (Decepticon Cloud) already separates control from data plane:
`model-catalog/README.md` describes a SaaS Cloud Run proxy, pinned catalog
snapshots, and tenant/BYOK/billing overlays with a separate provider-admission
step. What does not exist anywhere is a stated, testable model for running many
tenants on one orchestrated cluster.

That model is non-obvious for two reasons. First, the workload is offensive: one
engagement's artefacts (captured credentials, payloads, session data) must never
be reachable by another, so filesystem and network sharing are not acceptable
shortcuts. Second, the agent must reach the internet by design, which turns
egress into an abuse vector attributed to the platform's own addresses.

## Decision

Deploy the data plane on Kubernetes with **the engagement as the tenancy unit**
and **one namespace per engagement** as the default isolation level
(`OPS_BACKEND=kubernetes`).

1. **Unit.** A tenant owns engagements; each engagement gets its own namespace,
   its own `PersistentVolumeClaim`, its own `langgraph` pod, its own `sandbox`
   pod and, on demand, its own sidecars. Nothing per-engagement is shared with a
   sibling engagement of the same tenant.
2. **Networks.** Two network planes mirror the compose invariant. The management
   plane (proxy, metadata store, skill graph) is a shared, tenant-scoped service
   set; the execution plane is namespace-local. `langgraph` is the only workload
   with a route into both. `NetworkPolicy` defaults to deny, and no execution pod
   may reach the proxy or the metadata store.
3. **No docker socket.** The sandbox speaks HTTP to the daemon, as in compose;
   `docker.sock` is never mounted into a tenant CLI or agent pod. Any feature that
   needs it (`/blue` in OSS) is not part of the hosted deployment.
4. **Credentials.** Two funding modes per tenant: platform credits (the platform's
   key, brokered by the proxy) or BYOK (the tenant's key in a secret store,
   injected per run). Either way the run binds its own proxy key, extending the
   per-run binding in PR #1211.
5. **Cost and quota.** LiteLLM virtual keys per tenant carry the budget, the model
   allowlist and the rate limits; every spend record carries a `tenant_id` tag
   next to the existing `engagement:` and `agent:` tags, so per-tenant caps and
   per-engagement caps are two filters over the same source of truth.
6. **Data partitioning.** Postgres rows carry `tenant_id` with row-level
   security; Neo4j uses one database per tenant and one label per engagement; the
   skill graph is read-only shared input, never per-tenant state.
7. **Confinement.** The sandbox runs non-root, read-only root filesystem, no
   capabilities, with a per-namespace `ResourceQuota`. Stronger kernel isolation
   (gVisor/Kata, or the OpenShell gateway that already compiles a confinement
   policy from the RoE) is a configuration of this model, not a redesign.

Isolation levels and their blast radius:

| Level | Boundary | Cost | Blast radius on an app bug |
|---|---|---|---|
| 1 | namespace per tenant, shared PVC | low | leaks across engagements of one tenant |
| 2 (**default**) | namespace + PVC per engagement | medium, ephemeral pods | one engagement |
| 3 | dedicated node pool / cluster | high | contractually isolated |

Level 3 stays an enterprise option; level 1 is rejected for this product because
engagement artefacts are the payload.

## Consequences

- **Easier:** the OSS compose invariant becomes a tested Kubernetes invariant
  instead of a comment; per-tenant budgets reuse the existing spend-tag pipeline;
  the catalog's provider admission and the per-run key binding already fit the
  shape; an enterprise on-prem or private-cloud deployment becomes possible
  without forking the application.
- **Harder:** every cross-plane call has to be explicitly allowed per namespace,
  so a new service cannot reach another plane "because the compose network had
  it". Ephemeral data planes mean engagement start cost moves from
  `docker compose up` to pod scheduling plus PVC binding.
- **Given up:** a shared sandbox host. The current OSS single-host model is
  faster and cheaper for one operator and remains the default for local use; the
  hosted path does not inherit it.
- **Migration:** `docker_compose_backend.go` keeps its interface and gains a
  Kubernetes implementation behind `OPS_BACKEND`; `EngagementContext` gains a
  `tenant_id` propagated to workspace path, proxy key and spend tags; invariant
  tests in the style of `tests/test_compose_network_isolation.py` are added for
  the manifests. No change to agent prompts, skills, middleware or the compose
  file.

## Alternatives considered

- **Keep compose on one big host per tenant.** Rejected: a whole VM per tenant
  makes idle cost proportional to tenants, and it does not scale past a handful.
- **Namespace per tenant with a shared PVC (level 1).** Rejected: an application
  bug or a path traversal in an agent tool becomes cross-engagement data
  exposure, which is exactly the failure this product cannot have.
- **Pod per engagement without a namespace (labels only).** Rejected: Kubernetes
  policies (`NetworkPolicy`, `ResourceQuota`, RBAC) are namespace-scoped; labels
  are not a boundary.
- **Per-engagement VM (Kata/Firecracker) as the default.** Deferred: strongest
  isolation, but scheduling and cold-start cost are unjustified until an
  enterprise contract requires it.

## Open questions

- **Egress.** An offensive workload must reach the internet, so per-tenant egress
  allowlists derived from the RoE are required; a shared NAT makes every tenant's
  traffic attributable to the platform. How far enforcement can live in
  `NetworkPolicy` versus an explicit proxy is unresolved.
- **Idle cost.** Sandboxes scale to zero, but LangGraph checkpoints and the graph
  database persist per engagement. The retention window is a pricing decision
  before it is a technical one.
- **Abuse controls.** Rate limits per tenant exist in the proxy; volumetric
  scanning against a third party does not show up there. Detection needs egress
  telemetry that does not exist yet.
- **Tenant deletion.** "Delete tenant" must remove PVCs, Neo4j databases, spend
  records and checkpoints together; no single owner of that transaction exists
  today.

## Phasing

1. **Phase 0 (no cluster):** virtual keys per tenant with budgets and allowlists,
   `tenant_id` in spend tags, tenant-scoped workspace paths. Deliverable inside the
   current container model.
2. **Phase 1:** `KubernetesBackend`, namespace + PVC per engagement,
   `NetworkPolicy` default-deny, invariant tests.
3. **Phase 2:** sandbox hardening (non-root, read-only root FS, quotas, egress
   policy), OpenShell gateway as the confinement primitive.
4. **Phase 3:** BYOK secret injection, dedicated node pools for enterprise
   tenants.
