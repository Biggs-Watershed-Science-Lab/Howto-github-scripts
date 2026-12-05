# Howto-github-scripts

This README provides instructions on setting up new repositories, creating reproducible R in a repository, and cloning an existing repository.
Which instructions you use depend on what you are doing.
  
  If you are creating a new repository on your C drive, and there is an empty repo on github under an organization (e.g. ) the `Biggs-Watershed-Science-Lab` organization, then go to "CREATE A NEW GITHUB REPOSITORY", and Skip step 2.

  If there is already a repo on github and you'd like to clone it, skip to "CLONE AN EXISTING REPOSITORY".

  If you are creating an R project in a github repository on your C drive, then go to "CREATE A REPLICABLE R PROJECT".

# CREATE A NEW GITHUB REPOSITORY

## 1. Create the project folder on your C drive

Create a new folder on your local `C:` drive. For example:

```text
C:/Users/tbiggs/Research/mynewrepo
```

Create the directory structure needed for your project, such as:

```text
mynewrepo/
├── data/
│   ├── raw/
│   └── processed/
├── R/
├── output/
└── README.md
```

Create a `.gitignore` file in the root directory:

```text
.Rproj.user/
.Rhistory
.RData
.Ruserdata

# renv's installed package library
renv/library/
renv/staging/
renv/python/

# Temporary rendering files
*.aux
*.log
*.out
*.toc
```

## 2. Create the repository on GitHub

So far, the files are still on your C drive; nothing has been pushed to github online yet.
So, create a new repository in your own GitHub account, or, if the repo will reside in the `Biggs-Watershed-Science-Lab` organization, ask TBiggs to create one.

**For theses**, you should already have a repo in the `Biggs-Watershed-Science-Lab` organization.
For existing empty repos, you can skip to Option A or B below.

If you already created the project files on your local `C:` drive, create the new GitHub repository as an **empty repository**.

When creating a repository on GitHub in your student account (for projects **not** on Biggs-Watershed-Science-Lab or another organization):

- **Do not** select **Add a README file**.
- For **Add `.gitignore`**, select **None**. You already created a `.gitignore` file in your local project, and this will be pushed to the github repo.
- For **Choose a license**, select **None** for now.

This avoids GitHub creating files that are different from the files already in your local project. You will upload your existing local files, including your `.gitignore`, to GitHub in the steps below.

**Choose a name for the new GitHub repository.** (note that for repos on the Biggs-Watershed-Science -Lab organization, the repo name will be given by Tbiggs for consistency across project).  

The repository name becomes part of its URL. For example, a repository named `mynewrepo` in the `Biggs-Watershed-Science-Lab` organization will have the Git URL:

```text
https://github.com/Biggs-Watershed-Science-Lab/mynewrepo.git
```
## 3.  Connect the local git repository (on your C drive) to online GitHub.
### Option A: Connect using command-line Git

Open Git Bash and navigate to the project:

```bash
cd C:/Users/tbiggs/Research/mynewrepo
```

