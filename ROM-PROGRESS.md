# ROM Progress

## Status
- Created measurement-only GitHub Actions workflow for LineageOS 23.2 (OnePlus 7 Pro / `guacamole`).
- Workflow is committed locally on branch `ci/rom-measure` in `/root/rom-measure`.
- **Not pushed**: `gh` is not authenticated in this environment.

## What was verified (before writing manifest)
All repos/branches were checked with `git ls-remote --heads` and exist:

| Repo | Branch | Result |
|---|---|---|
| `LineageOS/android_device_oneplus_guacamole` | `lineage-23.2` | OK (`4e24f54dba481671e18323b20ade88daa2b09e34`) |
| `LineageOS/android_device_oneplus_sm8150-common` | `lineage-23.2` | OK (`b194543aba563d33221aa4f637708e6908d5a73f`) |
| `LineageOS/android_kernel_oneplus_sm8150` | `lineage-23.2` | OK (`0521dc291cf10bd754fb5ff385e74875c406d577`) |
| `TheMuppets/proprietary_vendor_oneplus_guacamole` | `lineage-23.2` | OK (`d27958b092fe56888dcf17947f223f401678a467`) |
| `TheMuppets/proprietary_vendor_oneplus_sm8150-common` | `lineage-23.2` | OK (`b945224be9a01a5505d97483b64efc2f03a817c6`) |

## Manifest name discrepancy (important)
The task requested `TheMuppets/proprietary_vendor_oneplus_sm8150` (branch `lineage-23.2`), but that repo name does **not** resolve on GitHub.

Verified/used instead (both required for guacamole on sm8150-common):
- `TheMuppets/proprietary_vendor_oneplus_guacamole` (lineage-23.2)
- `TheMuppets/proprietary_vendor_oneplus_sm8150-common` (lineage-23.2)

The workflow manifest uses these two verified repos.

## What was NOT verified
- Actual GitHub Actions run (no push, no auth).
- Actual `repo sync` disk/time results (measurement-only workflow; run it on Actions to collect).
- Whether `android_hardware_oplus` or other dependencies need local-manifest pinning (LineageOS default manifest may already provide them; `repo sync` will reveal).

## Cache decision
- No repo-sync cache step added. A full LineageOS source tree is far larger than GitHub Actions cache limits (10 GB), so caching the synced tree is not useful/practical.

## Manual steps (auth, push, run, watch)

Run these from a machine with access to this repo and GitHub credentials:

```sh
# 1) Authenticate GitHub CLI (pick one)
gh auth login
# or non-interactive: export GH_TOKEN=<your_token_with_repo_workflow_scope>

# 2) Go to the repo
cd /root/rom-measure

# 3) Add your GitHub remote (replace with your repo URL)
git remote add origin <YOUR_GITHUB_REPO_URL>
# if origin already exists: git remote set-url origin <YOUR_GITHUB_REPO_URL>

# 4) Push the measurement branch (does NOT touch main or ci/baseline)
git push -u origin ci/rom-measure

# 5) Trigger the workflow on the pushed branch
gh workflow run rom-measure.yml --ref ci/rom-measure

# 6) Watch the run until completion
gh run watch
# (optional) list runs: gh run list --workflow rom-measure.yml --branch ci/rom-measure
```

## Expected workflow output
- `df -h` before and after cleanup
- AOSP deps + `repo` tool installed
- LineageOS manifest init (`lineage-23.2`, depth=1)
- Repo/branch verification (fails fast if missing)
- `repo sync` timed
- Job summary with `df -h`, source tree `du -sh`, and total sync time
