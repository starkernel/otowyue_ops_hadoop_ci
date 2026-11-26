# HodoopForge CI mirror

This repository is a **sanitized mirror** of
`starkernel/otowyue_ops_hadoop` used by the Qixuan CloudBuild runner.

- Source commit: `314a5bd`
- Excluded: `docs/screenshots/`, PowerPoint decks, `ambari3/ambari-repo/` jars,
  bulk `data/` samples.
- Purpose: run `pytest tests/unit` without cloning the full 167 MB private repo.
- Sync source: `scripts/sync_ci_mirror.sh` in the main repository.

Do not commit credentials, keytabs or cluster data here.
