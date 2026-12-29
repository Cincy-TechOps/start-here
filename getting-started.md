# Getting Started

This guide walks you through preparing your development environment to contribute to Cincinnati TechOps.

> [!NOTE]
> We use standard development tools and workflows. No specialized development environment is required.

**Already familiar with Git and GitHub?** If you have Git installed, your identity configured, and GitHub authentication established, skip to [Verify Your Setup](#verify-your-setup).

## Prerequisites

Before getting started, you will need:

- A GitHub account
- Git
- A text editor
- GitHub CLI (recommended)

Windows, macOS, and Linux are all supported. You are welcome to use whichever operating system and development environment you are comfortable with.

## 1. Create a GitHub Account

If you do not already have a GitHub account, create one at [github.com](https://github.com).

To become a member of the [Cincy TechOps GitHub organization](https://github.com/Cincy-TechOps), contact an organization administrator for an invitation.

## 2. Install Your Tools

### Git

Git is the version control system we use to track changes and collaborate on our work.

| Operating System | Installation |
| --- | --- |
| Windows | [Git for Windows](https://git-scm.com/download/win) |
| macOS | [Git for macOS](https://git-scm.com/download/mac) |
| Linux | [Git for Linux](https://git-scm.com/download/linux) |

Once installed, open a terminal and verify your installation:

```bash
git --version
```

Windows users can use Git Bash, which is included with Git for Windows. macOS and Linux users can use their existing terminal.

### Text Editor

We recommend [Visual Studio Code](https://code.visualstudio.com/) because of its built-in Git integration, Markdown support, and cross-platform availability.

However, you are welcome to use any text editor you prefer.

### GitHub CLI

[GitHub CLI](https://cli.github.com/) provides a convenient way to authenticate with GitHub and interact with repositories directly from your terminal.

Follow the [installation instructions](https://github.com/cli/cli#installation) for your operating system.

Verify your installation:

```bash
gh --version
```

## 3. Configure Git

Git associates your contributions with a name and email address. Configure these before making your first contribution.

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Use an email address associated with your GitHub account or your GitHub-provided private email address.

You can find your email settings at [github.com/settings/emails](https://github.com/settings/emails).

Verify your configuration:

```bash
git config --global user.name
git config --global user.email
```

Expected result:

```bash
$ git config --global user.name
Your Name

$ git config --global user.email
your-email@example.com
```

## 4. Authenticate with GitHub

We recommend HTTPS authentication through GitHub CLI. If you already use SSH or another supported authentication method, you may continue using it.

Run the following command:

```bash
gh auth login
```

When prompted:

1. Select **GitHub.com**.
2. Select **HTTPS** as your preferred Git protocol.
3. Allow GitHub CLI to authenticate Git.
4. Select **Login with a web browser**.
5. Follow the authentication instructions.

Verify your authentication:

```bash
gh auth status
```

Expected result:

```bash
$ gh auth status
github.com
  ✓ Logged in to github.com account your-username
  - Active account: true
  - Git operations protocol: https
```

## 5. Clone a Repository

Cloning creates a local copy of a repository on your computer, allowing you to work on its contents. For this example, we will use the `start-here` repository we are in currently.

Navigate to a directory where you would like to store your work. We recommend keeping your Cincy TechOps repositories together in a dedicated directory to make your work easier to organize. Run:

```bash
git clone https://github.com/Cincy-TechOps/start-here.git
```

Enter the repository:

```bash
cd start-here
```

You now have a local copy of this repository.

## Verify Your Setup

Before continuing, confirm that:

- You have a GitHub account.
- Git is installed and accessible from your terminal.
- Your Git name and email address are configured.
- You have a working GitHub authentication method.
- You can successfully clone a repository.
- You have a text editor available.

If you meet these requirements, your development environment is ready.

## Continue Reading

- [Git Guide](git-guide.md) — Learn how we use Git and GitHub to collaborate.
- [Return to Start Here](README.md)

---
<!-- markdownlint-disable MD033 -->
<sub>Property of University of Cincinnati · School of Information Technology</sub>
