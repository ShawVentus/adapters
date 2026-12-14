# GameLogicBench paired comparison

The current list has 10 atom, 8 combo and 6 repo tasks, with 507 cells per round per side. Never combine it with the 472-cell historical sample. Keep the original 20+4 comparison as historical evidence only.

## Before starting

1. Use the pinned harness and task sources listed in the README. Place the task checkout at `tasks/` under the original harness and check that Git reports a clean task revision inside the execution host.
2. Record the actual Harbor commit, generator commit, launch scripts and runtime image digest. Build a common runtime with Godot 4.4 and Codex 0.144.1. Verify both binary versions. Use the same preinstalled CLI on both sides.
3. Generate a clean `--split parity` dataset with only the model gateway allowed and the shared runtime image. Check the prompts against the upstream egress-restricted briefs. The original solve network is `geb-egress`. Judges run offline.
4. Use `gpt-5-mini`, high effort, a 400,000 token context window, the Responses API and a 3,600 second solve budget on both sides. Both drivers read prompts via stdin. The original driver uses a gateway environment variable and Harbor uses the OpenAI variable. Harbor selects unified execution explicitly. Archive effective commands and configurations privately and compare them before interpreting the results.
5. The gateway exposes an alias. This does not establish a fixed backend snapshot. Record any provider evidence separately and obtain review of this limitation before claiming ADP-PARITY. Never infer a dated model ID from the alias.

## Check a cohort

Run from the adapter directory with the package installed. The checker is offline. It neither starts a model nor publishes results.

```bash
uv run python -m gamelogicbench.paired inventory "$DATASET"
uv run python -m gamelogicbench.paired begin "$DATASET" --run "$RUN" --stage pilot
```

Create a new private run directory first. Its `config.json` contains exactly these fields:

- `model` and `codex` as above, plus the bare `endpoint_host`.
- `harbor_commit` and `adapter_commit` as 40-character commit hashes.
- `image_digest` as a SHA-256 image ID with the `sha256:` prefix.
- `driver_sha256` as the hex digest of the launcher bundle. Retain the bundle and hashing recipe.

The lock records operator-supplied identifiers and hashes the generated task trees. It cannot independently attest to a provider backend or the running containers. Keep binaries, source revisions and runtime inspection records alongside the run.

Use the task IDs in each stage's `start.json`. Run both sides for the same stage before proceeding. Set the original model registry key and wire ID to `gpt-5-mini`. Use `command=run solution=gpt-5-mini scaffold=codex effort=high sample_num=1` with `result_dir=$RUN/$STAGE/original`. Set the Harbor job directory to `$RUN/$STAGE/harbor` and use one job per task with one sample and no trial retries. Use the pinned configuration in `run_gamelogicbench_parity.yaml` with the matching absolute dataset, task selection, gateway and config paths.

```bash
uv run python -m gamelogicbench.paired check "$DATASET" --run "$RUN" --stage pilot
uv run python validation/check_rollouts.py "$RUN/pilot"
# Repeat begin, run both sides, then check for round-1, round-2 and round-3 in order.
uv run python -m gamelogicbench.paired report "$DATASET" --run "$RUN"
```

The six-task pilot is excluded from the three-round metrics. The checker requires one complete result per side and task. It compares scenario/seed identities, checks the original prompt and task revision, verifies Harbor rewards, rejects stale records and recalculates mean, sample SEM and range overlap. Inspect every exception, timeout and missing result. Preserve failed runs in place. Do not select the best attempt, overwrite a trial, or import an older score. A driver change requires a new cohort.

Keep private logs, prompts, credentials, hidden cases and workspaces out of the public repository. Publish reviewed task-level records, configuration provenance, attempt accounting and Oracle summaries through the parity evidence process. Link the actual evidence PR once it exists. Reported tool costs do not establish the billed gateway amount.

Run the rollout audit on each stage. It checks the recorded CLI, provider, model alias, reasoning effort, working directory and exact user message hashes from both Codex sessions. Differences in any of these fields warrant investigation even when the scores overlap.
