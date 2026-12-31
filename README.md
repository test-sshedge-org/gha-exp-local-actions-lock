# gha-exp-local-actions-lock

Experiment: how `gh actions-lock` v0.5.1 and **Require lockfile** treat local
composite actions referenced with `$/` and `./`.

| Workflow | Step | Local action's dependencies |
| --- | --- | --- |
| `l1-dollar-remote.yml` | `$/.github/actions/with-remote` | `actions/github-script` |
| `l2-dollar-run.yml` | `$/.github/actions/run-only` | `run:` only |
| `l3-dot-remote.yml` | checkout, then `./.github/actions/with-remote` | `actions/github-script` |
| `l4-dot-run.yml` | checkout, then `./.github/actions/run-only` | `run:` only |
| `c0-unlisted.yml` | `run:` only; deliberately not in the lockfile | control |

Kept as a regression reference.
