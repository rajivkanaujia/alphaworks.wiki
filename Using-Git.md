> **SSH Key is needed for Git:** See [SSH Key creation](https://github.com/rajivkanaujia/alphaworks/wiki/SSH-Key-creation-and-validation).
>

## Contents ##

1. [TLDR](#tldr)
2. [Background](#background)
3. [Objective](#objective)
4. [How will it be done?](#how-will-it-be-done)
5. [Create and merge a Pull Request](#create-and-merge-a-pull-request)
6. [Working with Wiki](#working-with-wiki)
7. [Replace Git history](#replace-git-history)
8. [Installing and configuring Git](#installing-and-configuring-git)

# TLDR #

Use a private branch for every change. For normal GitHub repositories, do not commit, push, or merge directly to `master`; use a Pull Request.

```
$ git clone <SSH repository URL>
$ cd <repository folder>
$ git checkout master
$ git pull --ff-only origin master
$ git checkout -b <private-branch-name>

# Make changes
$ git status
$ git add <file>
$ git commit -m "<clear change message>"
$ git push --set-upstream origin <private-branch-name>
```

Before merging to `master`, bring the latest remote `master` changes into the local private branch. Resolve and test all changes locally, then push that complete private branch.

```
$ git fetch origin
$ git diff --name-only origin/master...HEAD
$ git merge origin/master
$ git push
```

Create a Pull Request from the fully updated private branch to `master`. Get review and approval, then merge the Pull Request on GitHub. See **Working with Wiki** below for the GitHub Wiki exception.

After the Pull Request is merged:

```
$ git checkout master
$ git pull --ff-only origin master
```

# Background #

Git keeps a history of changes. A private branch lets you work safely without changing `master`. A Pull Request (PR) is required for every change merged to `master` in a normal GitHub repository.

# Objective #

1. Clone the repository.
2. Update local `master`.
3. Create and use a private branch.
4. Commit and push changes.
5. Merge the current `master` into the local private branch.
6. Create, review, approve, and merge a Pull Request for a normal GitHub repository.

<br>

# How will it be done? #

## Clone a repository ##

Copy the SSH URL from the GitHub repository, then clone it.

```
$ git clone git@github.com:<organization>/<repository>.git
$ cd <repository>
```

## Start from current master ##

Always update `master` before creating a private branch.

```
$ git checkout master
$ git pull --ff-only origin master
```

`--ff-only` prevents Git from creating an unexpected merge commit on `master`.

## Create a private branch ##

Use a meaningful private branch name, for example `rajiv_update-wiki`.

```
$ git checkout -b <private-branch-name>
```

## Make and commit changes ##

Check the files first. Add only the files intended for the commit.

```
$ git status
$ git add <file>
$ git commit -m "<clear change message>"
```

For a reviewed group of changes, add all intended files:

```
$ git add .
```

## Push the private branch ##

The first push creates the remote branch and sets its upstream.

```
$ git push --set-upstream origin <private-branch-name>
```

Later pushes need only:

```
$ git push
```

## Check whether master is ahead ##

Before creating or merging a PR, fetch remote changes and list the files that the PR would change.

```
$ git fetch origin
$ git diff --name-only origin/master...HEAD
```

`git diff --name-only origin/master...HEAD` lists only the file names that the current private branch would change in a Pull Request; it does not show file contents.

Run `git merge origin/master` next. Git reports `Already up to date` when the private branch already contains the current `master` history.

## Merge current master into the local private branch ##

While still on the local private branch, merge the current remote `master`. This combines your private work with all current `master` changes before any merge to `master` is allowed.

```
$ git merge origin/master
```

Resolve any conflicts and test the combined changes locally. Then push the complete private branch.

```
$ git push
```

Before creating the Pull Request, list the files that will differ from `master`:

```
$ git fetch origin
$ git diff --name-only origin/master...HEAD
```

## Create and merge a Pull Request ##

1. Confirm the local private branch contains the current `master` changes, then push it.
2. On GitHub, create a PR with the private branch as the source and `master` as the target.
3. Review the changes and request approval.
4. Merge the PR on GitHub only after approval.
5. Do not merge the private branch into local `master`.

Every merge to `master` in a normal GitHub repository requires a Pull Request.

#### Create a Pull Request ####
![](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/git_001.png)

#### Merge the Pull Request ####
![](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/git_002.png)

#### Confirm Merge ####
![](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/git_003.png)

## Update master after the Pull Request ##

After GitHub merges the PR, update your local `master`.

```
$ git checkout master
$ git pull --ff-only origin master
```

## Continue with the private branch ##

If you kept the private branch, switch back to it and merge the updated local `master` before making more changes.

```
$ git checkout <private-branch-name>
$ git merge master
```

Resolve any conflicts, if needed, then continue working and push the branch when ready.

Optionally delete the private branch after it is merged:

```
$ git branch -d <private-branch-name>
$ git push origin --delete <private-branch-name>
```

# Working with Wiki #

GitHub wikis are separate Git repositories. You can use private branches locally, but GitHub does not provide the normal Pull Request workflow for wiki repositories. Only changes pushed to the wiki's default branch are published.

```
$ git checkout master
$ git pull --ff-only origin master
$ git checkout -b <private-branch-name>

# Edit wiki pages
$ git status
$ git add <file>
$ git commit -m "Update wiki instructions"
$ git push --set-upstream origin <private-branch-name>
```

Review the branch before publishing it:

```
$ git fetch origin
$ git diff --name-only origin/master...HEAD
$ git diff origin/master...HEAD
```

After review, merge locally into the wiki's `master` branch and publish it:

```
$ git checkout master
$ git pull --ff-only origin master
$ git merge <private-branch-name>
$ git push origin master
```

For documentation that must use Pull Requests, store the Markdown in a normal GitHub repository, use the PR workflow there, and publish the approved content to the wiki afterward.

## Replace Git history ##

> **Warning:** This is an exceptional recovery or migration procedure. It replaces the visible history on `master` with one new commit and force-pushes it to GitHub. It can disrupt every existing clone, branch, pull request, and fork. Get approval and create a backup before continuing.

This procedure keeps the current working-tree files but removes their earlier Git history from `master`.

```bash
$ git status
$ git checkout --orphan temp_branch
$ git add -A
$ git commit -m "Replace repository history"
$ git branch -D master
$ git branch -m master
$ git push --force-with-lease origin master
```

Run it only from a clean working tree. `git add -A` stages every current file, and `git commit -m` creates the single replacement commit. `--force-with-lease` is safer than `--force` because it refuses to overwrite an unexpected remote change.

# Installing and configuring git #

```
$ brew install git
```

If you do not have an SSH key, see [SSH Key creation](https://github.com/rajivkanaujia/alphaworks/wiki/SSH-Key-creation-and-validation).

## Configure Git ##

Set the name and email used in commits.

```
$ git config --global user.name "Your Name"
$ git config --global user.email "you@example.com"
```

Test GitHub SSH access:

```
$ ssh -T git@github.com
```
