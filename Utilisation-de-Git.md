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

#### Step 1: Open Terminal

Open the Terminal application on your Linux system. You can usually find it in your applications menu or launch it using a shortcut, often `Ctrl + Alt + T`.

#### Step 2: Install Git (If Not Already Installed)

Before you start, ensure that Git is installed on your system. You can check if Git is installed and its version by typing:

```bash
git --version
```

If Git is not installed, you can install it using your distribution's package manager. For Debian/Ubuntu-based systems, use:

```bash
sudo apt update
sudo apt install git
```

For Fedora:

```bash
sudo dnf install git
```

For CentOS:

```bash
sudo yum install git
```

#### Step 3: Configure Git (If Not Already Configured)

It's a good practice to configure Git with your username and email address if you haven't done so already. Replace `Your Name` and `your_email@example.com` with your information:

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

#### Step 4: Navigate to Your Project Directory

Choose where you want to clone the repository and use the `cd` command to navigate to that directory. For example, to change to the Documents directory, you would use:

```bash
cd ~/Documents
```

#### Step 5: Clone the Repository

Obtain the URL of the Git repository you wish to clone. This URL is provided on the repository's page on platforms like GitHub, GitLab, or Bitbucket.

To clone the repository, use:

```bash
git clone <repository-url>
```

Replace `<repository-url>` with the actual URL of the repository. For example:

```bash
git clone https://github.com/exampleuser/example-repo.git
```

Wait for the cloning process to complete.

#### Step 6: Navigate to the Repository Directory

After cloning, navigate into the newly created directory (which has the same name as the repository by default) using:

```bash
cd example-repo
```

Replace `example-repo` with the name of your repository.

#### Step 7: Explore Your Repository

You can now start exploring the repository. Use `ls` to list files and directories, and `git log` to view the commit history.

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

Note that you can also use SourceTree in Mac. In this case, please refer to the Windows part of the tutorial. 

#### Step 1: Open Terminal and install git

Open the Terminal application on your Mac. You can find it in the `/Applications/Utilities/` folder, or you can search for it using Spotlight (`Cmd + Space`) and install git if not installed already using `brew install git`

#### Step 2: Configure Git (If Not Already Configured)

Before you clone a repository for the first time, make sure Git is configured with your user name and email address. Run the following commands, replacing `Your Name` and `your_email@example.com` with your information:

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

#### Step 3: Navigate to Your Project Directory

Decide where you want to clone the repository on your local machine. Use the `cd` (change directory) command to navigate to your desired directory. For example, to change to the Documents directory, you would use:

```bash
cd ~/Documents
```

#### Step 4: Clone the Repository

First, you need the URL of the Git repository you wish to clone. This is usually provided on the repository's page on platforms like GitHub, GitLab, or Bitbucket.

1. Once you have the repository URL, use the following command to clone it:

```bash
git clone <repository-url>
```

Replace `<repository-url>` with the actual URL of the repository. For example:

```bash
git clone https://github.com/exampleuser/example-repo.git
```

2. Press Enter. Git will start cloning the repository to your specified directory. Wait until the process is complete.

#### Step 5: Navigate to the Repository

Once the cloning process is complete, navigate to the newly created directory (which has the same name as the repository by default) using the `cd` command:

```bash
cd example-repo
```

Replace `example-repo` with the name of your repository.

#### Step 6: Explore the Repository

Now that you have cloned the repository, you can start exploring its contents. Use commands like `ls` to list files and directories, and `git log` to see the commit history.




## Conclusion

These commands form the foundation for using Git efficiently. Understanding how to stage and commit changes, as well as pulling and pushing from/to remote repositories, is crucial for effective collaboration and version control. Explore further Git functionalities as needed for your projects.