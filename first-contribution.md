# First Contribution

Our example is a small documentation improvement to the Git Guide. The same workflow applies to lab development, bug fixes, infrastructure improvements, and other contributions.

Before beginning, ensure you have completed [Getting Started](getting-started.md). Refer to the [Git Guide](git-guide.md) whenever you need additional information about a Git operation.

## 1. Create an Issue

Navigate to the repository you intend to contribute to and select the **Issues** tab. Before creating an issue, check whether the work is already being tracked. Select **New issue** and choose the template that best describes your proposed work.

![Available issue templates](./media/first-contribution/select-issue-template.png)

Complete the relevant fields with enough information for another contributor to understand the proposed change and why it is needed.

![Completed issue form part one](./media/first-contribution/issue01.png)

![Completed issue form part two](./media/first-contribution/issue02.png)

Once the issue has been created, assign yourself if you intend to work on it.

![Published and assigned issue](./media/first-contribution/published-issue.png)

Each issue receives a unique number within its repository. In this example, our issue is `#1`.

## 2. Synchronize Your Repository

Open a terminal and navigate to your local repository.

If you have not already cloned it, run:

```bash
git clone https://github.com/Cincy-TechOps/start-here.git
cd start-here
```

Ensure your local `main` branch is up to date before beginning work:

```bash
git switch main
git pull origin main
git status
```

Your working tree should be clean before starting a new contribution.

## 3. Create a Branch

Create a descriptive branch for your proposed changes:

```bash
git checkout -b docs/add-issue-definition
```

Verify that you are working on the correct branch:

```bash
git branch
```

## 4. Make Your Changes

Open the relevant files in your preferred text editor.

For this contribution, we are adding a definition to the Git fundamentals table in `git-guide.md`.

```markdown
| Issue | A tracked task, bug, improvement, or discussion within a repository. |
```

After making your changes, review them:

```bash
git status
```

Verify that your changes address the issue and do not include unrelated modifications.

## 5. Commit and Push

Stage the modified file:

```bash
git add git-guide.md
```

Create a descriptive commit:

```bash
git commit -m "docs(git-guide): add issue definition to Git fundamentals"
```

Push your branch to GitHub:

```bash
git push -u origin docs/add-issue-definition
```

Your changes are now available on GitHub, but have not yet been merged into `main`.

## 6. Open a Pull Request

Return to the repository on GitHub.

After pushing a new branch, GitHub may display a **Compare & pull request** button.

![Compare and pull request](./media/first-contribution/compare-pr.png)

Select this button to begin creating a pull request. Verify that the base branch is `main` and the compare branch is your development branch. Complete the pull request template, describing what changed, why the change is needed, and how it was validated.

Reference the associated issue using a closing keyword:

```text
fixes #1
```

This allows GitHub to automatically close the issue when the pull request is merged into the default branch.

![Completed pull request form](./media/first-contribution/create-pr.png)

Select **Create pull request**.

![Published pull request](./media/first-contribution/published-pr.png)

Your proposed changes are now available for review.

## 7. Merge the Pull Request

Once the changes have been reviewed and are ready to integrate, an authorized contributor or maintainer can merge the pull request.

Return to the **Overview** tab and select the appropriate merge option.

![Confirming the merge](./media/first-contribution/confirm-merge.png)

Confirm the merge.

![Successfully merged pull request](./media/first-contribution/merged-pr.png)

The changes are now integrated into `main`. The remote development branch can be deleted once it is no longer needed.

## 9. Verify Issue Closure

Return to the original issue and verify that it has been closed.

![Automatically closed issue](./media/first-contribution/closed-issue.png)

Because the pull request referenced the issue using a closing keyword, GitHub automatically closed it when the changes were merged. This maintains a traceable relationship between the original task and its implementation.

## 10. Clean Up Your Local Repository

Return to your terminal and synchronize your local repository:

```bash
git switch main
git pull origin main
```

Delete your completed local development branch:

```bash
git branch -d docs/add-issue-definition
```

If Git reports that the branch is not fully merged following a squash merge, verify that your changes are present on `main` before deleting the branch using `git branch -D`.

Your local repository is now ready for your next contribution.

## What's Next?

You have completed the full contribution workflow used by Cincinnati TechOps.

Not every contribution needs to involve complex technical work. Documentation improvements, bug reports, testing, and feedback are all valuable ways to contribute.

Explore our [repositories](https://github.com/orgs/Cincy-TechOps/repositories), browse existing issues, and find something that interests you.

If you are unsure where to begin, ask for guidance.

[Return to Start Here](README.md)

---
<!-- markdownlint-disable MD033 -->
<sub>Property of University of Cincinnati · School of Information Technology</sub>
