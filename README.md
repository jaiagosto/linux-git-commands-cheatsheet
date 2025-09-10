# Linux & Git Cheat Sheet

## Commands
1. 'ls'- list contents
2. 'more'- view contents 
3. 'mkdir'- make directory
4. 'mv'- move/rename
5. 'cd'- change directory
6. 'pwd'- print working directory
7. 'rm'- remove
8. 'cp'- copy
9. 'touch'- create empty file
10. 'git init'- initialize new git repo
11. 'git clone'- clone an existing repo
12. 'git status'- current status of repo
13. 'git commit'- save changes
14. 'git merge'- merge branches
15. 'git branch'- list branches

---

### 1) 'ls'- list contents
**What it does:** Lists files and directories in the current directory. 
**Example.**
'''bash 
ls

Output: file1 file2 file3

### 2) 'more'- view contents
**What it does:** Used to view the contents of a file.
**Example:**
'''bash
more

Output: to see the contents of "file1" you would type "more file1" 

### 3) 'mkdir'- make directory
**What it does:** Creates a new directory.
**Example:** 
'''bash
mkdir

Output:"mkdir files" creates a new directory named "files" 

### 4) 'mv'-move/rename
**What it does:** Moves/renames files and directories.
**Example:**
'''bash
mv

Output: "mv file1 file4" renames "file1" to "file4"
        "mvfile1 files" moves "file1" to the "files" directory

### 5) 'cd'- change directory
**What it does:** Changes the directory.
**Example:**
'''bash
cd

Output: currently in "file1", "cd file2" will change the current directory to file2

### 6) 'pwd'- print working directory
**What it does:** Displays the current working directory.
**Example:**
'''bash
pwd

Output: /home/files/file1

### 7) 'rm'- remove
**What it does:** Removes files and directories.
**Example:**
'''bash
rm

Output: "rm file1" deletes file1

### 8) 'cp'- copy
**What it does:** Copies files and directories. 
**Example:**
'''bash
cp

Output: "cp file2 files" copies file2 to files

### 9) 'touch'- create empty file
**What it does:** Creates an empty file or updates file timestamps.
**Example:**
'''bash
touch

Output: "touch file4" creates an empty file named file4

### 10) 'git init'- initialize new git repo
**What it does:** A one time command used during the initial setup of a new repository.
**Example**
'''bash
git init

Output: .git

### 11) 'git clone'- clone an existing repo
**What it does:** Copies a remote Git repository to your local machine.
**Example**
'''bash
git clone

Output: "git clone https://github.com/jaiagosto/files.git" will create a copy of the repository in a directory named files

### 12) 'git status'- current status of repo
**What it does:** Shows the current status of your repository.
**Example:** 
'''bash
git status

Output: On branch master
        nothing to commit, working tree clean 

### 13) 'git commit'- save changes
**What it does:** Creates a new commit with the changes in the staging area.
**Example:**
'''bash
git commit 

Output: git commit -m"Add pwd command with example"

### 14) 'git merge'- merge branches
**What it does:** Merges another branch into the current branch.
**Example:**
'''bash
git merge

Output: git switch main
        git merge cmd-01-ls

### 15) 'git branch'- list branches
**What it does:** Lists all branches in the repository.
**Example:**
'''bash
git branch

Output: cmd-01-ls cmd-02-more cmd-03-mkdir


