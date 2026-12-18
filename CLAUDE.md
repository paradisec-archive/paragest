# Paragest

## How we work

- Sign-off: Full review. A bug could lose archive files: Paragest writes to the catalogue, then deletes the upload.
- Breaking changes: fine. John deploys the only copy.
- Issues: GitHub.

## Deploying

- `bin/release stage|prod` fast-forwards the `stage`/`prod` branch to main, runs `cdk deploy` with AWS profile
  `nabu-stage`/`nabu-prod`, and creates a Sentry release. `--diff` previews; `--branch` deploys the current branch to
  stage.
- Base images (`node:lts-trixie-slim`, `ubuntu:latest`) are pinned to their digest at synth, so a redeploy picks up
  upstream fixes without a code change.
- Running version: take the image from the newest Batch job definition revision
  (`aws batch describe-job-definitions --status ACTIVE`), log Docker in to ECR, and run `node --version` in it. Lambdas
  use the AWS-managed `nodejs24.x` runtime.
