# Implement storage with Terraform

**Required task — configuration and validation only** · [Assignment](../../README.md)

## Goal

Define the system's object storage as reviewable infrastructure code, with retention rules that keep storage costs down. You do not need a cloud account: the configuration is validated, not deployed.

## Deliverables

| What | Where |
|---|---|
| Terraform configuration | `infra/*.tf` |
| Provider lock file | `infra/.terraform.lock.hcl` (committed) |
| Example inputs, without credentials | `infra/terraform.tfvars.example` |
| Validation output and the notes below | EVIDENCE.md, section "Terraform"; notes may go in ARCHITECTURE_AND_DECISIONS.md |

## Requirements

1. Use one cloud provider of your choice (Azure, AWS or GCP).
2. Define private object storage with three separate locations: **raw images**, **masks** and **model artifacts**. They can be separate containers/buckets, or prefixes in one, your choice.
3. Public/anonymous access must be disabled.
4. Implement exactly this retention policy:

   | Location | Rule |
   |---|---|
   | Raw images | Standard (hot) tier for the first 7 days; move to the provider's cool/infrequent-access tier on day 7; delete on day 30 |
   | Masks | Stay in the standard tier; delete on day 30 |
   | Model artifacts | No expiry and no tier change |

   If your provider does not allow a move to its cool tier on day 7, use the closest allowed tier or day, and say so in your notes.

5. A name prefix and the region must be input variables with no default; set them in `terraform.tfvars.example`.
6. Output the storage account or bucket name(s).
7. Declare a `required_version` for Terraform and a version constraint for the provider. Commit `.terraform.lock.hcl`.
8. Configure no backend (local state only), and keep `*.tfstate`, `.terraform/` and saved plans out of Git.
9. Write short notes (at most 5 lines in total) covering:
   - how credentials would be supplied in production, with none in code
   - where shared state would live and how it would be locked

## Done when

From `infra/`, these three commands exit 0:

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

- [ ] The retention rules match the table in requirement 4, including no rule on model artifacts.
- [ ] `git ls-files infra` shows the lock file and no state files or `.terraform/` directory.

## Evidence to include in EVIDENCE.md

- The three commands and their output.

## Not required

- Running `terraform plan` or `apply`, or having a cloud account.
- Networks, Kubernetes clusters, databases or a remote-state backend.

## Hints (not graded)

- `terraform init` downloads the provider and needs internet access. If it is blocked, say so instead of claiming validation passed.
- Making the retention days variables, and outputting each location's URL, count as good practice in review.
