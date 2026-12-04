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

Roadmap (not built): PostgreSQL, order API with idempotency keys, Redis cache, SQS worker, load test.

## What went wrong on the real run

- **The first health check got a 503.** The first `curl` right after `make up` returned an ALB 503. Cause: the first Fargate Spot task was still starting; 40 seconds later the service was steady. Rule now followed: check only after the service is stable. The deploy workflow already does this: it waits for steady state, then retries `/healthz` up to 10 times ([deploy-env.yml](.github/workflows/deploy-env.yml)). The manual check in the evidence run used `aws ecs wait services-stable` ([evidence](docs/evidence/aws/README.md)).
- **Alarms had nowhere to go.** The four alarms existed and were `OK`, but the SNS email subscription stayed `PendingConfirmation`. Cause: nobody clicked the confirmation email during the 23-minute run, so an alarm would have reached no one ([decisions log](docs/decisions-log.md)). Rule now followed: confirm the SNS subscription email right after `make up`, as step 2 of [first-time setup](deploy/README.md#first-time-setup) says.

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

- **Fargate Spot in staging, on-demand in prod.** Staging runs on `FARGATE_SPOT` ([envs/staging/main.tf](deploy/terraform/envs/staging/main.tf)) and prod on `FARGATE` ([envs/prod/main.tf](deploy/terraform/envs/prod/main.tf)). Spot cuts the staging task cost by about 70% ([cost table](deploy/README.md#cost-per-day)). The price: a staging deploy can wait for Spot capacity ([troubleshooting](deploy/README.md#troubleshooting)). Staging can take that; prod gets 2 on-demand tasks across 2 AZs.
- **Build the image once, promote the same bytes.** The `build` job saves the image as an artifact. Staging and prod each push that same tarball to their own ECR repository ([deploy.yml](.github/workflows/deploy.yml), [deploy-env.yml](.github/workflows/deploy-env.yml)), so prod runs exactly what staging tested. The cost: each environment keeps its own registry and its own copy of the image.
- **OIDC instead of access keys.** GitHub Actions gets short-lived AWS credentials through OIDC. Each deploy role trusts only the `sub` claim `repo:<owner>/<repo>:environment:<env>` ([github-oidc module](deploy/terraform/modules/github-oidc/main.tf)), so only a job in the matching GitHub Environment can assume it. There are no keys to store or rotate. In exchange, each AWS account needs a one-time bootstrap for the OIDC provider ([bootstrap](deploy/terraform/bootstrap/main.tf)), and the `production` environment needs its own `AWS_DEPLOY_ROLE_ARN`, or prod jobs are denied.
