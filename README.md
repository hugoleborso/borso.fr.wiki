# docs/

Operational + architectural docs for the `borso.fr` monorepo. Read [`/CLAUDE.md`](CLAUDE) first for conventions; this folder covers the *why* and the *how*.

| File | What's in it |
| --- | --- |
| [`architecture.md`](architecture) | What runs where, AWS regions, scaling-to-zero invariants, cost target. |
| [`flows.md`](flows) | Preview deploy, production deploy, shared-infra deploy, budget alarm, resource lifecycles. |
| [`aws-setup.md`](aws-setup) | One-time manual setup: account hardening, Identity Center, CDK bootstrap, GitHub Environments, Variables, deploying `infra/shared/` for the first time. |
| [`operator-backlog.md`](operator-backlog) | Tasks only the operator can do, because they need AWS write, IAM, repository settings or a third-party console. Open and done. |
| [`local-dev.md`](local-dev) | Local toolchain, SessionStart hook, husky hooks, common commands, when to `--no-verify`. |
| [`adding-an-app.md`](adding-an-app) | Checklist for landing a new app. |
| [`consuming-borso-infra-from-another-repo.md`](consuming-borso-infra-from-another-repo) | Deploying an app from another repository with `@borso/infra`: subject format, deploy role, submodule, workspace, catalog, deploy workflow, why previews are out. talos used it before moving into `apps/talos`. |
