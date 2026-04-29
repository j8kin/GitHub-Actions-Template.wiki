This repository centralizes reusable GitHub Actions workflows designed to automate your development lifecycle and enforce standard branching policies.

**Key Features:**

* **Automated Flow:** Automatically creates or updates a Pull Request from `develop` to `main` on every merge into the `develop` branch.
* **Release Management:** On merge to `main`, the workflow handles **version bumping**, generates a Git tag, and publishes a **GitHub Release** with automated release notes.

Streamline your CI/CD pipeline and keep your branches in sync effortlessly.