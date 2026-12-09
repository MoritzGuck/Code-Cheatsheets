# Git 

CLI

tool

versioning

Git is a version control system mostly used for code.

## Configuration

| Description | Command |
|----|----|
| Set username (for your commits) | `git config --global user.name "myname"` |
| Set email (for your commits) | `git config --global user.email "my@email.com"` |
| Enable CLI color codes | `git config --global color.ui auto` |

## New repositories

Download git repo from server  

``` bash
git clone url.com
```

## Getting started

| Description | Command |
|----|----|
| Initialize a new git repository | `git init my-repo` |
| Get the status of changes (staged, unstaged, untracked) | `git status` |
| Track files to staging | `git add .` |
| Remove files from staging | `git restore --staged <file>` |
| Commit staged files | `git commit -m "informative commit message"` |
| Discard changes in a file (**!**: Your changes will be lost) | `git restore <file>` |
| Show commit history | `git log` |
| Go back to a commit | `git switch --detach <commit hash>` |
| Go back to the latest commit | `git checkout my-branch-name` |

### Working with remote repositories

| Description                         | Command             |
|-------------------------------------|---------------------|
| Clone a remote repository           | `git clone url.com` |
| Push changes to remote repository   | `git push`          |
| Pull changes from remote repository | `git pull`          |

### Working with Branches

| Description                            | Command                        |
|----------------------------------------|--------------------------------|
| Create a new branch                    | `git branch my-branch-name`    |
| Switch to a branch                     | `git switch my-branch-name`    |
| Create and switch to a new branch      | `git switch -c my-branch-name` |
| Delete a branch                        | `git branch -d my-branch-name` |
| List all branches                      | `git branch`                   |
| Merge a branch into the current branch | `git merge my-branch-name`     |

## Workflows

### Fetch newest changes of your branch from remote

1.  Get changes from remote repository

:

    git fetch

2.  Check what changed

:

    git diff my-branch-name origin/my-branch-name

3.  Merge changes from remote branch into your branch

:

    git pull

### Add changes from different branch to your branch

``` bash
# 1. Get changes from remote repository
git fetch

# 2. Check differences to branch you want merge into yours
git diff feature1..dev

# 3. Merge changes from remote branch into your branch
git merge origin dev

# 4. Check what files are(n't) staged for commit
git status

# 5. Stage all files that are tracked (not in .gitignore)
git add .

# If necessary: Unstage all files (or a specific file) that are staged
git restore --staged [specific-file]

# 6. Commit all staged files (add to versioning history)
git commit -m "[ticket-id + what you changed]"

# 7. Load commits into remote git repository
git push
```

### Managing changes

See changes due to last pull request  

``` bash
git log -p -2
```

## Pull changes into dev/test/master branch

Pull changes into dev branch (and add your changes at the end)  

``` bash
git fetch
git switch dev
git pull --rebase feature1branch 
```

Pull only specific commits into your branch  

``` bash
git cherry-pick [commit-SHA]
```

## Undo and Rollback

## Undo commits before push

Rollback the last commit  

``` bash
git reset head~1
```

To provide the files from the last commit: `git reset --soft HEAD~1`

Rollback to a specific commit  

``` bash
git reset [commit-SHA]
```

You can still see the changes from your HEAD in your files. To make the reset materialize, you need to discard these unstaged changes in git.

Edit the most recent commit  

``` bash
# Change the message of the last commit
git commit --amend -m "new message"

# Change what the last commit contains (e.g., add forgotten files)
git add forgotten-file
git commit --amend --no-edit
```

## Undo commits after push

To create a new commit to undo earlier commits, use `git revert`:

``` bash
git revert [commit-SHA]
```

Do **not** use `git reset` on commits that have already been pushed — it rewrites history and breaks collaboration.

Travel back to a specific commit  

``` bash
git switch --detach [commit-SHA]
```

**Delete sensitive data from history:**  
[docs.github.com](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository#using-git-filter-repo)

## Branches

| Description | Command |
|----|----|
| List all branches and show which one you are on | `git branch -a` |
| Create new branch and check it out | `git switch -c [branch-name]` |
| Change to a specific branch | `git switch [specific-branch]` |
| Delete a specific branch | `git branch -d [specific-branch]` |
| Rename the current branch | `git branch -m myNewBranch` |
| Show commit history with branch dependencies | `git log --graph --oneline` |
