Clone this repository to get started.

The main workflow files are located in the `.github/workflows` directory:
* `create-release-from-main.yml`
* `create-release-pr-into-main.yml`

Additional file that may vary per project:
* `package.json` — or any other file that contains the current release version

# Additional Configuration
## Release version file

If your project uses a different file to store the current version, update `create-release-from-main.yml` to reference that file instead of `package.json`.

## Release and working branches

By default, the release branch (used to create GitHub Releases and publish artifacts, e.g. to [npmjs.com](https://www.npmjs.com)) is named `main`. If needed, replace it in both GitHub Actions `*.yml` files.

By default, the integration branch is `develop`.

## GitHub Label

To distinguish auto-created PRs, add a `release` label in GitHub:
* Go to **Issues**
* Click **Labels**
* Click **New Label**
* Create a new label named `release` (optional: add a description noting it is used by GitHub Actions)

## GitHub Application

The workflows use a custom GitHub App to generate tokens for creating PRs from `develop` to `main`.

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
  * `GH_APP_ID` — your App ID (find it at **GitHub → Settings → Developer settings → GitHub Apps → your app → General**)
  * `GH_APP_PRIVATE_KEY` — the contents of the `.pem` file generated in the previous step
* Install the App on your account

## Allow only merge commits
Go to Settings → General → Pull Requests section and:
* ✅ Keep Allow merge commits
* Uncheck Allow squash merging
* Uncheck Allow rebase merging

## Rulesets for the Repository

Add 2 Rulesets — `main` and `develop` (names can differ, but these are clear and conventional):

* **`main` Ruleset**
  * Add the App created above to the **Bypass list**
  * Target branch: `main`
  * ✅ **Restrict deletions**
  * ✅ **Restrict updates**
  * ✅ **Block force pushes**
  * ✅ **Require Pull Request before merging** (nice to have: require 1 approver and approve from owner)
    * ✅ Allowed merge methods: **Merge** (!) Do not allow squash and rebase for `main` branch!
* **`develop` Ruleset**
  * Add the App created above to the **Bypass list**
  * Remove `Repository Admins` from **Bypass list** to avoid `develop` branch auto-delete when merge Release PR(s)
  * Target branch: `develop`
  * ✅ **Restrict deletions**
  * ✅ **Require Pull Request before merging** (nice to have: require 1 approver and approve from owner)
  * **Disable: Restrict updates**
  * ✅ **Block force pushes**
