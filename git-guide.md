# Git Guide

This guide introduces the standard workflow used across our repositories. If you are already familiar with Git, focus on our branching, commit, pull request, and versioning conventions.

If you have not configured your development environment, begin with [Getting Started](getting-started.md).

## Git Fundamentals

Before contributing, familiarize yourself with the following terminology.

| Term | Description |
| --- | --- |
| Repository | A collection of files and their change history. |
| Branch | An independent line of development. |
| Commit | A recorded set of changes. |
| Clone | Create a local copy of a repository. |
| Pull | Retrieve and integrate changes from a remote repository. |
| Push | Upload local commits to a remote repository. |
| Issue | A tracked task, bug, improvement, or discussion within a repository. |
| Pull Request | A proposal to review and merge changes. |
| Tag | A named reference to a specific commit, commonly used for versioning. |
| Release | A published version of a repository associated with a tag. |

## Contribution Workflow

Our standard contribution workflow is:

1. Identify or create an issue.
2. Synchronize your local repository.
3. Create a branch.
4. Make and validate your changes.
5. Commit and push your changes.
6. Open a pull request.
7. Address feedback and merge.

### 1. Identify an Issue

Before beginning work, browse the issues within the relevant repository.

If your proposed work is not already being tracked, create an issue using the appropriate issue template. This helps prevent duplicate efforts and provides context for other contributors.

### 2. Synchronize Your Repository

If you have not already cloned the repository, do so first:

```bash
git clone https://github.com/Cincy-TechOps/REPOSITORY.git
cd REPOSITORY
```

Replace `REPOSITORY` with the name of the repository you intend to work on.

Before starting new work, ensure your local `main` branch is up to date:

```bash
git switch main
git pull origin main
```

### 3. Create a Branch

Branches allow contributors to work independently without interfering with the primary development branch.

Use descriptive branch names that reflect the purpose of your changes.

| Prefix | Purpose | Example |
| --- | --- | --- |
| `feature/` | New functionality or content | `feature/dhcp` |
| `fix/` | Corrections and bug fixes | `fix/incorrect-subnet` |
| `docs/` | Documentation changes | `docs/reset-instructions` |
| `maintenance/` | General maintenance | `maintenance/config-cleanup` |

Create and switch to your branch:

```bash
git checkout -b feature/dhcp-exercise
```

### 4. Make and Validate Changes

Make the necessary changes using your preferred text editor or development environment.

Before committing, review your changes:

```bash
git status
```

Ensure your changes are accurate, appropriately documented, and tested where applicable.

### 5. Commit and Push

Stage the files you intend to commit:

```bash
git add filename.md
```

Create a commit with a concise, descriptive message:

```bash
git commit -m "Add DHCP configuration exercise"
```

Push your branch to GitHub:

```bash
git push -u origin feature/dhcp
```

### 6. Open a Pull Request

Navigate to the repository on GitHub and open a pull request targeting `main`.

Complete the provided pull request template, describe your changes, and reference the associated issue where applicable.

For example, including `Closes #12` in the pull request description will automatically close issue 12 when the pull request is merged into the default branch.

### 7. Review and Merge

Other contributors or maintainers may review your changes and provide feedback.

If changes are requested, update your existing branch, commit the changes, and push again. Your pull request will update automatically.

Once the pull request has been approved and merged, synchronize your local repository:

```bash
git switch main
git pull origin main
```

You can then remove your completed local branch:

```bash
git branch -d feature/dhcp
```

## Versioning and Releases

Lab repositories use a versioning convention based on [Semantic Versioning](https://semver.org/).

Versions follow the format `vMAJOR.MINOR.PATCH`.

| Component | Purpose |
| --- | --- |
| MAJOR | Significant or incompatible changes. |
| MINOR | New, compatible functionality or content. |
| PATCH | Corrections and minor fixes. |

Git tags identify specific versions, while GitHub Releases communicate and distribute published versions.

### Creating a Tag

Authorized maintainers can create an annotated tag after validating the intended release:

```bash
git switch main
git pull origin main
git tag -a v1.0.0 -m "Initial stable release"
git push origin v1.0.0
```

To view existing tags:

```bash
git fetch --tags
git tag --list
```

### Publishing a Release

- Navigate to the Releases section of the repository on GitHub.
- Create a new release using an existing tag, or create a new tag targeting the intended commit.
- Include a brief description of the changes and any relevant operational considerations.
- Published version tags should not be overwritten. If a correction is required, publish a new version.

## Additional Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)
- [GitHub Skills](https://skills.github.com/)

## Continue Reading

- [Lab Development](lab-development.md) — Learn how we develop, validate, and maintain our labs.
- [Return to Start Here](README.md)

---
<!-- markdownlint-disable MD033 -->
<sub>Property of University of Cincinnati · School of Information Technology</sub>
