# Decisions

- **2026-12-23: The macOS tests no longer run on pushes, pull requests or the weekly run.** GitHub often had no macOS
  runner free, cancelled the job and emailed a failure, and a cancelled run on main also skips the release. The Linux
  tests stay automatic. To run macOS too: Actions → Validate → Run workflow, with "macOS" ticked.
