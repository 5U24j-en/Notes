Video: https://www.youtube.com/watch?v=zTjRZNkhiEU&t=4080s
Reference: https://git-scm.com/docs

**Git:**  git is a software
**Github:**  Is a service

**Git is a Version control system**
- Tracks files for changes

Terminology

- Repo: a folder

`git --version` - Response means the git software is intalled in your system

- `git status`
```bash
git status
fatal: not a git repository (or any of the parent directories): .git
```
	- Git is not initialized 
	- The folder is not tracked

- `git init`
```bash
git init
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint: 
hint: 	git config --global init.defaultBranch <name>
hint: 
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint: 
hint: 	git branch -m <name>
Initialized empty Git repository in /home/userx/Desktop/git_ref/.git/
```
	- The folder is now tracked
	- We have initialized git
	- We only run this one time
- `git init` - creates a hidden folder that keeps history of all the files and sub folders

- Lisiting the Hidden files 
```bash
ls -la
total 12
drwxrwxr-x 3 userx userx 4096 Sep 27 14:56 .
drwxrwxr-x 6 userx userx 4096 Sep 27 14:54 ..
drwxrwxr-x 7 userx userx 4096 Sep 27 14:50 .git
```

- Contents of .git file
```bash
branches  config  description  HEAD  hooks  info  objects  refs
```

- ### Git Flow 

![](../attachments/Pasted%20image%2020260927150209.png)

- Added new files `testone.txt` and `testtwo.txt`
- Files not tracked ( Not in staging area )
```bash
git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	testone.txt
	testtwo.txt

nothing added to commit but untracked files present (use "git add" to track)
```

-  `git add testone.txt`
```bash
git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   testone.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	testtwo.txt
```


**Unstaging file -- `git rm --cached testone.txt`**

- Commit
```bash
git commit -m "file one added"
[master (root-commit) 3bb1909] file one added
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 testone.txt
```

- Best practice  ( Atomic Commits )
	- Focused on One thing: Keep commits centric to one feature or one component or fix
	- Present Tense  - Give order to codebase

- #### `git config --global` 
	- Reference - https://docs.github.com/en/get-started/git-basics/setting-your-username-in-git
	- Setting a git username `git config --global user.name "5U24j"`
	- Setting email `git config --global user.email "abc@gmail.com"`

- Setting config to open Code Editor (VS Code) instead of VIM: `git config --global core.editor "code --wait"`

- ### `.gitignore`
	- Add file names that we need to ignore and should not be staged
	- These files are usually sensitive and contain information that should not be pushed
	- Example ( API key , etc )
	- We need to create this file with this name - `.gitignore`
	- `touch .gitignore`

- #### Git Ignore generator can be used to add important stuff we need ingore with respect to the framework

- #### Git config file location
	-  `cd` - Go to home directory of the system
	- `cat .gitconfig` - .gitconfig is the file where the config details are stored

![](../attachments/Pasted%20image%2020260927155743.png)

![](../attachments/Pasted%20image%2020260927160412.png)

- #### Git branches
- ![](../attachments/Pasted%20image%2020261004184003.png)

- We have Master branch
```bash
git status
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)****
```

- Create Index file
```bash
touch index.html
```

- Added content in Vs Code

- Git add and commit 
```bash
->git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	index.html

nothing added to commit but untracked files present (use "git add" to track)

->git add index.html

->git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   index.html
	
->git commit -m "add index file"
[master (root-commit) 9ca6d56] add index file
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 index.htm
```

- No branches yet
```bash
git branch 
* master
```

- Modified file
```bash
git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
```

- Add and commited Commited change
```bash
->git add index.html

->git commit -m "updating index.html (added 1 line)"
[master da682fd] updating index.html (added 1 line)
 1 file changed, 14 insertions(+)
```

-  Checking history
```bash
git log --oneline
da682fd (HEAD -> master) updating index.html (added 1 line)
9ca6d56 add index file
```

- Created a new branch `dev2-workload-v1`
```bash
git branch dev2-workload-v1
```

- Created a new file `lighthouse.html`
```bash
git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	lighthouse.html

nothing added to commit but untracked files present (use "git add" to track)
```

- Commited the new file
```bash
git commit -m "add lighthouse.html"
[master 36bd6aa] add lighthouse.html
 1 file changed, 125 insertions(+)
 create mode 100644 lighthouse.html
```

- CheckingLogs
```bash
git log --oneline
36bd6aa (HEAD -> master) add lighthouse.html
da682fd (dev2-workload-v1) updating index.html (added 1 line)
9ca6d56 add index file
```

-  Current Head
![](../attachments/Pasted%20image%2020261004191630.png)

-  1 Branches visible
![](../attachments/Pasted%20image%2020261004191713.png)

-  Git Graph
![](../attachments/Pasted%20image%2020261004191825.png)

- File structure when i am in `master` branch
![](../attachments/Pasted%20image%2020261004192257.png)
```bash
git branch  
  dev2-workload-v1
* master
```

- Git checkout to `dev2-workload-v1`  - ( moving to this branch ) 
```bash
->git checkout dev2-workload-v1
Switched to branch 'dev2-workload-v1'

->git branch
* dev2-workload-v1
  master
```
- ##### NOTE : Notice the astrix

- File Structure
	- We are the point before the branch was create 
	- index file was present the `dev2-workload-v1` branch existed
	- Rest files were only in `master branch` hence they are not in `dev2-workload-v1`
![](../attachments/Pasted%20image%2020261004192627.png)
![](../attachments/Pasted%20image%2020261004192749.png)

- Added new `coffee.html` file
![](../attachments/Pasted%20image%2020261004193135.png)

- Status
```bash
git status
On branch dev2-workload-v1
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	coffee.html

nothing added to commit but untracked files present (use "git add" to track)
```

- Git add and commit

```bash
git commit -m "add coffee.html"
[dev2-workload-v1 37a1435] add coffee.html
 1 file changed, 103 insertions(+)
 create mode 100644 coffee.html
```

- Git Graph on `dev2-workload-v1`
![](../attachments/Pasted%20image%2020261004193836.png)

- Switching branch to `master`
```bash
git checkout master
```
![](../attachments/Pasted%20image%2020261004193958.png)
- `Note how there is not coffee.html file`

- Git Graph
![](../attachments/Pasted%20image%2020261004194059.png)

- Git log in ` master ` branch
```bash
git log --oneline
36bd6aa (HEAD -> master) add lighthouse.html
da682fd updating index.html (added 1 line)
9ca6d56 add index file
```

- Git log in ` dev2-workload-v1`
```bash
git log --oneline
37a1435 (HEAD -> dev2-workload-v1) add coffee.html
da682fd updating index.html (added 1 line)
9ca6d56 add index file
```


- #### Git Merge
```bash

```