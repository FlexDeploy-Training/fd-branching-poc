# FlexDeploy branching POC

A proof of concept of a branching model driven by FlexDeploy webhooks.

## Branches

| Branch | Created from | Purpose |
|---|---|---|
| `main` | — | What is in production. Changes only by merge from a release branch. |
| `feat/<PI>-<FRICE>-<ticket>` | `main` | One change. FlexDeploy builds and deploys its package on every push. |
| `release/<yyyy-mm-dd>` | `main` | One bundle, assembled from ready feature branches by pull request. |

## Pull requests

- A push to a feature branch opens, or updates, one **draft** pull request to `main`. Its description is the feature's manifest: the files it adds or changes compared with `main`.
- Opening a pull request from the feature branch to a `release/*` branch closes the draft. Only one pull request per feature branch stays open, and the one to a release branch wins.
- A later push to the feature branch adds a comment to its release pull request listing the files that push changed, and resets the approval.
- `release/*` branches need one approving review; a new push dismisses earlier approvals.

## Layout

One top-level folder per technology, each built by its own FlexDeploy project: `BIP/`, `HCM/`, `OIC/`, `db_HRINTSCHEMA/` and `db_VB/`. A file's project is its top-level folder, however deep the file sits.

`FRICE_manifest/<FRICE>.csv` lists each FRICE's objects (`DIRECT` ones it owns and `SHARED` ones it uses), with their repo paths. The webhook ignores this folder and files at the root: a feature's package holds only the files it adds or changes.

The files are generic samples with placeholder content.
