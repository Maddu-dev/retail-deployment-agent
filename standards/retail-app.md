# retail-app review standards

## Security
- No secrets/tokens in code, configs, or tests (Gitleaks enforces in CI — flag anyway)
- Dependencies pinned: fixed versions in Dockerfiles, lockfiles committed

## Containers
- Base images pinned by tag; `dnf upgrade` retained in Dockerfiles
- Multi-stage builds; non-root user in the final stage

## CI
- Reusable callers must pass all required secrets explicitly (GITOPS_PAT, SONAR_TOKEN, DOCKERHUB_*)
- New caller workflows must watch their own `src/&lt;svc&gt;/**` paths — never copy another service's paths filter

## Contracts (a silent break here is an incident)
- Env var names are contracts (RETAIL_*_*) — changing one requires a chart update in retail-gitops
- Probe paths must match chart probes: `/health` (Go/NestJS), `/actuator/health/readiness` + `/liveness` (Java)