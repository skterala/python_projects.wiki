## **Git Useful Commands**

### **1. Git Configuration:**: Configure user details for the first time. 

* git config --global user.name "Full Name"
* git config --global user.email "youremailid@domain.com"

### **2. Initialize Git Repository:**: Initialize the new Git repository in the current directory.

* git init

### **3. Clone Repository:**: Clone existing remote repository. It copies a repository and its history to your local machine.

* git clone https://github.com/username/repository.git

### **4. Check the status:**: Shows which files added, modified, or deleted

* git status     # Full Status
* git status -s  # Short Status

### **5. Add files:**: Stage files to be committed.

* git add filename1 filename2 filename3
* git add .
* git add *.txt

### **6. Removing files:**: 

* git rm filename1 filename2 filename3 # Removes the files from working directory and staging area.
* git rm --cached filename1 # Removed from staging area only.

### **7. Renaming or moving files:**: 

* git mv oldfile.txt newfile.txt

### **8. Commit Changes:**: Commit the staged changes with message.

* git commit -m "Commit Message" 
* git commit  # Opens the default editor to type the long message.
* git commit -am "Commit Message" # Skip the staging area.

### **9. view Commit History:**: Shows the commit history with details like commit ID, date, author. 

* git log # Full History
* git log --oneline # Summary
* git log --reverse # Lists the commits from oldest to newest. 
* git log -3 # Shows the last 3 entries

### **10. view a specific commit:**: Shows the commit history with details like commit ID, date, author. 

* git show <'commit-hash'> # Shows a given commit
* git show HEAD # Show the last commit
* git show HEAD~2 # Two steps before the last commit
* git show HEAD:file.js # Shows the version of file.js stored in the last commit

### **11. Unstaging files (undoing git add):**: 

* git restore --staged file.js # Copies the last version of file.js from repo to index
* git restore file.js # Copies file.js from index to working directory
* git restore . # Discards all local changes (except untracked files)

### **12. Create and switch branches:**: To create and switch to a new branch. 

* git branch new_branch_name # To create the new branch
* git checkout new_branch_name # To switch to new branch
* git checkout -b new_branch_name # To create and checkout to new branch

### **13. List Branches:**: List all the branches in your repository

* git branch # Display all the local branches in the repository.
* git branch -a # To include remote branches in the list.

### **14. Merge Branches:**: Merge branch to another

* git checkout main # Switches to main branch
* git merge new_branch # Merge new branch into the main

### **15. Delete Branches:**: Delete the specific branch after merging, if necessary. 

* git branch -d branch_name

### **16. Push changes to remote:**: Push changes from your main branch to the remote repository origin. 

* git push origin main

### **17. Pull changes from remote:**: Fetches and merges changes from the main branch origin into your local branch. 

* git pull origin main

### **18. Fetch remote changes:**: Fetches remote changes without merging them. Download changes from the remote repository but doesn't automatically merge them.

* git fetch origin 

### **19. Create a Tag:**: Create a tag for a specific commit.

* git tag v1.0 #Tags the current commit with the name v1.0

### **20. List Tags:**: Shows all the tags in the repository.

* git tag  

### **21. Checkout a Tag:**: Checkout a specific tag.

* git checkout v1.0 # Checks out the v1.0 tag.

### **22. Undo changes:**: Undo changes before committing them.

* git checkout --file.txt # Discards changes in file.txt and restores it to the last committed state.

### **23. Revert a commit:**: Revert a specific.

* git revert <'commit-hash'> # Creates a new commit that undoes the changes of the specific commit.

### **24. Reset changes:**: Reset your repository to a specific commit, optionally removing the changes from working directory.

* git reset --hard <'commit-hash'> # --hard: Resets the working directory and index to the specific commit.
                                   # --soft: Only moves the HEAD pointer without changing the working directory.

### **25. Stash changes:**: Temporarily save changes that you are not ready to commit.

* git stash # Stashes changes that are not yet committed so you can work on other tasks.
* git stash apply # To apply the latest stashed changes.

### **26. Add a remote:**: Add a remote repository with the name origin.

* git remote add origin  https://github.com/username/repository.git

### **27. View remote repositories:**: List all the remote repositories associated with your repository.

* git remote -v

### **28. Remove remote repositories:**: Removes the origin remote from the repository.

* git remote remove origin

### **29. Show remote details:**: Displays information like fetch/push URLs and tracking branches for the remote repositories. 

* git remote show origin

### **30. Rebase Branches:**: Rebase one branch onto another.

* git checkout feature
* git rebase main # Reapplies the commits from feature branch on top of the main branch. 

### **31. Diff changes:**: Display the difference between working directory and the index (staged files).

* git diff # Shows unstaged changes. 
* git diff --staged # Shows staged changes. 
* git diff commit1 commit2 # To view the difference between commit1 and commit2.

### **32. Blame:**: Display who modified each line of a file and when

* git blame file1.txt

### **33. Reflog:**: View the history of the HEAD and branch tips.

* git reflog

### **34. Cherry picking:**: View the history of the HEAD and branch tips.

* git cherry-pick dad47ed # Applies the given commit on the current branch
 
