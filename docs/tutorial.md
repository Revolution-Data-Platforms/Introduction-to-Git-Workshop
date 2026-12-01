# Introduction to Git Workshop: Tutorial

This tutorial teaches the basics of Git through hands-on command line exercises. You will build your own repository from scratch, push it to GitHub, and open a pull request in your own repository.

## What You'll Learn

By the end of this workshop, you will be able to:

- Configure Git on your computer
- Create a repository, stage files and make commits
- Write commit messages that follow the Conventional Commits standard
- Sign in to GitHub and push your work
- Create a branch and make changes on it
- Open, review and merge a pull request
- Clean up branches afterwards
- Clone a repository from GitHub

## Prerequisites

- Git 2.28 or newer. Check with `git --version`, which prints the installed version. Install the latest version from [git-scm.com](https://git-scm.com).
- A [GitHub](https://github.com) account
- A text editor (VS Code, Notepad++, nano, vim or similar)
- Python 3. Check with `python --version`. On macOS and Linux you may need `python3 --version`. On Windows you may need `py --version`.
- Basic comfort with a command line

Windows users can run every command in this tutorial in **PowerShell** or in **Git Bash**, which is installed with Git for Windows. Most commands are the same in both shells. Where a command differs, this tutorial shows a **Git Bash, macOS or Linux** block and a **Windows PowerShell** block.

If you use `python3` or `py` on your computer, substitute it wherever the tutorial says `python`.

## How to Use This Tutorial

Keep this page open in your browser next to your terminal. Type each command yourself, then compare your output with the Expected Output under it. Copy only fiddly items such as URLs, email addresses and the Section 8 code. When you get stuck, the Troubleshooting table is at the end of this tutorial.

Work in a new folder of your own. Section 2 creates `git-workshop-demo` and Section 5 creates an empty GitHub repository under your own account. Do not work through the exercises inside a copy of the workshop repository. You only clone the workshop repository for the optional fork appendix at the end.

After you finish the exercises, use the [check-in assessment](check-in-assessment.md) to check your understanding.

![Map of the workshop repository and how to use it](../presentation/diagrams/workshop-materials.drawio.svg)

## Section 1: Set Up Git Configuration (1 of 12)

Git attaches a name and email address to every commit. Set them once per computer.

### Commands to Run

```bash
# Your name and email (replace with your own).
# --global saves the setting for your user account, so every repository on this computer uses it
# and you only set it once. Without --global, it would apply only to the current repository.
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Make new repositories start on a branch called main
git config --global init.defaultBranch main

# Verify. --list prints every setting, so you can check what you just set
git config --global --list
```

The `init.defaultBranch` setting needs Git 2.28 or newer. Without it, many installs, including Git for Windows, still create a branch called `master`.

Optional: if you do not want your personal email in public commits, use your GitHub noreply address. You can find it in GitHub under Settings > Emails.

### Expected Output

`git config --global --list` shows `user.name`, `user.email` and `init.defaultbranch=main`. Git prints setting names in lowercase. It may show other settings too.

### Key Concepts

- Global settings are stored on your computer and apply to all your repositories.
- Your name and email appear in every commit you make.
- You only need to do this once per computer.

## Section 2: Initialize a New Git Repository (2 of 12)

You will create a new folder and turn it into a Git repository.

### Commands to Run

```bash
mkdir git-workshop-demo
cd git-workshop-demo
git init
```

**Git Bash, macOS or Linux**

```bash
# Show hidden files, including .git. -l lists details and -a includes hidden files,
# which you need because .git is hidden
ls -la
```

**Windows PowerShell**

```powershell
# Show hidden files, including .git. -Force includes hidden items, which you need because .git is hidden
Get-ChildItem -Force
```

Then check which branch you are on:

```bash
git status
```

### Expected Output

- Git reports that it initialized an empty repository.
- The folder listing includes a `.git` folder.
- `git status` says "On branch main" and "No commits yet". If it says `master` instead, carry on: Section 6 renames the branch with `git branch -M main`.

### Key Concepts

- The hidden `.git` folder holds the whole history and settings of the repository.
- Delete `.git` and the folder is an ordinary folder again, with its history gone.

## Section 3: Create and Stage Files (3 of 12)

Git tracks files through three areas: the working directory, the staging area and the repository.

![Diagram of Git's three areas: working directory, staging area and repository, with the commands that move changes between them](../presentation/diagrams/three-areas.drawio.svg)

### Create the File

Create `main.py` in the `git-workshop-demo` folder with your editor. If you prefer menus, use File > New in your editor and save the file as `main.py` in `git-workshop-demo`.

**Git Bash, macOS or Linux**

```bash
# Open the new file in an editor (VS Code works too: code main.py)
nano main.py
```

**Windows PowerShell**

```powershell
# nano does not work in PowerShell. Use VS Code, Edit, Notepad++ or Notepad.
code main.py
# Or, in the terminal: edit main.py (Windows 11 25H2 or newer, or winget install Microsoft.Edit; Ctrl+S saves, Ctrl+Q quits)
# Or: start notepad++ main.py
# Or: notepad main.py
```

Add exactly this content, then save the file:

```python
# Simple Calculator
x = 1
y = 2

print(f"The sum of x and y is: {x + y}")
```

### Commands to Run

```bash
# main.py is new, so Git lists it as untracked
git status

# Stage the file
git add main.py

# main.py is now staged
git status
```

### Expected Output

- First `git status`: `main.py` appears under "Untracked files".
- Second `git status`: `main.py` appears under "Changes to be committed" as a new file. Your terminal may use colours to mark these, and the colours depend on your settings.
- On Windows, `git add` may print "warning: in the working copy of 'main.py', LF will be replaced by CRLF the next time Git touches it". This is harmless.

A file moves through four states: untracked, unmodified, modified and staged.

![Diagram of the file lifecycle: untracked, unmodified, modified and staged, with the commands that move a file between states](../presentation/diagrams/file-lifecycle.drawio.svg)

### Key Concepts

- The staging area lets you choose exactly what goes into the next commit.
- `git add` stages the file as it is at that moment. If you edit it again afterwards, the staging area still holds the version you added, and `git status` lists the file under both "Changes to be committed" and "Changes not staged for commit". Run `git add` again to stage the new edit.
- `git add .` stages every change in the current folder. Check `git status` first so you know what that includes.

## Section 4: Make Your First Commit (4 of 12)

A commit is a snapshot of your staged changes, with a message, an author and a date.

### Commands to Run

```bash
# -m gives the message here, so Git does not open an editor
git commit -m "feat: add basic calculator"

# --oneline shows one line per commit (short ID and message), so the history is easy to scan
git log --oneline

# Full details
git log

git status
```

### Expected Output

- The commit output says one file changed.
- `git log` shows your commit with its author, date and message.
- `git status` says "nothing to commit, working tree clean".

![Diagram of commit history as a chain of commits, each pointing to its parent, with main pointing at the latest commit](../presentation/diagrams/commit-history.drawio.svg)

### Key Concepts

- Every commit has a 40-character ID (a hash). `git log --oneline` shows a shortened version.
- Each commit points to the commit before it, which forms the history.

### Conventional Commits

Commit messages can follow a simple, shared format called [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
type(scope): description
```

The scope is optional and goes in brackets, for example `feat(calculator): accept user input`. After the first line you can leave a blank line and add a body with more detail, and then add optional footers.

These are the common types:

| Type | Meaning |
| --- | --- |
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only changes |
| `refactor` | A code change that neither fixes a bug nor adds a feature |
| `test` | Adding or correcting tests |
| `chore` | Maintenance work that is not a feature, a fix or a documentation change |

The specification itself defines `feat` and `fix`. The other types come from a widely used convention based on Angular and the commitlint `config-conventional` preset.

Examples from the calculator exercise:

- `feat: add basic calculator`
- `feat(calculator): accept user input`
- `fix(calculator): handle division by zero`
- `docs: explain how to run the calculator`

A breaking change is marked either with an exclamation mark before the colon, for example `feat(calculator)!: ...`, or with a footer that starts with `BREAKING CHANGE:`.

Tools read the type to generate changelogs and to choose the next semantic version number, where `fix` means a patch release, `feat` means a minor release and a breaking change means a major release.

Team guideline for this workshop: start the description with a lowercase verb in the imperative mood, such as `add` and not `added` or `adds`. Aim for 50 characters or fewer in the first line, and never more than 72. GitHub cuts off longer first lines.

### Real Examples from This Repository

This workshop's own repository uses Conventional Commits. These are real messages from it:

- `docs(workshop): support PowerShell as well as Git Bash`
- `feat(presentation): replace slide PDF with RDP-branded decks`
- `docs(tutorial): update tutorial for current Git and GitHub`
- `feat(diagrams): add editable draw.io workshop diagrams`
- `refactor(repo): move workshop materials into docs and examples`

All five run past 50 characters. That is acceptable because they stay under the 72-character limit.

Older commits in the same repository were written before it adopted the standard. For example, "Add section numbering to workshop content for better navigation" and "Standardise sections". Which type would each get? Take a moment to decide: both are `docs`, because they only change the tutorial text.

Open the workshop repository's commits page on GitHub to see the whole history for yourself.

## Section 5: Create a GitHub Repository and Sign In (5 of 12)

### Create an Empty Repository on GitHub

1. Sign in to github.com and select **New repository**.
2. Name it `git-workshop-demo`.
3. Do not add a README, `.gitignore` or licence. An empty repository means your first push has nothing to clash with.
4. Select **Create repository**.
5. Copy the repository URL. The HTTPS form is `https://github.com/you/git-workshop-demo.git`.

You will link your local repository to it in Section 6. Before that, choose one way to sign in.

### Recommended: HTTPS with Git Credential Manager

Git for Windows includes Git Credential Manager and configures it for you (`credential.helper=manager`). On your first push, a browser window asks you to sign in to GitHub. You do not need a token.

On macOS and Linux, do one of these:

- Install [Git Credential Manager](https://github.com/git-ecosystem/git-credential-manager)
- Sign in with GitHub CLI: `gh auth login`
- Use a personal access token (next section)

### Fallback: Personal Access Token

GitHub stopped accepting account passwords for Git operations on 13 August 2021. If you are asked for a password, paste a token instead.

When you push, Git asks for a username and a password. Enter your GitHub username, then paste the token as the password. Nothing appears on screen as you paste.

Create a fine-grained token limited to your workshop repository:

1. In GitHub, open **Settings > Developer settings > Personal access tokens > Fine-grained tokens**.
2. Select **Generate new token**.
3. Enter a name and an expiration date. A short expiry is fine for a workshop.
4. Under **Repository access**, select **Only select repositories** and choose `git-workshop-demo`.
5. Under **Repository permissions**, set **Contents** to **Read and write**.
6. Select **Generate token** and copy it straight away. GitHub does not show it again.

Classic tokens with the `repo` scope also still work, but they cover all your repositories, so prefer a fine-grained token.

### Alternative: SSH Key

```bash
# Generate a key (press Enter to accept the default location).
# -t chooses the key type: ed25519 is modern, short and secure.
# -C adds a comment, usually your email, so you can tell your keys apart on GitHub.
ssh-keygen -t ed25519 -C "your.email@example.com"
```

If `ssh-keygen` says the file already exists and asks `Overwrite (y/n)?`, type `n`. You already have a key, so use it in the steps below. Overwriting it would break anything else that uses that key.

**Git Bash, macOS or Linux**

```bash
# Start the agent and add the key.
# -s makes ssh-agent print its settings as shell commands, and eval runs them,
# so ssh-add in this terminal can find the agent.
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Show the public key
cat ~/.ssh/id_ed25519.pub
```

On macOS, copy the key with `pbcopy < ~/.ssh/id_ed25519.pub`. In Git Bash, use `clip < ~/.ssh/id_ed25519.pub`.

**Windows PowerShell**

The `ssh-agent` service is turned off on a new Windows install, and turning it on needs administrator rights. Do this once, in a PowerShell window opened with **Run as administrator**:

```powershell
# -StartupType Automatic starts the agent every time Windows starts, so you only do this once
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

Then, in your normal PowerShell window:

```powershell
ssh-add $env:USERPROFILE\.ssh\id_ed25519

# Copy the public key to the clipboard
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard
```

If you cannot get administrator rights, use Git Credential Manager instead. If Git asks for your key's passphrase on every push, tell Git to use the Windows SSH client, which reads the key from the agent:

```powershell
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

Then in GitHub, open **Settings > SSH and GPG keys > New SSH key**, paste the public key and save. Test the connection:

```bash
ssh -T git@github.com
```

`-T` tells SSH not to open a terminal session. GitHub does not offer one, so this only checks that your key works.

You should see a message that starts with "Hi your-username! You've successfully authenticated". If port 22 is blocked on your network, GitHub supports SSH over port 443 using `ssh.github.com`. See [Using SSH over the HTTPS port](https://docs.github.com/en/authentication/troubleshooting-ssh/using-ssh-over-the-https-port).

If you use SSH, the repository URL is `git@github.com:you/git-workshop-demo.git`. You will use it in Section 6.

### Quick Comparison

| Aspect | Git Credential Manager (HTTPS) | Personal access token (HTTPS) | SSH key |
| --- | --- | --- | --- |
| Setup | Included with Git for Windows | Create a token in GitHub | Generate a key and add it to GitHub |
| Sign-in | Browser, first push only | Paste the token as the password | None after setup |
| Expiry | Managed for you | Tokens expire | Keys do not expire |
| Networks | Works through most firewalls | Works through most firewalls | Port 22 may be blocked |
| Best for | Windows beginners | macOS and Linux without Credential Manager | Daily use |

Use one SSH key per computer. Do not copy private keys between machines. Add each machine's public key to GitHub instead.

## Section 6: Link Your Repository to GitHub and Push (6 of 12)

You already have a local repository with a commit. You will link it to the empty GitHub repository and push.

### Commands to Run

```bash
# Link (replace with your own URL: HTTPS or SSH)
git remote add origin https://github.com/you/git-workshop-demo.git

# Make sure the branch is called main (safe if it already is).
# -M renames the current branch, even if a branch with the new name already exists.
git branch -M main

# Push and set main to track origin/main.
# -u (--set-upstream) remembers origin/main, so later a plain git push or git pull is enough.
git push -u origin main

# Verify. -v shows the URL of each remote, so you can check origin points at your repository.
git remote -v
# -vv shows which remote branch each local branch tracks, so you can check -u worked
git branch -vv
```

### Expected Output

- The push prints progress and ends with a line such as `branch 'main' set up to track 'origin/main'`.
- If you use a personal access token, Git asks for a username and a password. Enter your GitHub username, then paste the token as the password. Nothing appears on screen as you paste.
- `git remote -v` lists `origin` for fetch and push.
- `git branch -vv` shows `main` tracking `origin/main`.
- Refresh your GitHub repository page. `main.py` and your commit are there.

### Clone vs Link

Cloning (`git clone`) downloads a copy of an existing remote repository into a new folder and sets up `origin` for you. Linking (`git remote add`) connects a repository you already have to a remote. You are linking here because your folder and commit already exist. You practise cloning your own repository at the end of Section 12, in [Clone Your Repository](#clone-your-repository). The optional fork appendix uses cloning too.

### origin/main, git fetch and git pull

`git branch -vv` shows `main` tracking `origin/main`. `origin/main` is a remote-tracking branch: your computer's note of where `main` was on GitHub the last time Git checked. Git updates it when you push, fetch or pull. It does not change by itself when someone else pushes to GitHub.

- `git fetch` downloads new commits from GitHub and moves `origin/main` to match. Your own `main` and your files stay as they are.
- `git pull` runs `git fetch` and then merges `origin/main` into your current branch, so it moves `main` too and updates your files.

Use `git fetch` when you want to see what changed on GitHub before you take it, and `git pull` to bring your branch up to date in one step. You use `git pull` in Section 12.

### Key Concepts

- `origin` is the default name for your main remote.
- `-u` links your local branch to the remote branch so that later `git push` and `git pull` need no arguments.

## Section 7: Create and Switch to a New Branch (7 of 12)

A branch is a separate line of work. Git stores it as a label that points to a commit, and the label moves forward each time you commit on that branch. Changes on a branch do not affect `main` until you merge them.

![Diagram of a feature branch splitting from main and later merging back](../presentation/diagrams/branch-and-merge.drawio.svg)

### Commands to Run

```bash
git branch

# Create a branch and switch to it (Git 2.23 or newer). -c means create, so one command does both.
git switch -c feature/refactor-calculator

# Older equivalent: -b means new branch. You will still see it in older guides.
# git checkout -b feature/refactor-calculator

git branch
```

### Expected Output

`git branch` lists your branches and marks the current one with an asterisk (*). After the switch, the asterisk is next to `feature/refactor-calculator`.

### Key Concepts

- You can switch between branches without losing committed work.
- `main` stays as it was while you work on the branch.

### Branch Naming Conventions

- `feature/description` for new features
- `bugfix/description` for bug fixes
- `hotfix/description` for urgent fixes
- Use lowercase and hyphens, not spaces
- Keep names short but descriptive

## Section 8: Modify Files and Commit on the Branch (8 of 12)

Replace the contents of `main.py` with this refactored version:

```python
def add(x, y):
    """
    Add two numbers together.

    Args:
        x (int | float): The first number to add
        y (int | float): The second number to add

    Returns:
        int | float: The sum of x and y
    """
    return x + y


def get_number_input(prompt):
    """
    Get numeric input from user with automatic int/float conversion.

    Args:
        prompt (str): The prompt message to display to the user

    Returns:
        int | float: The numeric value entered by the user

    Raises:
        ValueError: If the input cannot be converted to a number
    """
    user_input = input(prompt)
    try:
        return int(user_input)
    except ValueError:
        return float(user_input)


def main():
    """Main function to demonstrate the calculator."""
    try:
        x = get_number_input("Enter the first number (x): ")
        y = get_number_input("Enter the second number (y): ")

        result = add(x, y)
        print(f"The sum of {x} and {y} is: {result}")
    except ValueError:
        print("Error: Please enter valid numbers.")


if __name__ == "__main__":
    main()
```

### Commands to Run

```bash
# Run it. Try 5 and 3, then 2.5 and 1.5, then abc
python main.py
# If python is not found, try python3 (macOS or Linux) or py (Windows)
```

Review and commit the change:

```bash
# Review what changed
git status
git diff

# Stage and commit
git add main.py
git commit -m "feat(calculator): accept user input" -m "Split the code into add(), get_number_input() and main(), and show an error for invalid input."

git log --oneline
```

Each `-m` adds a paragraph: the first is the subject line and the second holds the details. Two `-m` flags give the commit a body without opening an editor.

The change adds new behaviour, which is reading input, so its type is `feat` and not `refactor`, even though the branch is called `feature/refactor-calculator`. Branch names describe the work, commit types describe the effect.

On Windows, `git add` may print "warning: in the working copy of 'main.py', LF will be replaced by CRLF the next time Git touches it". This is harmless.

### What Changed

- Hard-coded values are replaced by user input.
- The addition logic is in a function.
- Invalid input shows an error message instead of crashing.

## Section 9: Push the Branch to GitHub (9 of 12)

### Commands to Run

```bash
# -u sets up tracking for the new branch, so later a plain git push is enough
git push -u origin feature/refactor-calculator

# -r lists remote-tracking branches, so you can check the branch reached GitHub
git branch -r
# -vv shows which remote branch each local branch tracks
git branch -vv
```

### Expected Output

- Git uploads the branch and prints a line saying the branch is set up to track `origin/feature/refactor-calculator`.
- `git branch -r` lists `origin/main` and `origin/feature/refactor-calculator`.
- GitHub shows a banner on your repository page offering to open a pull request for the new branch.

### Key Concepts

- Pushing a branch backs up your work and makes it visible to others.
- A pull request needs the branch to exist on GitHub.

## Section 10: Create a Pull Request (10 of 12)

A pull request (PR) proposes merging one branch into another, and gives people a place to review and discuss the change.

![Diagram of the pull request flow: push a branch, open a pull request, review, merge](../presentation/diagrams/pull-request-flow.drawio.svg)

### Steps (GitHub Web Interface)

1. Open your `git-workshop-demo` repository on github.com.
2. Select **Compare & pull request** on the banner. Otherwise go to **Pull requests > New pull request**.
3. Set **base** to `main` and **compare** to `feature/refactor-calculator`.
4. Enter a title and description.
5. Select **Create pull request**.

**Title:** feat(calculator): accept user input

GitHub often uses the pull request title as the squash commit title, so keep the title in the same format.

**Description:**

```
## Changes
- Refactored main.py to use functions instead of inline code
- Added user input functionality with automatic int/float conversion
- Implemented error handling for invalid input
- Added comprehensive documentation

## Testing
- Tested with integer inputs: 5, 3 → 8
- Tested with float inputs: 2.5, 1.5 → 4.0
- Tested error handling with invalid input: "abc" → Error message

## Motivation
This refactoring makes the code more maintainable, reusable, and user-friendly.
```

### Alternative: GitHub CLI

```bash
gh pr create --base main --head feature/refactor-calculator --title "feat(calculator): accept user input" --body "Refactors main.py into functions with input validation. Tested: 5 and 3 give 8, 2.5 and 1.5 give 4.0, abc shows an error."
```

`--base` is the branch to merge into and `--head` is the branch with your changes, the same as **base** and **compare** in the web form. `--title` and `--body` fill in the pull request, so the command does not stop to ask for them.

## Section 11: Review and Merge the Pull Request (11 of 12)

### Review on GitHub

1. Open the **Files changed** tab and read the diff.
2. Select the **+** next to a line to leave a comment on it.
3. To finish a review, choose **Comment**, **Approve** or **Request changes**, then submit it.

You are the author of this PR. As the author you can comment on it, but you cannot approve it or request changes on your own pull request.

To practise approval, work in pairs:

1. In your repository, go to **Settings > Collaborators** and add your partner.
2. Your partner accepts the invitation.
3. Request their review on your pull request. They review your pull request, and you review theirs.

### Test Locally

```bash
git switch feature/refactor-calculator
python main.py
```

### Merge on GitHub

Select the merge button and choose one of the three options:

| Option | What happens to the branch commits |
| --- | --- |
| Create a merge commit | All commits are kept, and a new merge commit joins the branch to main. |
| Squash and merge | All commits are combined into one new commit on main. |
| Rebase and merge | Each commit is replayed onto main as a new commit, with no merge commit. |

![Diagram of the three merge options for the same pull request: before merging, main has commits A, B and E and the feature branch has C and D; Create a merge commit adds M with parents E and D; Squash and merge adds one new commit S and leaves C and D out of main's history; Rebase and merge copies C and D onto E as new commits C′ and D′](../presentation/diagrams/merge-options.drawio.svg)

Then confirm the merge.

### Alternative: Merge on the Command Line

Use this instead of the GitHub merge button, not after it. If you already merged on GitHub, skip to Section 12.

```bash
git switch main
git pull
git merge feature/refactor-calculator
git push origin main
```

Here `main` has not moved since you made the branch, so Git does a fast-forward. It moves `main` to the branch's latest commit and creates no merge commit. When you push, GitHub marks the pull request as merged.

To keep a record that the branch existed, add two flags: `git merge --no-ff --no-edit feature/refactor-calculator`. `--no-ff` (no fast-forward) makes Git create a merge commit even though it could just move `main`. `--no-edit` accepts the message Git prepares, "Merge branch 'feature/refactor-calculator'". Without it, Git opens your editor to confirm the message, and the default editor on many installs is Vim, which is hard to exit if you have not used it.

### Key Concepts

- Teams use pull requests so another person reads changes before they reach `main`.
- The merge option decides how your commits appear in history.

## Section 12: Clean Up and Pull the Latest Changes (12 of 12)

### Commands to Run

```bash
git switch main
git pull
# --graph draws lines that show where branches split and merge
git log --oneline --graph

# Delete the local branch. -d is the safe delete (see below)
git branch -d feature/refactor-calculator

# Delete the remote branch (or use GitHub's "Delete branch" button on the PR).
# --delete is needed because git branch -d only deletes your local copy.
git push origin --delete feature/refactor-calculator

# Tidy up stale remote-tracking branches. --prune removes origin/... names
# for branches that no longer exist on GitHub, so git branch -a stays accurate.
git fetch --prune

# -a lists local and remote-tracking branches, so you can check the branch is gone from both
git branch -a
```

### `-d` or `-D`?

- `git branch -d` is the safe delete. Git deletes the branch only when its commits are already in the branch you are on, or in its remote branch (`origin/feature/refactor-calculator`). Otherwise it refuses with "not fully merged", so you cannot lose work by accident.
- `git branch -D` is short for `git branch --delete --force`. Git deletes the branch even if its commits are not merged anywhere. Use it only after you confirm the pull request is merged.
- Both delete only the branch on your computer. `git push origin --delete` deletes the branch on GitHub.
- If you delete a branch by mistake, Git prints its last commit, for example `Deleted branch feature/refactor-calculator (was e92207b)`. Run `git branch feature/refactor-calculator e92207b`, with your own commit ID, to bring it back.

### Notes

- After a Squash or Rebase merge, your commits are replaced by new ones on `main`. If you run `git branch -d` before `git fetch --prune` (the order above), Git deletes the branch and prints a warning such as "warning: deleting branch 'feature/refactor-calculator' that has been merged to 'refs/remotes/origin/feature/refactor-calculator', but not yet merged to HEAD". If the remote-tracking branch is already gone, Git refuses instead with "error: the branch 'feature/refactor-calculator' is not fully merged". Both are expected. Confirm the PR shows as merged on GitHub, and if Git refused, use `git branch -D feature/refactor-calculator`.
- If `git push origin --delete` says the remote ref does not exist, the branch is already deleted. This happens when you used GitHub's button.

### Expected Output

`main` contains your refactored `main.py`. `git branch -a` no longer lists the feature branch locally or on `origin`.

### Clone Your Repository

So far you have linked a folder that you already had. When a repository already exists on GitHub and you do not have it on your computer yet, for example on a second computer or when you join a team, you clone it instead. `git clone` does three things:

- It downloads the whole repository, with every commit in its history.
- It sets up `origin` to point at the URL you cloned from.
- It checks out the default branch, `main`, and sets it to track `origin/main`, so `git pull` and `git push` work straight away.

You clone a repository once on each computer. After that, you run `git pull` to get new changes.

Practise by cloning your own repository into a separate folder, as if you were on a second computer. Use the same URL as in Section 6. You can also copy it from the green **Code** button on your repository page on GitHub.

#### Commands to Run

```bash
# Leave git-workshop-demo and make a separate folder next to it
cd ..
mkdir clone-practice
cd clone-practice

# Clone (replace with your own URL: HTTPS or SSH)
git clone https://github.com/you/git-workshop-demo.git
cd git-workshop-demo

git log --oneline
git remote -v
git branch -a
git status
```

These commands are the same in PowerShell and Git Bash. In PowerShell, `mkdir` also prints a listing of the new folder. This is harmless.

#### Expected Output

- `git clone` prints "Cloning into 'git-workshop-demo'..." and then its progress.
- `git log --oneline` shows the same commits as `main` in your original folder.
- `git remote -v` lists `origin` for fetch and push, with the URL you cloned from. You did not run `git remote add`.
- `git branch -a` lists `main`, `remotes/origin/HEAD -> origin/main` and `remotes/origin/main`. `origin/HEAD` records the default branch on GitHub. The feature branch is not there because you deleted it.
- `git status` says "Your branch is up to date with 'origin/main'".

You now have two copies of the same repository on your computer, and both are linked to GitHub. Changes move between them only through GitHub: push from one copy, then pull in the other. When you finish, you can delete the `clone-practice` folder. Nothing on GitHub changes.

#### Key Concepts

- Clone a repository that exists on GitHub and that you do not have yet. Link a folder that already has commits with `git remote add`.
- Clone once on each computer, then use `git pull` to stay up to date.
- `git clone` names the new folder after the repository, so run it in a folder that does not already have a folder with that name.

## Troubleshooting

| Message or symptom | Cause | Fix |
| --- | --- | --- |
| `error: src refspec main does not match any` | No commit exists on a branch called main, or your branch has a different name (for example master). | Run `git status` and `git log --oneline`. Make a commit if there is none. Run `git branch -M main`, then push again. |
| `error: remote origin already exists` | You already ran `git remote add origin`. | Change the URL with `git remote set-url origin` followed by your URL, for example `git remote set-url origin https://github.com/you/git-workshop-demo.git`. |
| `Updates were rejected` or `failed to push some refs` on the first push | The GitHub repository was created with a README, so it has a commit you do not have. | Run `git pull --rebase origin main`, then `git push -u origin main`. `--rebase` puts your commits on top of GitHub's, so your history stays a straight line with no extra merge commit. |
| Password authentication rejected, or `Authentication failed` | GitHub does not accept account passwords for Git. | Sign in through Git Credential Manager, or paste a personal access token as the password, or use SSH. |
| `Permission denied (publickey)` | Your SSH key is not added to GitHub or not loaded in the agent. | Add the public key in GitHub settings, run `ssh-add`, and test with `ssh -T git@github.com`. |
| `ls -la` in PowerShell: "A parameter cannot be found that matches parameter name 'la'" | `ls` in PowerShell is an alias for `Get-ChildItem`. | Use `Get-ChildItem -Force`, or run the command in Git Bash. |
| `error: the branch '<branch>' is not fully merged` | Squash or Rebase merge created new commits on `main`, and the remote branch is already deleted or pruned, so Git cannot see that the branch was merged. | Confirm the PR shows as merged on GitHub, then use `git branch -D` with the branch name, for example `git branch -D feature/refactor-calculator`. |
| `error: unable to delete 'branch': remote ref does not exist` | The remote branch is already deleted. | Run `git fetch --prune`. |
| `fatal: destination path 'git-workshop-demo' already exists and is not an empty directory` | You ran `git clone` in a folder that already has a `git-workshop-demo` folder, such as the folder where you made your original repository. | Make a separate folder and clone inside it: `mkdir clone-practice`, then `cd clone-practice`, then `git clone` again. If `clone-practice` already holds a clone from an earlier try, give the new copy a different name instead, for example `git clone https://github.com/you/git-workshop-demo.git git-workshop-demo-2`. |
| `CONFLICT (content): Merge conflict in main.py` and `Automatic merge failed` | Both branches changed the same lines since they split, so Git cannot choose between them. | Follow the [merge conflict appendix](#appendix-optional-resolve-a-merge-conflict): edit the file and delete the marker lines. Then run `git add` with the file name, for example `git add main.py`, and `git commit --no-edit`. To start over, run `git merge --abort`. |
| Your branch is called `master` | Git is older than 2.28 or `init.defaultBranch` is not set. | Run `git branch -M main`. Update Git and set `init.defaultBranch`. |

## What You Accomplished

- Configured Git and built a repository from scratch
- Staged files and made commits
- Wrote commit messages that follow the Conventional Commits standard
- Signed in to GitHub and pushed your work
- Created a branch, made changes and pushed it
- Opened, reviewed and merged a pull request
- Cleaned up your branches
- Cloned your repository into a new folder

## Additional Git Commands Reference

### Viewing Information

```bash
# -v also shows the staged changes line by line
git status -v
# --all includes every branch, not only the current one
git log --graph --oneline --all
# Compare the previous commit with the current one. HEAD~1 means one commit before HEAD.
# Needs at least two commits.
git diff HEAD~1 HEAD
# --name-only lists only the changed file names, without the changes
git show --name-only <commit-hash>
```

### Undoing Changes

```bash
# Unstage a file (keeps your edits). --staged acts on the staging area only.
git restore --staged <file>

# Discard edits in a file. WARNING: this permanently discards your changes.
git restore <file>

# Undo the last commit and keep its changes staged, for example to fix the message.
# --soft moves the branch back and leaves your files and staging area alone.
git reset --soft HEAD~1

# Undo the last commit and DELETE its changes. WARNING: this deletes work and is hard to recover.
# --hard moves the branch back and overwrites your files to match.
git reset --hard HEAD~1
```

### Working with Remotes

```bash
# Fetch changes without merging
git fetch origin

# Pull with rebase instead of merge. --rebase puts your local commits on top of
# the ones you download, so the history stays a straight line.
git pull --rebase origin main

# Push all branches. --all pushes every local branch, not only the current one.
git push --all origin
```

### Branch Management

```bash
# Rename the current branch. Lowercase -m refuses if the new name exists; -M overwrites it.
git branch -m new-name

# Create a branch from a specific commit. -c means create.
git switch -c new-branch <commit-hash>

# Force delete a branch (even if not merged). -D is short for --delete --force.
git branch -D branch-name
```

## Appendix: Optional: Resolve a Merge Conflict

This appendix is an intermediate topic and is not part of the main route. Do it after Section 12, in your own `git-workshop-demo` repository. Either copy works: your original folder, or the clone in `clone-practice` where Section 12 ends.

Git merges most changes for you. It stops with a **merge conflict** when both branches changed the same lines since they split, because it cannot tell which version you want. Conflicts are a normal part of working in a team, and you resolve them by editing the file yourself.

In this exercise you create a conflict on purpose. You change the same line of `main.py` in two different ways: once on a new branch and once on `main`. On a team, the change on `main` would usually arrive from someone else's merged pull request.

![Diagram of a merge conflict: commit A has the original line, commit B on main and commit C on feature/equation-result each change that line differently, so git merge stops with a conflict](../presentation/diagrams/merge-conflict.drawio.svg)

### Change the Line on a Branch

```bash
git switch main
git pull
git switch -c feature/equation-result
```

Open `main.py` in your editor. Near the end of `main()`, change this line:

```python
        print(f"The sum of {x} and {y} is: {result}")
```

to this, keeping the same indentation:

```python
        print(f"{x} + {y} = {result}")
```

Save the file, then commit:

```bash
git commit -am "feat(calculator): show the sum as an equation"
```

`git commit -a` stages every tracked file that changed, so you can skip `git add` here.

### Change the Same Line on main

```bash
git switch main
```

`main.py` shows the original line again. Change the same line to this:

```python
        print(f"Result: {result}")
```

Save the file, then commit:

```bash
git commit -am "feat(calculator): shorten the result message"
```

### Merge and See the Conflict

```bash
git merge feature/equation-result
git status
```

Git prints:

```
Auto-merging main.py
CONFLICT (content): Merge conflict in main.py
Automatic merge failed; fix conflicts and then commit the result.
```

`git status` says "You have unmerged paths" and lists `main.py` as "both modified". Open `main.py`. Git has written both versions into the file, between marker lines:

```
<<<<<<< HEAD
        print(f"Result: {result}")
=======
        print(f"{x} + {y} = {result}")
>>>>>>> feature/equation-result
```

- Between `<<<<<<< HEAD` and `=======` is your current branch, `main`.
- Between `=======` and `>>>>>>>` is the branch you are merging in.

The rest of the file merged without a problem.

### Resolve the Conflict

![Diagram of resolving a merge conflict: Git writes both versions of the line into main.py between marker lines, you keep the text you want and delete the markers, then git add and git commit create merge commit M with parents B and C](../presentation/diagrams/merge-conflict-resolution.drawio.svg)

1. Decide what the line should say. You can keep one side, keep both or write something new. For this exercise, keep the equation.
2. Delete the other version and all three marker lines. The end of `main()` should look like this, with no `<<<<<<<`, `=======` or `>>>>>>>` lines left:

```python
        result = add(x, y)
        print(f"{x} + {y} = {result}")
```

3. Save the file, run it to check it still works, then finish the merge:

```bash
python main.py

# Mark the conflict as resolved
git add main.py
git status

# Finish the merge with the message Git prepared, without opening an editor
git commit --no-edit

# --graph draws the two lines of work joining at the merge commit
git log --oneline --graph
```

When Git stops a merge for a conflict, it saves a ready-made message, "Merge branch 'feature/equation-result'". `--no-edit` tells `git commit` to use that message as it is. Without `--no-edit`, Git opens your editor so you can confirm or change it, and on many installs that editor is Vim, which is hard to exit if you have not used it. The default message is fine for a merge.

Because no editor runs, Git also keeps two lines that the editor would normally remove: `# Conflicts:` and the name of the file. `git log` shows them in the merge commit's message. This is normal, and it records which file had the conflict.

VS Code highlights conflicts and shows **Accept Current Change**, **Accept Incoming Change** and **Accept Both Changes** above each one. Current means your branch, `main`, and incoming means the branch you are merging in. These buttons edit the file for you. You still run `git add` and `git commit` afterwards.

### Expected Output

- After `git add`, `git status` says "All conflicts fixed but you are still merging".
- `git commit --no-edit` creates a merge commit called "Merge branch 'feature/equation-result'".
- `git log --oneline --graph` shows the two commits side by side, joined by the merge commit.

### Clean Up

```bash
git branch -d feature/equation-result
git push origin main
```

The push updates `main` on GitHub directly, without a pull request. That is fine in your own practice repository. On a team, `main` is usually protected and changes reach it only through pull requests.

### Changed Your Mind?

Until you run `git commit`, `git merge --abort` puts every file back the way it was before `git merge`. Use it if the conflict looks wrong or you want to try again.

### When a Pull Request Has a Conflict

On GitHub, a pull request whose branch conflicts with `main` shows "This branch has conflicts that must be resolved", and the merge button is disabled. Resolve it on your branch, then push:

```bash
git switch main
git pull
git switch feature/your-branch
git merge main
# Resolve the conflict, then:
git add <file>
git commit --no-edit
git push
```

The pull request updates and can be merged. For a small conflict, GitHub may also offer a **Resolve conflicts** button that lets you make the same edit in the browser.

### Key Concepts

- A conflict means two branches changed the same lines. Git merges every other change automatically.
- Git never picks a side for you. You choose the final text, delete the markers, then `git add` and `git commit`.
- `git merge --abort` cancels a merge that you have not committed yet.
- Short branches and frequent pulls keep conflicts small.

## Appendix: Optional: Contribute Through a Fork

Use this route to practise contributing to a project you do not own. It uses the workshop repository, and it is not part of the main route.

![Diagram of the fork workflow: fork, clone, branch, push to your fork, open a pull request, sync from upstream](../presentation/diagrams/fork-workflow.drawio.svg)

1. On GitHub, open github.com/Revolution-Data-Platforms/Introduction-to-Git-Workshop and select **Fork**.
2. Clone your fork and add the original as `upstream`:

```bash
git clone https://github.com/<you>/Introduction-to-Git-Workshop.git
cd Introduction-to-Git-Workshop
git remote add upstream https://github.com/Revolution-Data-Platforms/Introduction-to-Git-Workshop.git
git switch -c feature/refactor-calculator
```

3. The fork's `main.py` is a longer, hard-coded calculator. `examples/main_updated.py` is the finished version and keeps all four operations. Copy it over `main.py`:

```bash
cp examples/main_updated.py main.py
```

4. Commit and push:

```bash
git add main.py
git commit -m "feat(calculator): accept user input"
git push -u origin feature/refactor-calculator
```

5. Open the pull request. GitHub defaults a fork's pull request to the original repository. Select **compare across forks** if needed, then change the **base repository** dropdown to your own fork so the PR stays in your repository.

### Keep Your Fork Current

```bash
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

## Next Steps

1. Test your understanding with the [check-in assessment](check-in-assessment.md).
2. Practise the same workflow on a small project of your own.
3. Try the merge conflict appendix if you skipped it, then learn more about rebasing and stashing.
4. Read the [Pro Git book](https://git-scm.com/book) and the [GitHub Docs](https://docs.github.com).
