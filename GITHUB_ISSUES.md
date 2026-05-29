# GitHub Issue Drafts — Laurent's Git & GitHub Minicourse

These issue drafts map the minicourse to the main Git/GitHub workflows. They are written so Laurent can practice GitHub like a real project while learning.

> Note: In this environment I cannot create live GitHub issues yet because the local repository has no configured GitHub remote and the shell/GitHub CLI is unavailable. Copy these drafts into your existing GitHub repository, or configure/provide the repository later so they can be created there.

Recommended labels:

- `course`
- `beginner`
- `git`
- `github`
- `setup`
- `workflow`
- `practice`
- `pull-request`
- `review`
- `conflict`

---

## Issue 1 — Set up Windows, VS Code, Git, Python, and GitHub

**Labels:** `course`, `beginner`, `setup`

### Goal

Prepare the tools needed for the minicourse.

### Background

Before using GitHub like a developer, Laurent needs a working local environment: VS Code, Git, Python, and a GitHub account.

### Tasks

- [ ] Install VS Code
- [ ] Install Git for Windows
- [ ] Install Python
- [ ] Create or confirm access to a GitHub account
- [ ] Open the VS Code integrated terminal
- [ ] Run `git --version`
- [ ] Run `python --version`

### Done when

- Git and Python versions appear in the VS Code terminal.
- Laurent can explain that the terminal runs commands inside the current folder.

---

## Issue 2 — Learn the minimum terminal basics for Git work

**Labels:** `course`, `beginner`, `workflow`

### Goal

Learn only the terminal skills needed to follow Git commands safely.

### Tasks

- [ ] Use `pwd` to see the current folder
- [ ] Use `ls` to list files
- [ ] Use `cd` to move between folders
- [ ] Use `mkdir` to create a practice folder
- [ ] Open the practice folder in VS Code

### Done when

- Laurent can tell which folder the terminal is currently using.
- Laurent understands that Git commands affect the current project folder.

---

## Issue 3 — Create the first local Git repository

**Labels:** `course`, `beginner`, `git`

### Goal

Create a local repository and understand what Git tracks.

### Tasks

- [ ] Create a new project folder
- [ ] Run `git init`
- [ ] Create a small `README.md`
- [ ] Run `git status`
- [ ] Notice that Git sees the new file

### Done when

- Laurent can explain that a Git repository is a project folder whose history Git can track.

---

## Issue 4 — Make the first commit

**Labels:** `course`, `beginner`, `git`

### Goal

Save the first checkpoint in the project history.

### Tasks

- [ ] Run `git status`
- [ ] Stage the README with `git add README.md`
- [ ] Commit it with `git commit -m "Add project README"`
- [ ] View history with `git log --oneline`

### Done when

- Laurent can explain the difference between changed, staged, and committed files.

---

## Issue 5 — Create the tiny Python task tracker

**Labels:** `course`, `beginner`, `practice`

### Goal

Add a very small Python project so Git practice feels like real developer work.

### Tasks

- [ ] Create `tasks.py`
- [ ] Add this tiny starter code:

```python
print("Task tracker")
```

- [ ] Run `python tasks.py`
- [ ] Stage and commit the file

### Done when

- Laurent can make a small code change, run it, stage it, and commit it.

---

## Issue 6 — Push the project to GitHub

**Labels:** `course`, `beginner`, `github`

### Goal

Connect the local repository to GitHub.

### Tasks

- [ ] Create an empty GitHub repository
- [ ] Add the GitHub repository as `origin`
- [ ] Rename the main branch to `main` if needed
- [ ] Push local commits to GitHub
- [ ] Confirm files appear on GitHub

### Done when

- Laurent can explain the difference between a local repository and a remote GitHub repository.

---

## Issue 7 — Plan work with GitHub issues

**Labels:** `course`, `beginner`, `github`, `workflow`

### Goal

Use issues to describe work before changing code.

### Tasks

- [ ] Create an issue titled `Add a command to list tasks`
- [ ] Write what should change
- [ ] Write why the change matters
- [ ] Write how to know when the issue is done

### Done when

- Laurent can explain how issues help teams plan and discuss work.

---

## Issue 8 — Create a feature branch

**Labels:** `course`, `beginner`, `git`, `workflow`

### Goal

Learn why developers work on branches instead of directly on `main`.

### Tasks

- [ ] Make sure `main` is current
- [ ] Create a branch named `add-list-command`
- [ ] Run `git branch`
- [ ] Confirm the new branch is active

