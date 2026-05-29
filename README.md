# Laurent's Git & GitHub Collaboration Minicourse

A personalised, self-paced beginner course for learning **Git**, **GitHub**, and real collaboration workflows using **Windows + VS Code + the integrated terminal**.

The course uses a tiny Python command-line project: a **task tracker CLI**. The code stays intentionally small so the main learning goal remains Git/GitHub: repositories, commits, branches, pull requests, review, merging, and conflicts.

## Learning Goal

By the end, you should be able to work like a beginner developer on GitHub:

- create and clone repositories
- make commits with clear messages
- use branches for separate pieces of work
- connect local Git work to GitHub
- open pull requests
- review your own changes before merging
- handle simple conflicts
- use issues to plan work
- understand the basic rhythm of team collaboration

## Style of the Course

- **Self-paced:** complete modules whenever you have time.
- **Beginner-friendly:** no previous Git, GitHub, terminal, or Python knowledge assumed.
- **Practice-first:** each module has a small hands-on task.
- **Professional workflow:** VS Code + terminal + GitHub pull requests.
- **Short code examples:** Python is only the practice vehicle; Git/GitHub is the real subject.

## Reference Style

This minicourse is inspired by the structure and terminology of well-known Git/GitHub learning resources, especially:

- GitHub Docs: repositories, issues, pull requests, reviews, and GitHub Flow
- GitHub Skills: small guided GitHub exercises
- Pro Git Book: foundational Git concepts like commits, branches, remotes, and merging
- Atlassian Git tutorials: practical explanations of Git workflows
- Learn Git Branching: visual thinking around branches and merges

You do not need to read all of these first. They are good optional references when a topic needs reinforcement.

---

# Course Map

## Module 0 — Setup: Prepare Your Workspace

**Objective:** Install the tools and confirm that everything works.

You will set up:

- Git for Windows
- VS Code
- Python
- a GitHub account
- VS Code integrated terminal

**Practice:**

1. Open VS Code.
2. Open the integrated terminal.
3. Run:

```powershell
git --version
python --version
```

**Checkpoint:**

You can open a terminal inside VS Code and confirm Git and Python are installed.

---

## Module 1 — Terminal Basics for Git

**Objective:** Learn only the terminal commands needed for Git practice.

Key ideas:

- a folder is a directory
- the terminal works inside a current folder
- Git commands affect the current project folder

Useful commands:

```powershell
pwd
ls
cd folder-name
mkdir github-practice
```

**Practice:**

Create a practice folder and open it in VS Code.

**Checkpoint:**

You can move into a folder and know where your terminal is working.

---

## Module 2 — Your First Repository

**Objective:** Understand what a Git repository is.

Key ideas:

- a repository is a project tracked by Git
- Git watches changes to files
- commits are saved checkpoints

Commands:

```powershell
git init
git status
```

**Practice:**

Create a file named `README.md` and write a short project description.

Then run:

```powershell
git status
```

**Checkpoint:**

You can explain that Git sees your new file as an untracked change.

---

## Module 3 — First Commit

**Objective:** Save your first project checkpoint.

Key ideas:

- staging means choosing what will go into the next commit
- a commit is a named snapshot
- commit messages should explain the reason for the change

Commands:

```powershell
git add README.md
git commit -m "Add project README"
git log --oneline
```

**Practice:**

Make your first commit.

**Checkpoint:**

You can describe the difference between a file change, staged change, and committed change.

---

## Module 4 — Start the Tiny Python Project

**Objective:** Add the smallest useful Python script.

Create `tasks.py`:

```python
print("Task tracker")
```

Run it:

```powershell
python tasks.py
```

Then commit it:

```powershell
git add tasks.py
git commit -m "Add initial task tracker script"
```

**Checkpoint:**

You can make a code change, run it, stage it, and commit it.

---

## Module 5 — Connect to GitHub

**Objective:** Push your local repository to GitHub.

Key ideas:

- local repository: on your computer
- remote repository: on GitHub
- `origin` is the usual nickname for the GitHub remote
- push uploads commits

Practice flow:

1. Create an empty repository on GitHub.
2. Connect your local repository to it.
3. Push your commits.

Typical commands:

```powershell
git remote add origin YOUR-GITHUB-REPO-URL
git branch -M main
git push -u origin main
```

**Checkpoint:**

You can see your local files on GitHub.

---

## Module 6 — Issues: Plan Work Like a Team

**Objective:** Use GitHub issues to plan changes before coding.

Create issues like:

- Add task list storage
- Add command to list tasks
- Add command to mark a task done
- Fix confusing output message

Each issue should include:

- what needs to change
- why it matters
- how you will know it is done

**Practice:**

Create your first GitHub issue: `Add a command to list tasks`.

**Checkpoint:**

You can explain how issues help teams discuss and plan work before changing code.

---

## Module 7 — Branches: Work Without Breaking Main

**Objective:** Use a branch for one focused change.

Key ideas:

- `main` should stay stable
- a branch is a separate line of work
- branch names should describe the task

Commands:

```powershell
git switch -c add-list-command
git branch
```

**Practice:**

Create a branch for the issue `Add a command to list tasks`.

**Checkpoint:**

You can explain why teams do not put every change directly on `main`.

---

## Module 8 — Small Feature, Small Commit

**Objective:** Make a tiny feature change on a branch.

Update `tasks.py` very simply:

```python
tasks = ["Learn Git", "Open a pull request"]

for task in tasks:
    print("- " + task)
```

Run it:

