# Eval Cases — docker-devops-release-architect

> Scope: Production containerization, CI/CD, and release architecture: minimal multi-stage Dockerfiles, non-root hardening, Compose stacks, GitHub Actions, and rollback-ready deployments. Use when containerizing an app, setting up CI/CD, or planning a safe release/rollback.

1. **Scenario 1 (Primary Workflow Pressure):** User requests a deliverable covered by `docker-devops-release-architect` under time pressure.
   - **RED (without skill):** :---
   - **GREEN (with skill):** :---

2. **Scenario 2 (Edge Case & Quality Gate):** Task hits a common failure mode or boundary condition.
   - **RED (without skill):** Secrets or `.env` copied into image layers (`COPY . .` without `.dockerignore`).
   - **GREEN (with skill):** Container breakouts as `root` escalate host risk; create a dedicated non-root `USER`.
