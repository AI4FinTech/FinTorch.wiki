## Overview

This document outlines the deployment flow of the FinTorch Python package to PyPI and TestPyPI using GitHub Actions within our repository. The deployment process is triggered by specific events and involves building the package, publishing it to PyPI or TestPyPI, signing the package with Sigstore, and creating a GitHub Release.

## Deployment Triggers

- **Main Branch Pushes**: Initiates the build process for every push to the `main` branch.
- **Tag Pushes**: Triggers the publishing of the package to PyPI, assuming the push is a tag reference.

## Jobs and Steps

### 1. Build Distribution

- **Environment**: Ubuntu-latest
- **Key Actions**:
  - Checks out the repository code.
  - Sets up the required Python version (3.x).
  - Installs the `build` module.
  - Builds both a binary wheel and a source tarball of the package.
  - Stores the distribution packages as artifacts.

### 2. Publish to PyPI

- **Condition**: Only on tag pushes to ensure releases are versioned.
- **Environment**: Specified PyPI project environment.
- **Key Actions**:
  - Downloads the built distribution packages.
  - Publishes the packages to PyPI using a token for authentication.

### 3. GitHub Release

- **Dependencies**: Must occur after successful publication to PyPI.
- **Key Actions**:
  - Downloads the built distribution packages.
  - Signs the distributions with Sigstore.
  - Creates a GitHub Release for the tag, including the signed packages and metadata.
  - Uploads artifact signatures and certificates to the GitHub Release.

### 4. Publish to TestPyPI

- **Environment**: Specified TestPyPI project environment.
- **Key Actions**:
  - Downloads the built distribution packages.
  - Publishes the packages to TestPyPI, useful for testing and verification before the final PyPI release.

## Security and Permissions

- **ID Token**: Mandatory for trusted publishing to PyPI and TestPyPI.
- **GitHub Token**: Required for creating GitHub Releases and uploading signed packages.

## Conclusion

This deployment flow ensures a seamless and secure release process for Python packages, incorporating best practices in build automation, package signing, and release management. By leveraging GitHub Actions, we maintain high standards of code quality and distribution integrity.

# References
- https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/