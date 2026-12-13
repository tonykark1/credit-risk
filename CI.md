# Automated validation

`.github/workflows/validate.yml` runs on pushes, pull requests, and manual dispatch. It sets up the current release of R and Python 3.12, ensures `rpart` is available, and executes `python ci/run_checks.py`. The job has read-only repository permissions and a 15-minute timeout. It does not publish or commit generated files.

The runner copies only scripts, raw data, and SQL into a fresh temporary folder. Bundled results cannot satisfy checks. It executes every R module and the SQL controls, verifies SQL status and fault-injection outcomes, counts robustness results, and confirms all five chart files were generated. Nonzero script exits and failed assertions fail the job. Generated results and logs are retained as a `validation-evidence` artifact for 14 days.

## GitHub status

The badge at the top of the README reports the result of the most recent workflow run. No secrets are required. A local pass of the runner is not evidence of a GitHub-hosted pass, and the reverse also holds.

## Local equivalent

```bash
python ci/run_checks.py
```

If Rscript is not on PATH, pass `--rscript` with its full executable path. Logs and fresh outputs appear in `ci-results/`, which is excluded from Git. The job uses release R and the available `rpart` version. This checks current compatibility, not bit-for-bit environment locking. Run-specific versions are recorded in the generated `sessionInfo.txt` and SQL execution metadata.

Action references: [R setup](https://github.com/r-lib/actions), [Python setup](https://github.com/actions/setup-python).
