When you want to work on an issue, create a branch on your local machine.
For example, if you're working on issue #1, then you might type
`git branch issue1`  
  
Then you need to ___checkout___ the branch. This means the branch becomes your current working branch. To do this, simply type `git checkout issue1`

This way, all changes for each issue are kept seperate, and will be merged into the main branch when the issue is fixed and tested.

Don't forget to add, commit and push regularly. To do this easily, type the following commands:
`git add --all`  
`git commit -m 'Your message here'`  
`git push origin issue1`

**_NEVER EVER PUSH TO MASTER_**

NOTES:
- It's important that you push to the branch you are currently working on. This updates the version of the branch stored online
- In order to add individual files, replace ___--all___ with the name(s) of files you want to add
- Ensure that your commit message is **informative**
- In order to check the status of the files in your branch, type `git status`. Files in red have not been added to your next commit, files in green have been.

# Setup
1. Create a directory for you to work on the project
2. In the terminal, navigate to this directory and run `git init`
3. Add the remote repository by typing `git remote add origin https://github.com/CompSci2k18/Arena.git`
4. Now update your local directory by typing `git pull origin master`
5. Next, type `git config --global user.name 'Your Username on GitHub'`
6. Followed by `git config --global user.email 'the email you signed up on GitHub with'` 


# Git command list
- `init` -> Set up a new local repository
- `clone` -> Allows you to copy another git repository
- `add` -> Add one or more files to staging
- `commit -m 'msg'` -> Commit any files to the HEAD of the branch, but not to the remote repo
- `push` -> Send changes to specified branch of the remote repo
- `status` -> List the files you've changed, marking staged files in green and unstaged in red
- `checkout` -> Change your local working branch
- `branch`
    - `branch` -> List all local branches
    - `branch -d <name>` -> Delete the local branch 'name'
    - `branch <name>` -> Create the local branch 'name'
- `pull` -> Pull changes from a remote branch into your current working branch

## There are more but these are the important ones