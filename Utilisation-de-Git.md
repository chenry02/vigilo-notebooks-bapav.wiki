## Introduction

Git is a distributed version control system that helps you track changes in your project. It allows collaboration with others and maintains a history of your project. Here's a quick guide to some essential Git commands.

## Main Git commands

### `git status`

The `git status` command shows the status of your working directory and staging area. It provides information on tracked and untracked files, as well as changes that are staged or unstaged.

```bash
git status
```

### `git add`

The git add command adds changes in your working directory to the staging area. This prepares them for the next commit.

```bash
git add <file>        # Add a specific file
git add .             # Add all changes
```

### `git reset`

The git reset command is used to unstage changes. It can unstage specific files or reset the entire staging area.

```bash
git reset <file>      # Unstage a specific file
git reset             # Unstage all changes
```

### `git commit -m`

The git commit command records changes to the repository. The -m flag allows you to add a commit message directly from the command line.

```bash
git commit -m "Your commit message"
```

### `git pull`

The git pull command fetches changes from a remote repository and merges them into your local branch.

```bash
git pull origin master  # Fetch and merge changes from the remote 'master' branch
```

### `git push`
The git push command uploads your local changes to a remote repository.

```bash
git push origin master  # Push changes to the remote 'master' branch
```

### `git clone`

The git clone command creates a copy of a remote repository on your local machine.

```bash
git clone <repository_url>  # Clone a remote repository to your local machine
```

## Staged and Unstaged Changes

Unstaged Changes: These are modifications made to files that Git is aware of, but they are not marked for the next commit. Use git status to see unstaged changes.

Staged Changes: After using git add, changes are staged. Staged changes are ready to be committed. Use git status to view staged changes.

## First use of a git repository

### In Linux

### In Windows


#### **Step 1: Install and launch SourceTree**

Install and open SourceTree. Follow the setup wizard if it's your first time.

#### **Step 2: Add a Remote Repository**

1. Click **New** (or the "+" sign) in the top left corner, then select **Clone from URL**.
2. A dialog appears for repository details.

#### **Step 3: Obtain the Repository's URL**

- Find the URL of the Git repository to clone (usually found on GitHub, GitLab, Bitbucket, etc.).
- On GitHub: Go to the repository page, click **Code**, and copy the URL under "Clone with HTTPS".

#### **Step 4: Clone the Repository**

1. **Source Path / URL**: Paste the repository URL.
2. **Destination Path**: Choose where to store the repository locally.
3. **Name**: Auto-filled based on the URL, but editable.
4. Click **Clone**.

#### **Step 5: Explore the Repository**

Once done, select the repository in the sidebar to view its contents.

#### **Additional Tips**

- **Fetching Updates**: Right-click the repository name > **Fetch from** > **Origin**.
- **Pulling Changes**: Right-click the repository name > **Pull from** > **Origin**.
- **Pushing Changes**: After committing, right-click the repository name > **Push to** > **Origin**.


### In Mac




## Conclusion

These commands form the foundation for using Git efficiently. Understanding how to stage and commit changes, as well as pulling and pushing from/to remote repositories, is crucial for effective collaboration and version control. Explore further Git functionalities as needed for your projects.