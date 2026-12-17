## [0.3.1] - 2026-12-17

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.3.0
- Bump controller image to v0.7.5
- Bump version annotations to current releases

### 💼 Other

- Merge release/v0.3.1 into main
## [0.3.0] - 2026-12-10

### 🐛 Bug Fixes

- Repair corrupted environments_manager_role_binding.yaml (duplicate resources without separator)

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.2.9
- *(ci)* Bump actions/attest-build-provenance from 3 to 4
- Sync RBAC, samples, and config from controller v0.6.9
- Update manager kustomization
- Final manager kustomization update
- Update network policy for metrics traffic
- *(release)* Update changelog for v0.3.0 (#93)

### 💼 Other

- Merge release/v0.3.0 into main
## [0.2.9] - 2026-12-08

### 🐛 Bug Fixes

- Add subresources.status to all CRDs for proper status updates

### ⚙️ Miscellaneous Tasks

- Update release.yml with SLSA attestation and Sigstore signing
- Sync develop with main after release/v0.2.8
- *(release)* Update changelog for v0.2.9 (#90)

### 💼 Other

- Merge release/v0.2.9 into main
## [0.2.8] - 2026-12-06

### 🐛 Bug Fixes

- Add subresources.status to all CRDs for proper status updates
- Add subresources.status to all CRDs for proper status updates

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.2.7
- *(release)* Update changelog for v0.2.8 (#82)

### 💼 Other

- Merge release/v0.2.8 into main
## [0.2.7] - 2026-12-01

### 🚀 Features

- *(rbac)* Bind the per-controller manager roles

### 🐛 Bug Fixes

- *(manager)* Writable /tmp emptyDir + HOME=/tmp for the Deployment GitOps phase

### 📚 Documentation

- Standardize workflow header comments

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.2.6
- *(finalize)* Continue when the release pull request is already merged
- Run the releaser in the release workflows
- Sync develop with main
- *(developer)* Run the developer bot at v0.0.8
- Switch self-hosted runners to GitHub-hosted ubuntu-latest
- Install cosign/ko/crane/syft/buf on hosted runners
- *(ci)* Bump blanketops/environments-bots from 0.0.2 to 0.0.3
- *(sync)* CRDs from environments-api main
- *(ci)* Bump blanketops/environments-bots from 0.0.3 to 0.1.1
- *(sync)* RBAC from environments-controller v0.6.8
- *(dist)* Regenerate install.yaml
- *(sync)* CRDs from environments-api v0.4.5
- *(sync)* Refresh CRDs (printer columns + status subresource), pin controller v0.6.9
- Switch personal account ntlaletsi70 -> blanketops org
- *(release)* Update changelog for v0.2.7 (#78)

### ◀️ Revert

- Restore self-hosted runners (billing blocks hosted runners)
## [0.2.6] - 2026-10-21

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.2.5
- *(manager)* Pin controller v0.6.5 and update the version labels
- *(release)* Update changelog for v0.2.6 (#56)

### 💼 Other

- Merge release/v0.2.6 into main
## [0.2.5] - 2026-10-21

### 🚀 Features

- *(rbac)* Add the role a Package's service account deploys with

### 🐛 Bug Fixes

- Close the release.yml changelog race
- *(rbac)* Sync manager role for the GitHubEvent provider
- *(manager)* Select the controller Deployment on stable labels only
- Use the verbatim Apache-2.0 license text

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.2.4
- *(release)* Update changelog for v0.2.4
- Sync develop with main after release/v0.2.4 changelog
- *(ci)* Bump actions/upload-artifact from 4 to 7
- *(release)* Make the workflows' commits verified
- Run every job on the self-hosted runners
- *(manager)* Pin controller v0.6.2
- Do not fail a job when the artifact upload is refused
- Turn off setup-go's cache on the self-hosted runners
- *(dependabot)* Open dependency PRs against main
- Sync develop with main
- Land bot writes to main through pull requests
- Sync develop with main
- *(release)* Update changelog for v0.2.5 (#52)

### 💼 Other

- Merge release/v0.2.5 into main
## [0.2.4] - 2026-08-23

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.2.3
- Sync develop with main after release/v0.2.3
- Bump sibling version labels to latest releases

### 💼 Other

- Merge release/v0.2.4 into main
## [0.2.3] - 2026-08-21

### 🐛 Bug Fixes

- *(templates)* Move issue templates to the path GitHub actually reads

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.2.2
- *(ci)* Bump actions/checkout from 4 to 7
- *(ci)* Bump actions/setup-go from 5 to 7
- *(ci)* Bump softprops/action-gh-release from 2 to 3
- *(ci)* Bump actions/create-github-app-token from 1 to 3
- *(ci)* Bump azure/setup-kubectl from 4 to 5
- Bring issue/PR template fixes into main
- Bump sibling version labels to latest releases

### 💼 Other

- Merge release/v0.2.3 into main
## [0.2.2] - 2026-08-20

### 📚 Documentation

- Fix wrong repo names and a broken trailing fence in README

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.2.1
## [0.2.1] - 2026-08-20

### 🐛 Bug Fixes

- Reconcile CRD samples with real proto contracts

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.1.10
- *(release)* Update changelog for v0.2.0
- Sync develop with main after release/v0.2.0
- Add dependabot.yml (github-actions only)
- Bring dependabot.yml into main (Dependabot reads config from default branch)
## [0.2.0] - 2026-08-19

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.1.9
- Sync develop with main after release/v0.1.9
- Bump component version annotations to latest releases

### 💼 Other

- Merge release/v0.1.10 into main
## [0.1.9] - 2026-07-20

### 🐛 Bug Fixes

- Restore serviceaccounts/events.k8s.io RBAC rules

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.1.8
- Sync develop with main after release/v0.1.8

### 💼 Other

- Merge release/v0.1.9 into main
## [0.1.8] - 2026-07-20

### 🐛 Bug Fixes

- Normalize version labels and restore RBAC rule fix

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.1.6
- Sync develop with main after release/v0.1.6

### 💼 Other

- Merge release/v0.1.8 into main
## [0.1.6] - 2026-07-19

### ⚙️ Miscellaneous Tasks

- Switch release workflows from PAT to GitHub App auth
- Bump manifest versions and move image to blanketops registry
- Sync develop with main after release/v0.1.5

### 💼 Other

- Merge release/v0.1.6 into main
## [0.1.5] - 2026-07-05

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.1.4
- Sync develop with main after release/v0.1.4
## [0.1.4] - 2026-07-05

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.1.3
- Sync develop with main after release/v0.1.3
- *(release)* Update changelog for v0.1.4
- *(release)* Update changelog for v0.1.4
- Sync develop with main after release/v0.1.4

### 💼 Other

- *(workflows)* Release workflow in release
- Merge release/v0.1.4 into main
- *(release)* Update
## [0.1.3] - 2026-04-27

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.1.2
- Sync develop with main after release/v0.1.2

### 💼 Other

- *(workflows)* Release workflow redo completeley
- Merge release/v0.1.3 into main
## [0.1.2] - 2026-04-27

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.1.1

### 💼 Other

- *(workflows)* Release workflow blocked
- Merge release/v0.1.2 into main
## [0.1.1] - 2026-04-27

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.1.0

### 💼 Other

- *(workflows)* Artifacts download in release
- Merge release/v0.1.1 into main
## [0.1.0] - 2026-04-27

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.0.9
- *(release)* Update changelog for v0.0.9

### 💼 Other

- *(workflows)* Artifacts location mess sort out?
- Merge release/v0.1.0 into main
## [0.0.9] - 2026-04-27

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.0.8
- *(release)* Update changelog for v0.0.8

### 💼 Other

- *(workflows)* Artifacts location mess sort out?
- *(workflows)* Artifacts location mess sort out?
- Merge release/v0.0.9 into main
## [0.0.8] - 2026-04-27

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.0.7
- Sync develop with main after release/v0.0.7

### 💼 Other

- *(workflow)* On develop to fail fast please
- *(workflow)* On develop to fail fast please
- *(workflows)* Add release notes installer
- *(workflows)* Add release to make workflow
- Merge release/v0.0.8 into main
## [0.0.7] - 2026-04-27

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.0.6
- *(release)* Update changelog for v0.0.6

### 💼 Other

- Merge release/v0.0.7 into main
## [0.0.6] - 2026-04-27

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.0.5
- *(release)* Update changelog for v0.0.5

### 💼 Other

- *(make)* Fix install deps required init
- Merge release/v0.0.6 into main
## [0.0.5] - 2026-04-27

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.0.4
- *(release)* Update changelog for v0.0.4

### 💼 Other

- *(kustomization)* Fix crds resource location
- Merge release/v0.0.5 into main
## [0.0.4] - 2026-04-27

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.0.3

### 💼 Other

- Merge release/v0.0.4 into main
## [0.0.3] - 2026-04-27

### 💼 Other

- *(workflows)* Align in dir
## [0.0.2] - 2026-04-27

### 🚀 Features

- Add GitHub Actions CI workflow and update RBAC roles for v0.0.1
