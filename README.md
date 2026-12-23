# Simple Website CI/CD using GitHub Actions

A classroom project that takes a student portfolio from a local folder to a live GitHub Pages site. The website uses plain HTML, CSS, and JavaScript, so there is no package manager or server to install.

## What you will learn

- Build a responsive, accessible portfolio website.
- Use Git to record and share changes.
- Read a Continuous Integration (CI) workflow that checks and builds each change.
- Publish the successful build with Continuous Delivery (CD) to GitHub Pages.

## Project structure

```text
.
├── .github/workflows/
│   ├── ci.yml          # checks and builds on pushes and pull requests
│   └── deploy.yml      # deploys a successful main-branch build
├── assets/
│   ├── css/styles.css
│   └── js/main.js
├── .nojekyll
├── index.html
└── README.md
```

## Prerequisites

Install [Git](https://git-scm.com/downloads) and create a GitHub account. Use a terminal (PowerShell, Terminal, or Git Bash). No Node.js installation is needed.

## Run the site locally

Open `index.html` in a browser. For a more realistic preview, start a small local server from the project folder with Python:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000`. Press Ctrl+C in the terminal to stop the server. Edit the sample name, biography, skills, projects, and `hello@example.com` address in `index.html` to make the portfolio your own.

## Git: save and share changes

Git is a version control tool: it keeps named snapshots of your files. GitHub hosts a copy online so you can collaborate and run automation.

### 1. Initialize and connect

If you downloaded this repository with Git, it is already initialized. Otherwise, in the project folder:

```bash
git init
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/Ci-cd-pip.git
```

`git init` starts Git tracking in this folder. `git branch -M main` names the current branch `main`. `git remote add origin` records the URL of your GitHub repository as the shortcut `origin`. If the remote already exists, check it with `git remote -v` instead of adding it again.

### 2. Stage and commit a change

```bash
git status
git add index.html
git add .
git commit -m "Personalize portfolio content"
```

`git status` shows changed and staged files. `git add` stages the next snapshot; use a filename to select one file or `.` to stage all changes in the current folder. `git commit` saves staged changes locally with a clear message. A commit does not upload anything by itself.

### 3. Branch, pull, and push

```bash
git branch
git switch -c update/about-section
git add index.html
git commit -m "Improve about section"
git pull --rebase origin main
git push -u origin update/about-section
```

`git branch` lists local branches; the star marks the current one. A branch is an independent line of work. `git switch -c` creates and moves to a branch. `git pull` downloads remote commits and integrates them; `--rebase` keeps this simple sequence linear. `git push` sends local commits to GitHub. `-u` remembers the remote branch so later pushes can use `git push` alone. Open a pull request on GitHub to review the change. After merging, update your local main branch:

```bash
git switch main
git pull origin main
```

## Continuous Integration (CI)

CI means automatically checking code whenever it changes. `.github/workflows/ci.yml` runs on pushes to `main` and pull requests targeting `main`. A green check means all its steps succeeded; a red check means a step failed and needs attention.

The workflow is made of these YAML sections:

- `name`: the readable workflow name shown in GitHub Actions.
- `on`: events that start the workflow. `push` and `pull_request` are limited to `main`.
- `permissions`: grants only read access to repository contents for CI.
- `jobs`: the tasks GitHub runs. This workflow has one job named `validate-and-build`.
- `runs-on`: selects a fresh Ubuntu virtual machine for the job.
- `steps`: ordered actions and shell commands inside that machine.
- `actions/checkout@v4`: downloads the repository files into the machine.
- Required-file and test steps: use shell `test` and `grep` commands to check key files and expected page sections. A nonzero command result fails the job.
- Build step: copies the site into `dist/`, the folder that represents the deployable build, and checks that the output exists.
- Upload-artifact step: saves `dist/` as the `website` artifact so the deploy workflow can use the exact successful build.

This is a static site, so the build is a copy operation. Larger applications may compile or bundle source code here.

## Continuous Delivery (CD) and GitHub Pages

`.github/workflows/deploy.yml` listens for the completed `Website CI` workflow on `main`. Its `if` condition allows deployment only when CI concludes with `success`. It downloads the CI artifact, prepares the Pages service, uploads the built files, and deploys them. `concurrency` prevents overlapping deployments. `pages: write` and `id-token: write` grant the permissions Pages needs to publish.

Enable Pages once in the repository:

1. Push the project to GitHub and open **Settings → Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. Open the **Actions** tab. Wait for `Website CI` to complete successfully; then `Deploy to GitHub Pages` starts.
4. The deploy run shows the live URL in its `github-pages` environment. It will look like `https://YOUR-USERNAME.github.io/Ci-cd-pip/`.

For a new repository, create it on GitHub without adding starter files, then from this folder run:

```bash
git init
git branch -M main
git add .
git commit -m "Create student portfolio and CI/CD pipeline"
git remote add origin https://github.com/YOUR-USERNAME/Ci-cd-pip.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If working in the class repository, use its remote URL instead. The workflow files are included in the first push and start automatically.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| `remote origin already exists` | Run `git remote -v` to inspect it. Correct the URL with `git remote set-url origin URL`. |
| Push rejected because remote has commits | Run `git pull --rebase origin main`, resolve any reported conflicts, then push again. |
| Workflow does not start | Confirm workflow files are under `.github/workflows/` and the push or pull request targets `main`. |
| CI reports a missing file or failed test | Open the failed step in the Actions log. Check spelling, path capitalization, and required section IDs in `index.html`. |
| Deployment does not start | Confirm `Website CI` succeeded on `main`; the deploy workflow intentionally skips failed runs. |
| Pages reports a permissions error | In **Settings → Actions → General**, ensure workflows are allowed. Keep the explicit permissions in `deploy.yml`. |
| Pages URL returns 404 | Select **GitHub Actions** as the Pages source, wait for deployment to finish, and check the URL shown in the deployment environment. |
| Styling or scripts are missing | Check relative paths in `index.html` and filename letter case. GitHub Pages paths are case-sensitive. |

## Practice exercises

1. Replace the sample identity and write an original About section.
2. Add two skills and one project card, then commit the changes.
3. Create a feature branch and open a pull request. Observe CI running before merge.
4. Break a required section ID temporarily and inspect the failing CI log; restore it and push the fix.
5. Add a project link and a small JavaScript interaction, then update the validation checks to cover it.

## Final student assignment

Create a portfolio that represents you. Include at least three real skills and two projects, a working contact method, and clear mobile-friendly layout. Work on a feature branch, make at least three meaningful commits, and open a pull request. Demonstrate a passing CI run, merge the work, confirm the Pages deployment succeeds, and submit the live URL with a short explanation of what CI checks and what CD deploys.

## Accessibility and customization

The page includes semantic sections, a skip link, readable contrast, responsive layouts, and a mobile menu that updates its expanded state. Update the HTML content and CSS colors to personalize it. Keep navigation links and section IDs in sync when renaming sections.
