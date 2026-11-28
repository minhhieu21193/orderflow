# Upwork portfolio entry

**Title** (56 characters)

Go API on AWS ECS Fargate: Terraform + GitHub OIDC CI/CD

**Description**

A Go HTTP API deployed to AWS ECS Fargate behind an Application Load Balancer, with Terraform for two environments (staging on Fargate Spot, prod on-demand) and a GitHub Actions pipeline that builds the image once, deploys to staging and waits for approval before prod. AWS access is OIDC only, with no access keys anywhere. It includes a CloudWatch dashboard, alarms to email, a budget tripwire, a per-day cost table and a one-command teardown. Verified on a real AWS account on 2026-11-28: `make up` to a healthy staging service in about 5 minutes, a staging deploy through OIDC, and `make down` leaving nothing billable but the state bucket.

**Skills** (5)

- Amazon Web Services
- Terraform
- Amazon ECS
- GitHub Actions
- Go

**Thumbnail**

`docs/evidence/aws/cw-requests-5xx.png`: the CloudWatch request graph from the real staging run. Use `docs/evidence/aws/cw-tasks-healthy.png` as the second image.

**Links**

- Repository: https://github.com/minhhieu21193/orderflow
- Deploy guide (architecture, costs, setup): `deploy/README.md` in the repository
- AWS evidence: `docs/evidence/aws/README.md` in the repository
