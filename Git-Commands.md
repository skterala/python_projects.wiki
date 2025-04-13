## **Git Useful Commands**

### **1. Git Configuration:**: Configure user details for the first time. 

* git config --global user.name "Full Name"
* git config --global user.email "youremailid@domain.com"

### **2. Initialize Git Repository:**: Initialize the new Git repository in the current directory.

* git init

### **3. Clone Repository:**: Clone existing remote repository. It copies a repository and its history to your local machine.

* git clone https://github.com/username/repository.git

### **4. Check the status:**: Shows which files added, modified, or deleted

* git status

### **5. Add files:**: Stage files to be committed.

* git add filename1 filename2 filename3
* git add .

### **6. Commit Changes:**: Commit the staged changes with message.

* git commit -m "Commit Message" 

### **7. view Commit History:**: Shows the commit history with details like commit ID, date, author. 

* git log

### **8. view a specific commit:**: Shows the commit history with details like commit ID, date, author. 

* git show <commit-hash>