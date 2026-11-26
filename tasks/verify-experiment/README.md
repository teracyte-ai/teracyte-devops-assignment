# Verify an experiment

**Required task** · [Assignment](../../README.md)

## Goal

One command must prove that a full analysis run wrote correct results. When results are wrong or late, the command must fail visibly.

**Terms.** An *experiment* is one analysis run, identified by its experiment ID. The *model digest* is the SHA-256 hash of the model file's bytes. The inference step records it in every result row as `model_sha256`.

## Deliverables

| What | Where |
|---|---|
| Verifier script | `tests/e2e_verify.py` |
| One command that runs the analysis and then verifies it | Documented in EVIDENCE.md, section "Verify" |
| One passing run and one deliberately failing run | EVIDENCE.md, section "Verify" |

## Requirements

1. The verifier must run as a one-shot Compose service, using the same image, environment variables and data volume as the analysis service. It starts the analysis (`scripts/run_local.py`) as a child process and checks the real PostgreSQL and MongoDB of your Compose setup, not mocks.
2. It must take these inputs as environment variables (command-line flags may be added as well):

   | Input | Variable | Default |
   |---|---|---|
   | Model file | `MODEL_PATH` | The generated mock model (as in the containerize task) |
   | Expected model digest | `EXPECTED_MODEL_SHA256` | The SHA-256 of the model file, computed **before** the analysis starts |
   | Timeout | `E2E_TIMEOUT_SECONDS` | `180` |
   | Experiment ID | `E2E_EXPERIMENT_ID` | A new unique ID for every run, using only letters, digits, `_` and `-` |

3. The expected digest must never be read from the database rows being verified. If `data/manifest.json` does not exist yet, generate the fixtures first with `generate_data()` from `scripts/generate_mock_data.py`, so the mock model exists to hash.
4. If the analysis runs longer than the timeout, stop it and report a timeout failure. Measure and print the elapsed time of the analysis.
5. After the analysis, it must check all of these:
   - PostgreSQL table `image_metrics` has exactly 5 rows for the experiment, with `image_id` values `image-001` … `image-005`.
   - MongoDB document `experiments.experiments` with `_id = <experiment ID>` has `status = "COMPLETED"` and `result_count = 5`.
   - Every row's `model_sha256` equals the expected digest.
   - The analysis exited with code 0 within the timeout.
6. It must print `PASS` or `FAIL`, the experiment ID, the elapsed seconds, the expected digest and a list of every check that failed.
7. Exit code: `0` only when every check passes, nonzero otherwise.

## Done when

- [ ] The documented command prints `PASS` and exits 0 on a fresh stack (after `docker compose down -v`).
- [ ] With `EXPECTED_MODEL_SHA256` set to a wrong value (for example 64 zeros), it prints `FAIL`, names the digest check, and exits nonzero.

## Evidence to include in EVIDENCE.md

- The command and the full output of one passing run, including elapsed seconds.
- The command and output of the wrong-digest run, with its exit code.

## Not required

- Checking metric values (`foreground_fraction`, `mean_intensity`).
- Cleaning up data from earlier runs of the same experiment ID; the default unique ID avoids it.
- Chaos testing, database corruption or Kubernetes.

## Hints (not graded)

- The [CI workflows](../ci-workflows/README.md) task runs this same command in CI. Make it work non-interactively from a clean checkout.
- `subprocess.run(..., timeout=...)` and `time.monotonic()` cover requirement 4. Killing the whole process group on timeout, not just the direct child, counts as good practice in review.
