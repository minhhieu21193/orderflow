# orderflow

A small Go HTTP API deployed on AWS ECS Fargate behind an ALB. Terraform
defines staging and prod, and GitHub Actions deploys with OIDC (no access
keys), with a manual approval gate before prod. CloudWatch provides a
dashboard and alarms, and an AWS Budgets tripwire catches a stack left running.
Staging was verified on a real AWS account on 2026-11-28; prod was not created
([evidence](docs/evidence/aws/README.md)).

![Requests and 5xx on staging](docs/evidence/aws/cw-requests-5xx.png)
*Staging ALB, 2026-11-28 (UTC): the spike is 300 test `/healthz` requests with no target 5xx. The single ELB 5xx point near 10:35 is the 503 returned while the first Spot task was still starting.*

![Running tasks and healthy targets on staging](docs/evidence/aws/cw-tasks-healthy.png)
*Same run: one task running and healthy from 10:36. The short rise to 2 overlaps the CI staging deploy (10:36–10:46).*

## Endpoints

These are the routes registered in `cmd/api/main.go`:

| Route | Response |
|---|---|
| `GET /healthz` | `200`, plain text `ok` (liveness; the CI deploy smoke-tests it through the ALB) |
| `GET /readyz` | `200`, `{"status":"ready"}` (readiness; the ALB target group health check) |
| `POST /jobs` | Body `{"job": <int>}`. `202` once a worker takes the job from an in-memory channel; `400` on invalid JSON. Nothing can be read back. |

There is no order API yet.

## Status

Built:

- [x] HTTP API: the three routes above, a pool of 3 in-memory workers, and graceful shutdown on SIGINT/SIGTERM that drains queued jobs
- [x] Unit tests for the probe handlers in `internal/httpapi`
- [x] Dockerfile and `docker-compose.yml` (API only)
- [x] Terraform: bootstrap (state bucket, OIDC provider) and staging/prod environments from shared modules
- [x] CI: `go vet`, `go test -race`, image build with smoke test and Trivy, Terraform fmt/validate/tflint/checkov
- [x] Deploy workflow: build once, deploy to staging through OIDC, manual approval before prod
- [x] CloudWatch dashboard, 4 alarms (5xx, p95 latency, CPU, running tasks) to SNS email, monthly budget alerts
- [x] One real staging run: `make up` to a steady service in about 5 minutes, OIDC deploy, `make down` with only the state bucket and its KMS key left

Not built yet:

- PostgreSQL in the app (the Terraform `rds` module exists but is off, and the code does not connect to a database)
- Idempotency keys on `POST /orders` (the order API itself does not exist)
- Redis cache
- SQS worker (the current worker pool is an in-memory channel)
- Load test

## Run

```bash
make run          # or: go run ./cmd/api
curl localhost:8080/healthz
# ok
```

`cmd/api` reads one environment variable, `PORT` (default `8080`).
`internal/config` also parses `LOG_LEVEL`, but `cmd/api` does not use it yet.

## Deploy on AWS

The `deploy/` directory runs the API on ECS Fargate behind an ALB. It uses
Terraform with staging and prod environments, and a GitHub Actions pipeline
that authenticates with OIDC. `make up ENV=staging` and
`make down ENV=staging` create and remove an environment. Setup, costs and
troubleshooting are in [deploy/README.md](deploy/README.md).

## Layout

```
cmd/api/            entrypoint: routes, worker pool, graceful shutdown
internal/config/    environment-based configuration (not wired into cmd/api yet)
internal/httpapi/   probe handlers and request-logging middleware (cmd/api mounts /readyz from here)
deploy/             Terraform and the AWS deploy guide
docs/evidence/aws/  output and CloudWatch images from the 2026-11-28 staging run
```

## Design notes

Trade-offs from the real AWS run, recorded in [docs/decisions-log.md](docs/decisions-log.md):

- **Staging only, prod skipped to save cost.** The prod approval gate was configured, but with the owner as the only reviewer it does not stop a run the owner approves. The prod job then failed at OIDC (staging role denied), so nothing in AWS changed. Lesson: do not dispatch the whole workflow when prod is not set up. ([decisions log](docs/decisions-log.md))
- **A failed check recorded as failed.** The demo plan asked for "one order created and read back". The app has no order API, so the check is recorded as FAILED with the 404 responses instead of adding an order route on the day. ([decisions log](docs/decisions-log.md))
- **Same Terraform version as CI.** The local Terraform was 1.8.5, older than the 1.10 the deploy needs. Every make target ran with the pinned 1.17.0 binary that CI uses, instead of installing another version. ([decisions log](docs/decisions-log.md))