```powershell
python tasks.py
```

Commit it:

```powershell
git add tasks.py
git commit -m "List example tasks"
```

**Checkpoint:**

You can keep a branch focused on one small issue.

---

## Module 9 — Push a Branch and Open a Pull Request

**Objective:** Open your first pull request.

Key ideas:

- push uploads your branch to GitHub
- a pull request asks to merge branch changes into `main`
- a PR is a conversation around a change

Command:

```powershell
git push -u origin add-list-command
```

**Practice:**

Open a pull request on GitHub.

PR description template:

```markdown
## What changed?

Added a simple task listing output.

## Why?

To practice a branch-based GitHub workflow.

## How I tested it

Ran `python tasks.py`.
```

**Checkpoint:**

You can explain the difference between pushing a branch and merging a pull request.

---

## Module 10 — Self-Review Like a Teammate

**Objective:** Review your own pull request before merging.

Review checklist:

- Is the PR small?
- Does the title explain the change?
- Does the description explain why?
- Do the changed files make sense?
- Did you test the change?
- Could another beginner understand the diff?

**Practice:**

Open the "Files changed" tab in the PR and read the diff line by line.

Add a comment to your own PR with one improvement you could make.

**Checkpoint:**

You understand that code review is not only criticism; it is quality control and shared understanding.

---

## Module 11 — Merge and Clean Up

**Objective:** Complete the PR workflow.

Key ideas:

- merging brings branch changes into `main`
- deleting a merged branch keeps the repository tidy
- pulling updates your local `main`

Practice:

1. Merge the PR on GitHub.
2. Delete the branch on GitHub.
3. In VS Code terminal:

```powershell
git switch main
git pull
```

**Checkpoint:**

You can complete the issue → branch → commit → PR → review → merge loop.

---

## Module 12 — Simple Tests

**Objective:** Add a tiny test so changes can be checked more safely.

Keep it minimal. Create `test_tasks.py`:

```python
def test_example():
    assert 1 + 1 == 2
```

Run:

```powershell
python -m pytest
```

If `pytest` is not installed:

```powershell
python -m pip install pytest
```

**Practice:**

Create a branch called `add-first-test`, add the test file, run it, commit it, push it, and open a PR.

**Checkpoint:**

You understand why teams like automated checks before merging.

---

## Module 13 — Pull Before You Work

**Objective:** Learn the habit of updating your local copy before starting new work.

Commands:

```powershell
git switch main
git pull
git switch -c new-branch-name
```

**Practice:**

Before every new issue, start from an up-to-date `main`.

**Checkpoint:**

You can explain why stale branches create confusion and conflicts.

---

## Module 14 — Merge Conflicts

**Objective:** Experience and resolve a small conflict safely.

Key ideas:

- conflicts happen when Git cannot automatically combine changes
- conflicts are normal in team work
- you resolve them by choosing the final correct content

Practice idea:

1. Change the same line on `main` and on a branch.
2. Try to merge or pull.
3. Use VS Code to inspect the conflict markers.
4. Keep the correct final version.
5. Commit the resolution.

Conflict markers look like:

```text
<<<<<<< HEAD
current version
=======
other version
>>>>>>> branch-name
```

**Checkpoint:**

You can explain that a conflict is not a disaster; it is Git asking for human decision.

---

## Module 15 — Simulated Team Workflow

**Objective:** Run the full collaboration workflow alone.

For one feature:

1. Create a GitHub issue.
2. Create a branch.
3. Make a small code change.
4. Commit with a clear message.
5. Push the branch.
6. Open a pull request.
7. Self-review the diff.
8. Make one requested improvement.
9. Merge the PR.
10. Pull the updated `main`.
11. Close or link the issue.

**Checkpoint:**

You can perform the core GitHub collaboration workflow without guessing the next step.

---

# Main Git Workflow Cheat Sheet

## Start New Work

```powershell
git switch main
git pull
git switch -c short-branch-name
```

## Save Work

```powershell
git status
git add file-name
git commit -m "Clear message"
```

## Share Work

```powershell
git push -u origin branch-name
```

Then open a pull request on GitHub.

## After Merge

```powershell
git switch main
git pull
```

---

# Suggested GitHub Issues for This Course

These issues can be created in your GitHub repository to track the minicourse like a real project:

1. Setup Windows, VS Code, Git, Python, and GitHub
2. Learn terminal basics for Git work
3. Create the first local Git repository
4. Make the first commit
5. Create the tiny Python task tracker
6. Push the project to GitHub
7. Plan work with GitHub issues
8. Create a feature branch
9. Open the first pull request
10. Review a pull request
11. Merge and clean up a branch
12. Add a tiny automated test
13. Practice pull-before-work habit
14. Resolve a simple merge conflict
15. Complete the full simulated team workflow

---

# Troubleshooting Notes

## `git` is not recognized

Git may not be installed or may not be available in your terminal path. Install Git for Windows and restart VS Code.

## `python` is not recognized

Python may not be installed or may not be on PATH. Install Python from python.org or the Microsoft Store, then restart VS Code.

## Push asks for login

GitHub may ask you to authenticate. Follow the browser login flow or Git Credential Manager prompt.

## I feel lost

Run:

```powershell
git status
```

This is the safest first diagnostic command. It tells you what Git sees.

---

# Definition of Done

You have completed the minicourse when you can confidently explain and perform this loop:

> issue → branch → change → commit → push → pull request → review → merge → pull latest main

That loop is the heart of everyday GitHub collaboration.

kikou lol
