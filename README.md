# Paragest

PARADISEC's ingestion pipeline. It picks up files uploaded to S3, checks them against
[Nabu](https://github.com/paradisec-archive/nabu), converts them to archival and presentation formats, and adds them to
the catalogue. It runs on AWS and is deployed with CDK.

## Useful commands

- `pnpm install` installs the packages and the git hooks
- `pnpm run lint` runs every check: types, Biome, Knip and the tests
- `pnpm run test` runs the tests
- `pnpm run codegen` regenerates the GraphQL types from Nabu's schema
- `bin/release <stage|prod> --diff` compares the deployed stack with your checkout
- `bin/release <stage|prod>` deploys `main`
- `bin/release stage --branch` deploys the current branch to stage

## Architecture

### Assumptions

- Data going through the ingestion system is transient and there is no impact if anything is lost

## TODO

- <https://aws.amazon.com/blogs/compute/simplifying-developer-experience-with-variables-and-jsonata-in-aws-step-functions/>