Initialize Git and make the first commit:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
```

Connect the local repository to GitHub:

```bash
git remote add origin https://github.com/Biggs-Watershed-Science-Lab/mynewrepo.git
```

Push the project to GitHub:

```bash
git push -u origin main
```

The `-u` establishes `origin/main` as the upstream branch. After this
first push, you can normally use simply:

```bash
git push
```

### Option B: Connect using RStudio

You can also use RStudio's Git interface instead of Git Bash.

First, open the `.Rproj` file for your project in RStudio.

If the **Git** tab does not appear in the upper-right panel, select:

**Tools > Project Options > Git/SVN**

and select **Git** as the version control system. You may need to restart RStudio.

#### Make the first commit

Open the **Git** tab in the upper-right panel.

1. Select the files you want to include in the first commit by checking the **Staged** boxes.
2. Click **Commit**.
3. Enter a commit message such as:

```text
Initial commit
```

4. Click **Commit**.


___________________________________________________________________________

# CREATE A REPLICABLE R PROJECT

These steps make an R project portable and reproducible so that another person can clone the project onto another computer and reproduce the analysis.

In the examples below, the project is located at:

```text
C:/Users/tbiggs/mynewrepo
```

Change this to the location and name of your own project.

## 1. Create an RStudio Project

In RStudio, select:

**File > New Project > Existing Directory**

and select your project folder.

This creates an `.Rproj` file in the project directory.

From now on, open the project using the `.Rproj` file rather than opening individual R scripts directly. This establishes the project folder as the root directory for your R project.

Note: You can create the .Rproj file at any time, even if you have already added scripts, data, or other files to the project folder. Creating the .Rproj file will not modify those existing files.

## 2. Use relative file paths

**Do not use absolute paths in your R scripts.**

For example, do not use:

```r
dat <- read.csv("C:/Users/tbiggs/mynewrepo/data/raw/rainfall.csv")
```

That code will only work if the project is stored in exactly that location. It will fail when another person clones the repository onto another computer.

Instead, use paths relative to the project root:

```r
dat <- read.csv("data/raw/rainfall.csv")
```

This works regardless of where the repository is located because RStudio treats the directory containing the `.Rproj` file as the project root.

For the same reason, **do not use `setwd()` in project scripts.**

A project might therefore contain:

```text
mynewrepo/
├── mynewrepo.Rproj
├── README.md
├── data/
│   ├── raw/
│   └── processed/
├── R/
├── output/
└── renv.lock
```

If you initate your R session by clicking on the Rproj file, then a script can access these files using paths such as:

```r
read.csv("data/raw/mydata.csv")
source("R/myfunctions.R")
```

These paths will continue to work when the repository is cloned onto another computer.

Alternatively, you can use the "here" package to establish that the root directory is the directory containing the Rproject.
So you would use 

```r
read.csv(here('data','raw','mydata.csv')
source(here'R','myfunctions.R')
```
This has the advantate that it won't accidentaly have the root directory as e.g. the R directory or other random directory.

When using Quarto or Rmarkdown document, the home document .qtr should also be in the same directory as the .Rproj file.

## 3. Create a reproducible R environment with `renv`

`renv` records the versions of R packages used by the project. This allows another person to recreate the package environment later.

In the RStudio Console, install `renv` if necessary:

```r
install.packages("renv")
```

Then initialize `renv`:

```r
renv::init()
```

This creates an `renv.lock` file that records the R packages and package versions used by the project.

As you install or remove packages during the project, periodically update the lockfile:

```r
renv::snapshot()
```

**Commit `renv.lock` to GitHub.**

Someone cloning the project onto another computer can recreate the package environment with:

```r
renv::restore()
```

---

# CLONE AN EXISTING REPOSITORY

To work on an existing GitHub project, **clone** the repository rather than manually creating a new Git repository.

## 1. Obtain GitHub access

If the repository is private, each student must:

1. Have a GitHub account.
2. Be added to the repository or an appropriate organization team.
3. Accept the GitHub invitation.

For this example, we will use:

```text
https://github.com/Biggs-Watershed-Science-Lab/Tijuana_estuary_Q_outlet
```

## 2. Clone the repository

### Option 1: Clone through RStudio

In RStudio:

1. Select **File > New Project**.
2. Select **Version Control**.
3. Select **Git**.
4. Enter the repository URL:

```text
https://github.com/Biggs-Watershed-Science-Lab/Tijuana_estuary_Q_outlet.git
```

5. Choose a **parent directory** on your computer.
6. Click **Create Project**.

For example, you might select:

```text
C:/Users/StudentName/Documents/GitHub/
```

RStudio/Git will create the repository directory inside this location.

**Do not create the project directory yourself before cloning.** Git will create it.

Avoid putting working Git repositories inside Google Drive, OneDrive, Dropbox, or another synchronized directory. Git is already responsible for synchronizing and versioning the project files, and having a second synchronization system operating on the same files can cause problems.

### Option 2: Clone using command-line Git

Open Git Bash or the RStudio Terminal.

First, navigate to the **parent directory** where you want the repository to be stored:

```bash
cd C:/Users/StudentName/Documents/GitHub
```

Then clone the repository:

```bash
git clone https://github.com/Biggs-Watershed-Science-Lab/Tijuana_estuary_Q_outlet.git
```

Git automatically:

- creates the project directory,
- downloads the project files,
- downloads the Git history,
- creates the local Git repository, and
- connects it to the GitHub repository as `origin`.

Therefore, **do not run `git init` or `git remote add origin` when cloning an existing repository.**

Then enter the newly created directory:

```bash
cd Tijuana_estuary_Q_outlet
```

If the repository contains an `.Rproj` file, open that file in RStudio.

## 3. Restore the R environment

After opening the project, restore the R packages recorded in `renv.lock`.

In the RStudio Console, run:

```r
renv::restore()
```

This installs the package versions recorded in `renv.lock`.

If `renv` itself is not available, first run:

```r
install.packages("renv")
renv::restore()
```

## 4. Confirm the GitHub connection

In the RStudio Terminal or Git Bash, run:

```bash
git remote -v
```

You should see something similar to:

```text
origin  https://github.com/Biggs-Watershed-Science-Lab/Tijuana_estuary_Q_outlet.git (fetch)
origin  https://github.com/Biggs-Watershed-Science-Lab/Tijuana_estuary_Q_outlet.git (push)
```

You do **not** need to run `git remote add origin`. Cloning configures this automatically.

## 5. Test that the project is reproducible

Before beginning new work, verify that the existing analysis runs on your computer.

A reproducible project should not depend on paths specific to the original author's computer, such as:

```r
read.csv("C:/Users/OriginalStudent/Documents/data/mydata.csv")
```

Instead, files within the repository should be referenced relative to the project root:

```r
read.csv("data/raw/mydata.csv")
```

After cloning the repository and running:

```r
renv::restore()
```

you should be able to restart R and run the analysis from beginning to end without manually recreating objects, changing working directories, or changing file paths.

---

# EVERYDAY WORKFLOW

Once the project has been set up, the normal Git workflow is:

1. **Pull** changes made by other collaborators.
2. Edit and save your files.
3. **Add** the files you want included in the next commit.
4. **Commit** the changes.
5. **Push** the commits to GitHub.

Using command-line Git:

```bash
git pull
git status
git add .
git commit -m "Describe the changes"
git push
```

Remember:

**edit → save → add → commit → push**

Saving changes a file on your computer. Committing records those changes in your local Git repository. Pushing sends those commits to GitHub.