### Done when

- Laurent can explain that a branch is a separate line of work for one focused change.

---

## Issue 9 — Make a small feature commit on the branch

**Labels:** `course`, `beginner`, `git`, `practice`

### Goal

Practice making one small focused change on a branch.

### Tasks

- [ ] Update `tasks.py` with a tiny task list example:

```python
tasks = ["Learn Git", "Open a pull request"]

for task in tasks:
    print("- " + task)
```

- [ ] Run `python tasks.py`
- [ ] Run `git status`
- [ ] Stage and commit the change

### Done when

- The branch contains one small commit for one small feature.

---

## Issue 10 — Open the first pull request

**Labels:** `course`, `beginner`, `github`, `pull-request`

### Goal

Learn how a branch becomes a pull request on GitHub.

### Tasks

- [ ] Push the branch to GitHub
- [ ] Open a pull request into `main`
- [ ] Add a clear PR title
- [ ] Add a short PR description:
  - What changed?
  - Why?
  - How was it tested?

### Done when

- Laurent can explain that a pull request is a proposed change plus a discussion/review space.

---

## Issue 11 — Self-review the pull request

**Labels:** `course`, `beginner`, `review`, `pull-request`

### Goal

Practice code review habits even while working alone.

### Tasks

- [ ] Open the PR's **Files changed** tab
- [ ] Read the diff line by line
- [ ] Check whether the PR is small and clear
- [ ] Add one self-review comment
- [ ] Make one small improvement if needed

### Done when

- Laurent understands that review is about quality, clarity, and shared understanding.

---

## Issue 12 — Merge the PR and clean up

**Labels:** `course`, `beginner`, `github`, `workflow`

### Goal

Complete the issue → branch → PR → review → merge loop.

### Tasks

- [ ] Merge the pull request on GitHub
- [ ] Delete the merged branch on GitHub
- [ ] Switch back to `main` locally
- [ ] Pull the latest changes
- [ ] Confirm local `main` has the merged work

### Done when

- Laurent can complete a full beginner GitHub collaboration loop.

---

## Issue 13 — Add a tiny automated test

**Labels:** `course`, `beginner`, `practice`, `workflow`

### Goal

Understand why teams use tests/checks before merging.

### Tasks

- [ ] Create a branch named `add-first-test`
- [ ] Create `test_tasks.py`
- [ ] Add a tiny test:

```python
def test_example():
    assert 1 + 1 == 2
```

- [ ] Run `python -m pytest`
- [ ] Commit, push, and open a PR

### Done when

- Laurent can explain that tests help teams trust changes before merging.

---

## Issue 14 — Practice the pull-before-work habit

**Labels:** `course`, `beginner`, `git`, `workflow`

### Goal

Learn the team habit of starting new work from an up-to-date `main`.

### Tasks

- [ ] Switch to `main`
- [ ] Pull latest changes
- [ ] Create a new branch only after pulling
- [ ] Repeat this habit before the next issue

### Done when

- Laurent can explain why stale branches can create confusion and conflicts.

---

## Issue 15 — Resolve a simple merge conflict

**Labels:** `course`, `beginner`, `git`, `conflict`

### Goal

Learn that conflicts are normal and solvable.

### Tasks

- [ ] Create a branch
- [ ] Change one line in `tasks.py`
- [ ] Change the same line differently on `main`
- [ ] Try to merge or pull
- [ ] Inspect conflict markers in VS Code
- [ ] Choose the correct final version
- [ ] Commit the conflict resolution

### Done when

- Laurent can explain that Git conflict markers mean Git needs a human decision.

---

## Issue 16 — Complete the full simulated team workflow

**Labels:** `course`, `beginner`, `github`, `workflow`, `pull-request`, `review`

### Goal

Practice the complete GitHub collaboration rhythm from start to finish.

### Tasks

- [ ] Create a GitHub issue
- [ ] Create a branch from updated `main`
- [ ] Make a tiny code change
- [ ] Commit with a clear message
- [ ] Push the branch
- [ ] Open a pull request
- [ ] Self-review the diff
- [ ] Make one requested improvement
- [ ] Merge the PR
- [ ] Delete the branch
- [ ] Pull latest `main`
- [ ] Confirm the issue is complete

### Done when

Laurent can confidently perform and explain this loop:

> issue → branch → change → commit → push → pull request → review → merge → pull latest main
