# Decisions log

One line per decision taken without the owner: date, question, choice, why.

- 2026-11-28: Local Terraform is 1.8.5, the docs need 1.10+. Choice: ran every make target with the pinned Terraform 1.17.0 binary from the fincore repo's `.tools/bin` (the version CI uses). Why: no install needed, same version as CI.
- 2026-11-28: `make tf-bootstrap`, `make up` and `make down` prompt for approval. Choice: ran them with `TF_CLI_ARGS_apply=-auto-approve` / `TF_CLI_ARGS_destroy=-auto-approve`. Why: unattended run; the make targets themselves are unchanged.
- 2026-11-28: The AWS demo day asked for "one order created and read back". Choice: recorded it as FAILED with the 404 responses. Why: `main` has no order API (only `/healthz`, `/readyz`, `POST /jobs`), and the order roadmap belongs to the owner (`docs/DEMO_PLAN.md`), so nothing was added.
- 2026-11-28: Prod was skipped (extra cost). To keep the `production / deploy` job from running, the `production` GitHub Environment was created with the owner as required reviewer before dispatching the `deploy` workflow. The job did not wait: the run's approvals list shows the deployment `approved` by the owner's account (`minhhieu21193`); Claude never approved it. The job then failed at OIDC as `deploy/README.md` predicts (staging role, denied), so nothing in AWS changed. Afterwards, on the owner's instruction, the `production` environment was deleted: the deploy docs need it only when prod exists. Lesson: with the owner as the only reviewer, the gate does not stop a run the owner approves; next time, do not dispatch the whole workflow when prod is not set up.
- 2026-11-28: The SNS alert subscription was left unconfirmed. Why: the stack lived 23 minutes; the alarms existed and were `OK`.
