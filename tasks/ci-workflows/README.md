# Add CI workflows for both teams

**Required task** · [Assignment](../../README.md)

## Goal

Two teams change this repository: **Dev** changes the API, worker, analysis steps and infrastructure, and **Data/ML** changes the training code in `examples/model_lifecycle/`. Each team needs its own GitHub Actions workflow. It must run automatically on the right changes, check what that team owns, and fail loudly when something is wrong.

## Deliverables

| What | Where |
|---|---|
| Dev workflow | `.github/workflows/ci-core-dev.yml` |
| Data/ML workflow | `.github/workflows/ci-data-ml.yml` |
| Run links or output | EVIDENCE.md, section "CI" |

## Requirements

### Both workflows
1. Each must run on `pull_request`, and on `push` to the `main` branch, **only** when a file in its path list (below) changes.
2. Steps that also exist locally (tests, Compose, the verifier, Terraform) must use the same commands you documented for local use.
3. Each must declare `permissions: contents: read` and use no cloud credentials or secrets.

### `ci-core-dev.yml`: Dev
4. **Triggers on changes to:** `services/**`, `pipelines/**`, `scripts/**`, `tests/**`, `infra/**`, your Dockerfile(s), `compose*.yaml`, `**/requirements*.txt` and `.github/workflows/ci-core-dev.yml`.
5. **Must contain these three jobs:**

   | Job | What it runs | Passes when |
   |---|---|---|
   | `unit` | `python -m pytest -q` | All tests pass |
   | `e2e` | Build and start the stack with Compose, then run your [verify command](../verify-experiment/README.md) | The verifier prints `PASS` and exits 0 |
   | `terraform` | In `infra/`: `terraform fmt -check -recursive`, `terraform init -backend=false`, `terraform validate` | All three exit 0 |

6. The `e2e` job must upload the Compose logs as a workflow artifact **even when the job fails**.

### `ci-data-ml.yml`: Data/ML
7. **Triggers on changes to:** `examples/model_lifecycle/**`, `tests/test_model_lifecycle.py`, `**/requirements*.txt` and `.github/workflows/ci-data-ml.yml`. It must also be startable by hand (`workflow_dispatch`).
8. **Must run these steps in this order:**
   1. Install the Python dependencies from `requirements-local.txt`.
   2. Run `python -m pytest -q tests/test_model_lifecycle.py`.
   3. Train: `python -m examples.model_lifecycle.train --output-dir candidate`. This writes `candidate/model.json` and `candidate/evaluation.json`.
   4. **Evaluation gate:** fail the job if, in `candidate/evaluation.json`, `test_mse` is greater than `0.001`, or `test_mse` is not lower than `baseline_test_mse`.
   5. Write the SHA-256 digest of `candidate/model.json` to `candidate/model.json.sha256`.
   6. Upload `candidate/` as a workflow artifact named `model-candidate-<commit SHA>`.
9. It must **not** build Docker images, start the Compose stack, or change which model production analysis uses.

## Done when

- [ ] Changing a file in `services/` (other than a requirements file) runs only `ci-core-dev`, and all three of its jobs pass.
- [ ] Changing a file in `examples/model_lifecycle/` runs only `ci-data-ml`, it passes, and the `model-candidate-<SHA>` artifact contains `model.json`, `evaluation.json` and `model.json.sha256`.
- [ ] The gate command, run locally with the threshold lowered from `0.001` to `0.0001`, fails (the supplied model's `test_mse` is about `0.00011`).

## Evidence to include in EVIDENCE.md

- Links to one passing run of each workflow, from a fork or your own copy of the repository.
- The gate and digest commands from requirement 8, written so they run locally, and the output of the gate failing at `0.0001`.
- **If you cannot run GitHub Actions:** say why, and paste the same commands run locally with their output.

## Not required

- Linting or validating the monitoring configuration in CI.
- Deploying anything, pushing images to a registry, or publishing/promoting models (that is the [model handoff bonus](../model-handoff/README.md)).
- Branch protection rules, caching or matrix builds.

## Hints (not graded)

- `if: always()` on the upload step covers requirement 6.
- A command piped into another (`cmd | tee log`) hides failures unless the step uses `shell: bash`, which sets `pipefail`.
- A command-line JSON tool is enough for the evaluation gate; no extra Python is needed.
