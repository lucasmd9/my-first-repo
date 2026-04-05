# Git Mini Exo – Answers

## Part 1: Setup & config

### Check the Git version

```bash
git --version
```

### Configure Git username

```bash
git config --global user.name "Your Name"
```

### Configure Git email

```bash
git config --global user.email "youremail@example.com"
```

---

## Part 2: Create Your First Repository

### Create a folder called `my-first-repo`

```bash
mkdir my-first-repo
```

### Navigate into that folder

```bash
cd my-first-repo
```

### Initialize a Git repository

```bash
git init
```

### Create a file called `readme.txt`

```bash
touch readme.txt
```

On Windows Command Prompt, you can also use:

```cmd
type nul > readme.txt
```

---

## Part 3: Your First Commit

### What command shows you the current state of your repository?

```bash
git status
```

### What command stages `readme.txt` for commit?

```bash
git add readme.txt
```

### What command commits with the message `"Add readme file"`?

```bash
git commit -m "Add readme file"
```

### What command shows your commit history?

```bash
git log
```

---

## Part 4: Make Changes

### Edit `readme.txt` and add a new line of text

Example of text added:

```txt
This is my first Git repository.
```

### What does `git status` show now? Describe in your own words.

`git status` shows that `readme.txt` has been modified, but the changes have not been staged yet.

### Stage and commit your changes with an appropriate message

```bash
git add readme.txt
git commit -m "Update readme.txt"
```

### How many commits do you have now?

I now have **2 commits**.

---

## Part 5: Exploration

### `git diff`

```bash
git diff
```

This command shows the differences between the current version of the files and the last staged or committed version.

### `git log --oneline`

```bash
git log --oneline
```

This command shows the commit history in a shorter format, with one line per commit.

---

## Part 6: Working with Branches

### What command lists all branches in your repository?

```bash
git branch
```

### What command creates a new branch called `feature-script`?

```bash
git branch feature-script
```

### What command switches to the `feature-script` branch?

```bash
git checkout feature-script
```

### What single command creates and switches to a new branch called `dev`?

```bash
git checkout -b dev
```

### Switch back to the `feature-script` branch

```bash
git checkout feature-script
```

### Verify you are on the correct branch

```bash
git branch
```

The current branch is marked with a `*`.

---

## Part 7: Create a Bash Script on a Branch

### Make sure you are on the `feature-script` branch

```bash
git checkout feature-script
```

### Create a new file called `install.sh`

```bash
touch install.sh
```

### Add the following content to your script

```bash
#!/bin/bash
echo "Starting installation..."
sudo apt update
sudo apt install -y curl
echo "Installation complete!"
```

### Make the script executable

```bash
chmod +x install.sh
```

### Stage and commit your script with the message `"Add install script"`

```bash
git add install.sh
git commit -m "Add install script"
```

### Check your commit history on this branch

```bash
git log --oneline
```

---

## Part 8: Merge Branches

### Switch back to the `main` branch

```bash
git checkout main
```

### List the files in your directory. Is `install.sh` present? Why or why not?

```bash
ls
```

No, `install.sh` is not present yet because it was created on the `feature-script` branch and has not been merged into `main`.

### What command merges `feature-script` into `main`?

```bash
git merge feature-script
```

### List the files again. What changed?

```bash
ls
```

After the merge, `install.sh` appears because the changes from `feature-script` have been merged into `main`.

### Check your commit history. What do you observe?

```bash
git log --oneline
```

I can see that the commit from the `feature-script` branch now appears in the history of the `main` branch.

### What command deletes the `feature-script` branch after merging?

```bash
git branch -d feature-script
```

---

## Part 9: Push to GitHub

### Go to GitHub and create a new repository called `my-first-repo`

This step is done directly on GitHub.

### Do not initialize it with a README

This avoids conflicts with the local repository.

### What command links your local repo to GitHub?

```bash
git remote add origin https://github.com/YOUR-USERNAME/my-first-repo.git
```

### What command pushes your commits to GitHub?

```bash
git push -u origin main
```

### Refresh your GitHub page. What do you see?

After refreshing the GitHub page, I can see my files, my commit history, and the content of the repository online.

---

## Part 10: Delete and Clone

### Navigate out of your project folder

```bash
cd ..
```

### What command deletes the local repository folder?

```bash
rm -rf my-first-repo
```

On Windows Command Prompt:

```cmd
rmdir /s /q my-first-repo
```

### What command clones your repository from GitHub?

```bash
git clone https://github.com/YOUR-USERNAME/my-first-repo.git
```

### Navigate into the cloned folder and verify your files are there

```bash
cd my-first-repo
ls
```

I can see that the files are present in the cloned repository.

---

## Part 11: Full Workflow Practice

### Delete your local folder

```bash
rm -rf bash-installer
```

### Delete the repository on GitHub

This step is done directly from the repository settings on GitHub.

### Create a new folder called `bash-installer`

```bash
mkdir bash-installer
cd bash-installer
```

### Initialize Git

```bash
git init
```

### Create a `README.md` on the `main` branch explaining what the project is

```bash
touch README.md
```

Example content:

```md
# Bash Installer

This project contains a simple Bash installation script.
```

### Commit the README

```bash
git add README.md
git commit -m "Add project README"
```

### Create a branch called `feature-install`

```bash
git checkout -b feature-install
```

### On this branch, add the installation script to the repository

```bash
touch install.sh
```

Script content:

```bash
#!/bin/bash
echo "Starting installation..."
sudo apt update
sudo apt install -y curl
echo "Installation complete!"
```

### Commit the script

```bash
git add install.sh
git commit -m "Add installation script"
```

### Switch back to `main`

```bash
git checkout main
```

### Merge `feature-install` into `main`

```bash
git merge feature-install
```

### Delete the feature branch

```bash
git branch -d feature-install
```

### Create a new GitHub repository

This step is done on GitHub.

### Push your code to GitHub

```bash
git remote add origin https://github.com/YOUR-USERNAME/bash-installer.git
git push -u origin main
```

---

## Reflection Questions

### Why is version control useful?

Version control is useful because it keeps track of changes, lets you go back to earlier versions, and makes collaboration much easier.

### What is the difference between staging and committing?

Staging means selecting the changes you want to include in the next commit. Committing means saving those staged changes in the Git history.

### When should you make a commit?

You should make a commit after completing a small but meaningful change.

### What is the difference between `git init` and `git clone`?

`git init` creates a new local Git repository from scratch, while `git clone` copies an existing repository from a remote source such as GitHub.

### Why should you write good commit messages?

Good commit messages make the history easier to read and help explain what was changed.

### What is the purpose of using branches?

Branches let you work on new features or changes without affecting the main version of the project.

### When would you create a new branch instead of working on `main`?

You would create a new branch when working on a new feature, fixing a bug, or testing something, so that the `main` branch stays clean and stable.

