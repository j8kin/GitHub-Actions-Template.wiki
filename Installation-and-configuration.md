Just clone repository.
The main files are located in `.github/workflow` folder:
* create-release-from-main.yml
* create-release-pr-into-main.yml

Additional file which depends on project settings:
* package.json - or any other which could contain current release version

# Additional configurations
## Release version file

If project used some other file to locate current version, GitHub-action: `create-release-from-master.yml` need to be updated to use your settings file instead of `package.json`

## Release and working branches
By default release (or golden source) branch which used to create GitHub Release (and which could be used to publish artifacts, for example, in www.npmjs.com) named `main`. If necessary then replace it in both GitHub action *.yaml files.

By default for integration branch used `develop` branch.

## GitHub Label
To separate auto created PRs it is necessary to add label 'release' in GitHub Labels:
* GoTo GitHub Issues
* Click on `Labels`
* Click on `New Label`
* Create new label `release` (Optional: add information that this label is used by GitHub Action PRs)

## GitHub Application
GitHub actions use custom `GitHub` application to create tokens to create PR's from `develop` to `main`

If you already have GitHub application it is Ok to us it but it is preferable to create a new one only for this repository.

GitHub App Repository permissions:
* Contents (Read and write access)
* Pull requests (Read and write access)
* Metadata (Read-only) - this parameter is mandatory for GitHub Apps and will be set automatically and could not be modified

### How to create and setup GitHub Application
* Open your account [Developer Settings](https://github.com/settings/apps) 
* Click on GitHub Apps 
* Click on `New GitHub App` button
* Fill mandatory fields
* Uncheck `Webhook -> Active`
* Select `Repository permissions` as mention above
* Click to create App
* Create private token and add to application
* Create 2 repository Secretes (you may use a different names in this case replace them in *.yaml):
  * GH_APP_ID - place App Id here (To find your App ID:
GitHub → Settings → Developer settings → GitHub Apps → click your app → the App ID is shown at the top of the General page.)
  * GH_APP_PRIVATE_KEY - place what is inside *.pem file which created on `Create private token` step
* Install App on your account

## Ruleset for Repository
It is necessary to add 2 Rulesets: `main` and `develop` (actually names could be different but it is good to have these names since they are straight forward)
* `main` Ruleset
  * Add App created above into `Bypass list`
  * Target branch criteria: `main`
  * Select: `Restrict deletions`
  * Select: `Block force pushes`
* `develop` Ruleset
  * Add App created above into `Bypass list`
  * Target branch criteria: `develop`
  * Select: `Restrict deletions`
  * UNSELECT: `Block force pushes` (otherwise file with release version, for example `project.json` will not be sync between `main` and `develop`
