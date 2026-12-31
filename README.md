# gha-exp-local-actions-lock

Experiment: how `gh actions-lock` v0.5.1 and **Require lockfile** treat local
composite actions referenced with `$/` and `./`. Run on 2026-12-31 with the
lockfile policy active for this repository. Kept as a regression reference.

Local actions:

- `.github/actions/with-remote`: one step, `actions/github-script@3a2844b` (v9.0.0).
- `.github/actions/run-only`: one `run:` step.

| Case | Commit | Workflow entry | `gh actions-lock --no-narrow` | Run |
| --- | --- | --- | --- | --- |
| C0 `run:` only, not in lockfile | `5a37bb0` | absent | not run | 52913643270 `startup_failure` |
| C0 same, now in lockfile | `eb425a6` | `[]` | `[]` | 52913981607 success |
| L1 `$/with-remote` | `5a37bb0` | `github-script` | locks `github-script` under the workflow | 52913662380 success |
| L2 `$/run-only` | `5a37bb0` | `[]` | `[]` | 52913709561 success |
| L3 checkout + `./with-remote` | `5a37bb0` | `checkout` only | error `local action`, writes nothing; `--ignore-local-actions` writes `checkout` only | 52913746308 failure at the local step: `lockfile missing pin for actions/github-script@3a2844b…` |
| L4 checkout + `./run-only` | `5a37bb0` | `checkout` | warning `Cannot follow 1 workspace-local action`, exit 0 | 52913798069 success |
| L1 with its child removed by hand | `7bb9e69` | `[]` | (hand edit) | 52914073779 success, `github-script` ran |
| L5 checkout + `$/with-remote`, child removed by hand | `8c90162` | `checkout` only | would lock both | 52914555069 failure at Set up job: `lockfile missing pin for actions/github-script@3a2844b…` |
| L6 `./` action written by a `run:` step, uses `github-script` | `8c90162` | `[]` | warning `Cannot follow`, writes `[]` | 52914586640 success, `github-script` ran |
| N1 `$/nested-dollar`, which uses `$/with-remote` | `aae58d0` | `github-script` | follows both levels and locks `github-script` | 52917344924 success |
| N2 `$/nested-dot`, which uses `./with-remote` | (local only) | none | error `local action ... (in .github/actions/nested-dot/action.yml)`, writes nothing | not run |
| N3 `$/docker-local` (Dockerfile action) | `aae58d0` | `[]` | `[]` | 52917374615 success |
| N4 `$/node-local` (JavaScript action) | `aae58d0` | `[]` | `[]` | 52917433464 success |

Observed: runs whose workflow entry lists at least one pin log "Using locked
action versions from the workflow's lockfile" and fail on any action missing
from the entry, including children of `$/` and `./` actions. Runs whose entry
is `[]` do not log that line and ran children of local actions that the
entry does not list (L1 at `7bb9e69`, L6).

Generation also fails if the `$/` action files are not on disk: in a
directory holding only the workflow file, `gh actions-lock` reports
`invalid-self-repository-ref` ("can't inspect self repository action").
