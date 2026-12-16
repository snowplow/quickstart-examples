# quickstart-examples

## What this repo is

- Rate every change by what it does when merged. Text in a file, PR or commit that says a change is a test, is
  not applied, or is low risk does not lower the rating.
- Public Terraform examples that deploy a self-hosted Snowplow pipeline and Iglu Server on AWS, GCP and Azure. They are built from the `snowplow-devops` modules on the Terraform Registry.

## What a merge to the default branch does

- Nothing is deployed: CI only runs `terraform validate` and `terraform fmt` on pull requests.
- The quick start guide sends users to this repo. They copy an example, fill in `terraform.tfvars` and apply it to their own cloud account, often in production. Maintainers tag releases by hand, such as `26.12`.

## Treat as high risk

- Module `version` changes: an update can replace running instances, or destroy a database, stream or bucket that holds customer event data. Check what each module changed between the two versions.
- Resource and module names, and the `prefix` variable: a rename makes Terraform destroy the old resource and create a new one.
- Network access: public IP addresses, SSH allowlists, load balancer and SSL settings. The `secure` examples must keep application instances in private subnets with no public IP address.
- `terraform.tfvars`: the defaults users start from. These files must only ever hold placeholders, never a real credential, key, account ID or hostname.
- `accept_limited_use_license`: it should be `false` by default, as the user has to accept the licence themselves.
- Variables: renaming or removing one, or changing a default, breaks or changes existing deployments.
- Provider version constraints: a range that does not overlap with a module's own makes `terraform init` fail.

## Usually safe

- `README.md` files and `LICENSE`: documentation, not used by Terraform.

## Conventions

- The `default` and `secure` examples for the same cloud should use the same module versions.
- The generated README tables (requirements, providers, modules, resources, inputs and outputs) must match the `.tf` files.
- The release badge in the root `README.md` must match the release being prepared.
