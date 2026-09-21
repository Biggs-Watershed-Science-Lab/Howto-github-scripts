# Howto-github-scripts

CREATE A NEW GITHUB REPO:
1.  Create new folder on your C: drive that will contain the repo on your C drive.
    I'll call that new folder "mynewrepo".
2.  Create directory structure within the new folder
   --data
     --raw
     --processed
   --R
   --output
3.  Create a .gitignore file in the new directory.  You can use Notepad to create this file. Save as ".gitignore" so it doesn't have a .txt file extension.  

gitignore contents (copy and paste this into the .gitignore file in Notepad):
    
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

4.  Create a github repository, which will link to the new repo you just created on your C drive.
  Do this either within github, linked to your own account, or ask TBiggs to create one on https://github.com/Biggs-Watershed-Science-Lab.
  This new github repo will have a url associated with it (e.g. https://github.com/Biggs-Watershed-Science-Lab/mynewrepo.git)

From here, you can either:  Use command-line git in a bash shell; implement git within Rstudio; or use Desktop Github.  Below I'll show the first two options.

Option 1:  Command-line git (my preferred option, since this will work outside of Rstudio also)
Open "Git bash" (search for it in the lower left search bar in windows)
Change directory to the new repo on your C drive:

cd C:/Users/tbiggs/Research/mynewrepo
git init
git add .
git commit -m "Initial commit with folders and gitignore file"
git branch -M main
git remote add origin https://github.com/Biggs-Watershed-Science-Lab/mynewrepo.git
git push -u origin main

Option 2:  Link to github in Rstudio
In Rstudio, Open the Git panel (upper right corner) and review the listed files.
Put a green check mark next to all files and folder for this first commit.
    Select "Commit" in the GUI.
Link the Rproject to the new repository:
     Chose the "Terminal" panel (upper left in Rstudio--this is just a bash shell within Rstudio).
     Type:
     
     git remote add origin https://github.com/Biggs-Watershed-Science-Lab/mynewrepo.git

Rename the local branch to main:
   git branch -M main
If there's already a README file on GitHub, you should pull it and compare with the current README file in the directory.
    git pull origin main --allow-unrelated-histories

A commit text file will appear; type some comment text ("my first git commit!), hit Esc, then :wq

Upload the project (push it to GitHub).  In Terminal or Git Bash shell, type:
      git push -u origin main
____________________________________________________________________

For later commits and changes:
   After making a change that you want to keep:
       In Rstudio Git panel, select the changed files.
       Click Commit with a message.
       Click Push
   
   Can also do this in the Terminal or Git Bash window:
     git add .
     git commit -m "Describe changes here"
     git push

   or
     git push --set-upstream origin master


___________________________________________________________________________
CREATE A REPLICABLE R PROJECT.
In your new folder (here, C:/Users/tbiggs/mynewrepo, change to your own directory).
1.  In Rstudio, create a new .Rproj file  (File > New > R project).
From now on, open the project using the .Rproj file rather than opening 
individual R scripts directly.  The folders will appear in Rstudio lower left panel.
2.  Create an renv.lock file:
    In Rstudio console:
      install.packages("renv")
    Then, in the R command window, initialize renv:

renv::init()

This creates an renv.lock file that records the R packages and package versions used by the project.
As you install or remove packages during the project, periodically update the lockfile:

renv::snapshot()

Someone cloning the project onto another computer can recreate the package environment with:

renv::restore()

Commit renv.lock to GitHub.
   
__________________________________________________________________________
CLONE AN EXISTING REPO:
To clone an existing GitHub project to work on it:

1. Obtain GitHub access

Because the repository is private, each student must:

Have a GitHub account.
Be added to the repository or an appropriate organization team.
Accept the GitHub invitation.

Repository:
For this examlple I'll use an existing repository:
https://github.com/Biggs-Watershed-Science-Lab/Tijuana_estuary_Q_outlet_2026_03

Option 1: Clone through RStudio
In RStudio:
1  Select File → New Project.
2  Select Version Control.
3  Select Git.
4  Enter this repository URL:  https://github.com/Biggs-Watershed-Science-Lab/Tijuana_estuary_Q_outlet
5  Choose a parent directory on the computer.
6  Click Create Project.

Students should clone into a normal local directory, such as:

C:/Users/StudentName/Documents/GitHub/

I would avoid putting the working repository inside Google Drive, OneDrive, or another synchronized folder because Git and cloud synchronization can interfere with each other.

Option 2: Clone using command line git
     1.  Create a folder to contain the project.
     3.  Open a bash terminal, either in Rstudio or Git Bash.
     4.  In the bash terminal:
	git init
	git remote add origin https://github.com/Biggs-Watershed-Science-Lab/Tijuana_estuary_Q_outlet.git
	git fetch origin
    git pull origin main --allow-unrelated-histories

3.  Restore the R environment (packages, etc)
After the project opens, R may recognize renv automatically. In the Rstudio Console window (lower left) Run:
renv::restore()

This installs the package versions recorded in renv.lock.

If renv itself is unavailable:
install.packages("renv")
renv::restore()

4. Confirm the project connection

In the RStudio Terminal:

git remote -v

It should show the repository for both fetch and push:

origin  https://github.com/Biggs-Watershed-Science-Lab/Tijuana_estuary_Q_outlet.git (fetch)
origin  https://github.com/Biggs-Watershed-Science-Lab/Tijuana_estuary_Q_outlet.git (push)

You do not need to run git remote add origin; cloning configures it automatically.

