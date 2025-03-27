For this project will be following [GITHUB FLOW](https://docs.github.com/en/get-started/using-github/github-flow) strategy

# Branch Naming Conventions
**Use `feature/your-feature` for new features.**



## Setting Up Your Local Repository
Before you start, ensure your local repository is up to date.

Clone the repository (only needed once)

`git clone <repository-url>`

Move into the project folder

`cd <repository-name>`

Pull the latest changes from main

`git pull origin main`

## Creating a New Branch
All work should be done in a branch, never directly in `main`.

Always start from the latest main branch

`git checkout main`

`git pull origin main`

Create a new branch for your work

`git checkout -b your-branch-name`







## Making Changes & Committing
After making changes to files, commit your work.

Check modified files

`git status`

Add files to the commit

`git add .`

Commit with a clear message

`git commit -m "Add: Short but descriptive commit message"`


## Viewing Local & Remote Branches

Check your local and remote branches.

Show local branches

`git branch`

Show remote branches

`git branch -r`


## Pushing Your Branch to GitHub
After committing, push your branch to GitHub.

`git push origin your-branch-name`


## Creating a Pull Request (PR)
* Go to GitHub → Your Repository
* Click on the "Pull Requests" tab.
* Click "New Pull Request".
* Select your branch as the source and main as the target.
* Write a clear title and description.
* Click "Create Pull Request" and request a review.

## Code Review & Merging
* Wait for at least one approval.
* Once approved, click "Merge Pull Request".
* Click "Delete branch" after merging.

## Updating Your Local Repo After Merging

After your branch is merged, update your local repo

Switch to main

`git checkout main`

Pull the latest changes

`git pull origin main`

Delete the old branch locally

`git branch -d your-branch-name`


## Fetching Latest Changes Regularly
To keep your repo clean and up to date

Fetch updates from GitHub

`git fetch --prune`

Pull the latest changes from main

`git pull origin main`

## Handling Merge Conflicts
If you get a conflict when merging, follow these steps

Switch to main and pull latest changes

`git checkout main`

`git pull origin main`

Switch back to your branch

`git checkout your-branch-name`

Merge main into your branch

`git merge main`

If conflicts appear:
Open the conflicting files.
Fix the conflicting sections (
<<<<<<<
,
=======, >>>>>>>).

Stage the fixed files

`git add <file-name>`

Complete the merge

`git commit -m "Fix: Resolved merge conflicts"`

Push your changes

`git push origin your-branch-name`

Golden Rules
* Never work directly in main
* Always use branches.
* Always pull before starting a new branch – Prevents conflicts.
* Keep PRs small – Easier to review and merge.
* Always delete old branches after merging – Keeps things clean. 
