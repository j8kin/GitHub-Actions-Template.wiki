Clone this repository to get started.

The main workflow files are located in the `.github/workflows` directory:

| File                    | Purpose                                                                                             |
|-------------------------|-----------------------------------------------------------------------------------------------------|
| `create-release-pr.yml` | Creates a release PR (develop → main) after each merge into the working branch                      |
| `create-release.yml`    | On release PR merge: bumps version file, creates git tag, publishes GitHub Release                  |
| `bump-rc-version.yml`   | Creates RC tags (e.g. `1.2.0-rc1`) on merges to the working branch and on version selection changes |
| `retarget-pr.yml`       | Auto-retargets feature PRs accidentally opened against `main` to the working branch                 |
| `pr-radiobutton.yml`    | Enforces mutually exclusive version checkboxes in release PRs                                       |

Additional file that may vary per project:

* `package.json` — or any other file that contains the current release version (JSON, XML, and YAML are supported)

## Release Flow Overview

```
feature branch
    │
    ▼  PR → develop
develop ──── (merge) ──► bump-rc-version creates rc tag (e.g. v1.2.0-rc1)
                    └──► create-release-pr opens release PR (develop → main)
                              │
                              ▼  developer selects patch / minor / major
                         bump-rc-version creates new rc tag for selected version
                              │
                              ▼  PR → main (merge)
                         create-release bumps version file, creates vX.Y.Z tag,
                         publishes GitHub Release
```

Feature PRs accidentally opened against `main` are automatically retargeted to the working branch by `retarget-pr.yml`.

```mermaid
gitGraph LR:
   commit id: " "
   commit id: "  "
   branch develop
   checkout develop
   commit id: "   "
   branch feature/my-feature
   checkout feature/my-feature
   commit id: "New Feature Work"
   checkout develop
   commit id: "    "
   checkout main
   merge develop id: "old release PR merged" tag: "v1.1.3"
   checkout develop
   branch bugfix/my-fix
   checkout bugfix/my-fix
   commit id: "bug fix work"
   checkout develop
   merge bugfix/my-fix id: "BugFix PR merged" tag: "v1.1.4-rc1"
   checkout main
   merge develop id: "prev release PR" tag: "v1.1.4"
   checkout develop
   merge feature/my-feature id: "New Feature PR merged" tag: "v1.2.0-rc2"
   checkout main
   merge develop id: "release PR merged" tag: "v1.2.0"
```

# Additional Configuration

## Release version file

If your project uses a file to store the current version and you want to update it as part of release creation, go to *
*Settings → Secrets and Variables → Actions → Repository variables** and add:

* `VERSION_FILE` (mandatory): path to the file where the project version is stored (e.g. `package.json`)
* `VERSION_FIELD` (optional): name of the field where the version is stored; defaults to `version`

Supported file formats: **JSON**, **XML**, **YAML**.

**Attention** Do not change the version manually in the project file in any branch!

## Release and working branches

Go to **Settings → Secrets and Variables → Actions → Repository variables** and add:

* `WORKING_BRANCH` = your working branch name (e.g. `develop`)
* `RELEASE_BRANCH` = your release branch name (e.g. `main`)

If neither variable is set, all workflows fall back to `develop` as **WORKING_BRANCH** and `main` as **RELEASE_BRANCH**.

**RELEASE_BRANCH** is used as the golden source to create release tags and GitHub Releases.
The workflow `create-release.yml` can be extended to add a deployment or publish step (e.g. deploy to production or
publish to npmjs.com).

## GitHub Label

To distinguish auto-created PRs, add a `release` label in GitHub:
Go to **Issues → Labels → New Label**

* Create a new label named `release` (optional: add a description noting it is used by GitHub Actions)

## GitHub Application

The workflows use a custom GitHub App to generate tokens for creating PRs and pushing tags.

If you already have a GitHub App you can reuse it, but it is recommended to create a dedicated one for this repository.

Required repository permissions:

* **Contents** — Read and write
* **Pull requests** — Read and write
* **Metadata** — Read-only (mandatory for GitHub Apps; set automatically and cannot be changed)

### How to create and set up a GitHub App

* Open your account [Developer Settings](https://github.com/settings/apps)
* Click **GitHub Apps**
* Click **New GitHub App**
* Fill in the mandatory fields
* Uncheck **Webhook → Active**
* Set the repository permissions as listed above
* Click **Create GitHub App**
* Generate a private key and save the `.pem` file
* Create 2 repository Secrets (you may use different names — if so, update them in the `*.yml` files accordingly):
    * `GH_APP_ID` — your App ID (find it at **GitHub → Settings → Developer settings → GitHub Apps → your app → General
      **)
    * `GH_APP_PRIVATE_KEY` — the contents of the `.pem` file generated in the previous step
* Install the App on your repository

## Rulesets for the Repository

Add 2 Rulesets — `main` and `develop` (names can differ, but these are clear and conventional):

* **`main` Ruleset**
    * Add the App created above to the **Bypass list**
    * Target branch: `main`
    * ✅ **Restrict deletions**
    * ✅ **Restrict updates**
    * ✅ **Block force pushes**
    * ✅ **Require Pull Request before merging** (nice to have: require 1 approver and approve from owner)
        * ✅ Allowed merge methods: **Merge** (!) Do not allow **squash** and **rebase** for `main` branch!
* **`develop` Ruleset**
    * Add the App created above to the **Bypass list**
    * Remove `Repository Admins` from **Bypass list** to avoid `develop` branch auto-deletion when release PR(s) are
      merged
    * Target branch: `develop`
    * ✅ **Restrict deletions**
    * ✅ **Require Pull Request before merging** (nice to have: require 1 approver and approve from owner)
    * **Disable: Restrict updates**
    * ✅ **Block force pushes**
