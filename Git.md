Where to begin with Git? To start, Git is a free version control system and is necessary for any programmer to learn. Interestingly enough, Git was created by Linus Torvalds to support another side-project of his: the Linux Kernel. Below is a bare-bones intro to using git for Charta. For a more in-depth tutorial, go <a href="https://git-scm.com/docs/gittutorial">here<a/>.

## Permissions

Reading or editing the Charta repository requires permissions, which you already have since you're reading this. Continue reading.

## Setup

Great! You can now access the repository after you set up git.

1. Install git on your machine
- Mac OS X: If you have `brew` installed, you can `brew install git` in your terminal. Otherwise, download <a href="https://brew.sh/">brew</a> first.
- Windows: <a href="https://git-scm.com/download/win">Download Git here</a>
- Linux: If you are on a Fedora, try `sudo dnf install git-all` in your terminal. If you are on a Debian-based distribution such as Ubuntu, try `sudo apt install git-all` in your terminal.

2. Clone/download the repository by using `git clone https://github.com/StanfordCS194/Team3.git` in your terminal. If you have an SSH key configured, you can use `git clone git@github.com:StanfordCS194/Team3.git` in your terminal. You're all set to begin work on this repository!

## Getting up-to-date

When a remote branch is updated, your local branch is not. Thus, it is necessary to fetch the latest changes. To do this, run `git pull origin <branch_name>`. Additionally, you can run `git pull --all` to update all branches. A good rule of thumb is to fetch the latest code whenever you start a new coding session.

## Branches

**Never work** on the main branch; always create a new branch and make changes there. To do this, run `git checkout -b <branch-name>`. Make sure the branch name makes sense to the changes made and that different branches do not have overlapping changes. Once you are done making changes, you can create a pull request. A team member will review the changes and approve or decline the request. 

**Again, do NOT commit straight to main; you must create PRs from another branch. The only exception (even then, a strong MAYBE) is when you are adding images for the Wiki page and if such a change is so minimal that it does not require other people's reviews.**

## Submitting changes

At Charta, our standard process of submitting changes is as follows: 

1. Add changes to individual files by using `git add --patch``. This will help prevent unintentionally committing files, like .DS_Store.

2. Commit the changes using `git commit -m <message>`. The message needs to make sense and be succinct.

3. Push the changes to remote using `git push origin. 

4. [OPTIONAL] If you are ready for the code to be merged, create a pull request on Github and a team member will approve or decline your request.
