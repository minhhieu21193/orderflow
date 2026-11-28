# AWS evidence: staging on ECS Fargate (2026-11-28)

One real run of `deploy/README.md` first-time setup against a personal AWS
account, region `ap-southeast-1`, staging only. Prod was not created.
Account ID, ALB DNS name and ARNs are redacted (`XXXXXXXXXXXX`, `<alb-dns>`).

| Step | Time (UTC) | Result |
|---|---|---|
| `make tf-bootstrap` | 10:28 | 10 resources: state bucket, its KMS key, GitHub OIDC provider |
| `make up ENV=staging` | 10:29:56 → 10:35:17 | ECR (3) then 57 resources; image for `HEAD` pushed with buildx |
| GitHub setup | 10:36 | Environment `staging`, repository variable `AWS_DEPLOY_ROLE_ARN` |
| `deploy` workflow (dispatch) | 10:36 → 10:46 | build ✓, staging deploy through OIDC ✓ (incl. ALB smoke test), production ✗ (see below) |
| `make down ENV=staging` | 10:49:52 → 10:53:14 | `Destroy complete! Resources: 60 destroyed.` |

Environment up: **23 minutes**. At the README's $3.05/day estimate that is
about $0.05; with NAT and ALB billed per started hour, roughly $0.10–0.15.

## Checks

| Check | Result |
|---|---|
| `GET /healthz` through the ALB | **PASS**: `HTTP/1.1 200 OK`, body `ok` |
| `GET /readyz` through the ALB | **PASS**: `{"status":"ready"}`, HTTP 200 |
| One order created and read back | **FAILED**: the app has no order API on `main` (see below) |
| ECS service steady | **PASS**: `aws ecs wait services-stable` returned; 1/1 running on `FARGATE_SPOT`, rollout `COMPLETED`, event `has reached a steady state`; target `healthy` |
| CloudWatch dashboard and alarms | **PASS**: dashboard `orderflow-staging`; alarms `cpu-high`, `http-5xx`, `latency-p95`, `running-tasks-low`, all `OK` |
| GitHub OIDC deploy to staging | **PASS**: `staging / deploy` job succeeded |
| Nothing billable after `make down` | **PASS**: see "After teardown" |

### Order API

The routes registered in `cmd/api/main.go` are `GET /healthz`, `GET /readyz`
and `POST /jobs` (puts an integer on an in-memory worker channel, returns
202, nothing to read back). `internal/httpapi` has the same two probes.
There is no order route under any prefix, and `main` is the only branch.
Orders are on the README roadmap (PostgreSQL layer, idempotent
`POST /orders`), which the owner builds; it was not added for this run.

```
checked 2026-11-28T10:49:10Z against the staging ALB
POST /orders         -> HTTP 404
GET /orders          -> HTTP 404
GET /orders/1        -> HTTP 404
POST /v1/orders      -> HTTP 404
GET /v1/orders/1     -> HTTP 404
POST /api/orders     -> HTTP 404
POST /jobs {job:1}   -> HTTP 202
GET /jobs/1          -> HTTP 404
```

### ECS service

```
curl -i http://<alb-dns>/healthz
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 2

ok

aws ecs describe-services --cluster orderflow-staging --services orderflow-staging
{
    "status": "ACTIVE",
    "desired": 1,
    "running": 1,
    "pending": 0,
    "rollout": "COMPLETED",
    "capacity": "FARGATE_SPOT",
    "lastEvents": [
        "(service orderflow-staging) has reached a steady state.",
        "(service orderflow-staging) (deployment ecs-svc/...) deployment completed.",
        "(service orderflow-staging) registered 1 targets in (target-group arn:aws:elasticloadbalancing:ap-southeast-1:XXXXXXXXXXXX:targetgroup/orderflow-staging/...)"
    ]
}
```

The first `curl` right after `make up` returned an ALB 503 while the first
Spot task was still starting; 40 seconds later the service was steady.

### CloudWatch

Images rendered by CloudWatch itself (`get-metric-widget-image`) from the
`orderflow-staging` dashboard widgets, last 30 minutes. The spike is 300
`/healthz` requests sent as test traffic.

| | |
|---|---|
| ![Requests and 5xx](cw-requests-5xx.png) | ![Tasks and healthy targets](cw-tasks-healthy.png) |
| ![Target response time](cw-response-time.png) | ![CPU and memory](cw-cpu-memory.png) |

```
orderflow-staging-cpu-high           OK
orderflow-staging-http-5xx           OK
orderflow-staging-latency-p95        OK
orderflow-staging-running-tasks-low  OK
```

The SNS email subscription stayed `PendingConfirmation`: nobody clicked the
confirmation email during the 23 minutes.

### Deploy workflow

Run 46136003219 (`workflow_dispatch` on `main`): `build` ✓,
`staging / deploy` ✓ (OIDC, push to ECR, new task definition revision,
steady state, `/healthz` smoke test). `production / deploy` ✗:
`Could not assume role with OIDC: Not authorized to perform
sts:AssumeRoleWithWebIdentity` for the staging role. This is the behaviour
`deploy/README.md` describes when prod has no role of its own: denied,
nothing changed. Why the production job ran at all is in
`docs/decisions-log.md`.

## After teardown

```
EC2:
ECS clusters:
ELBv2:
NAT:
EIP:
EBS:
RDS:
ECR:
VPC (non-default):
Log groups orderflow:
KMS keys (orderflow aliases): alias/orderflow-tfstate
S3: orderflow-tfstate-XXXXXXXXXXXX-ap-southeast-1
```

Left on purpose: the bootstrap state bucket, its KMS key (~$1/month) and the
GitHub OIDC provider (free). The `AWS_DEPLOY_ROLE_ARN` variable was deleted,
so pushes to `main` skip the deploy again.
