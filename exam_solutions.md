# **Ubuntu Linux Command Line & Git Exam**

This exam tests practical Ubuntu terminal skills, progressing from basic commands to advanced Linux administration, file permissions, Git workflows, and troubleshooting.

The emphasis is on understanding commands and solving real-world engineering problems rather than memorizing syntax.

**Instructions:** Write the actual terminal command for every practical question. Multiple commands are allowed unless otherwise specified. For troubleshooting questions, explain the cause and provide a solution.

Use a temporary workspace for practical testing. Do not experiment with destructive commands or permission changes on system directories or important repositories.

## **Section A — Basic Linux commands**

10 questions · 10 marks

**Q1.** Display your current working directory.

bash
pwd

**Q2.** List all files in the current directory, including hidden files, with their permissions, sizes and ownership.

```bash
ls -la
```
**Q3.** Create the following directory structure using a single command.

robot\_ws/  
&nbsp;&nbsp;&nbsp;&nbsp;├── src/  
&nbsp;&nbsp;&nbsp;&nbsp;│   ├── navigation/  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── localization/  
&nbsp;&nbsp;&nbsp;&nbsp;├── config/  
&nbsp;&nbsp;&nbsp;&nbsp;└── logs/

```bash
mkdir -p robot_ws/src/{navigation,localization} robot_ws/{config,logs}
```

**Q4.** Create three empty files using a single command:

- `main.cpp`  
- `config.yaml`  
- `README.md`

```bash
touch main.cpp config.yaml README.md
```

**Q5.** Copy the entire `robot_ws` directory into a directory called `backup`.

```bash
cp -r robot_ws backup
```

**Q6.** Rename `config.yaml` to `robot_config.yaml`.

**Q7.** Display the last 20 lines of `system.log`.

**Q8.** Display the absolute path of the Python 3 executable that your shell would run.

**Q9.** What is the difference between these commands?

```
cd /
cd ~
cd ..
cd -
```

**Q10.** Display the manual and usage information for the `chmod` command.

## **Section B — Intermediate Linux commands**

10 questions · 15 marks

**Q11.** Find all `.cpp` files inside your home directory, including its subdirectories.

**Q12.** Search recursively for the word `ERROR` inside all `.log` files in a directory, ignoring case.

**Q13.** Count the number of lines containing `WARNING` in `robot.log`.

**Q14.** Explain the difference between:

```
echo "Robot started" > robot.log
echo "Robot started" >> robot.log
```

**Q15.** Execute a command and save its standard output and standard error into two separate files.

```
python3 navigation.py
```

Expected output files:

`output.log` and `errors.log`

**Q18.** Display the available disk space and the total size of the `robot_ws` directory in human-readable format.

**Q19.** Compress the `robot_ws` directory into `robot_backup.tar.gz`, then write the command to extract it.

**Q20.** Explain the purpose of each symbol and give an example.

| Symbol | Purpose |
| :---- | :---- |
| `\|` | ? |
| `&&` | ? |
| `\|\|` | ? |
| `&` | ? |
| `*` | ? |
| `$` | ? |

## **Section C — Advanced Linux commands**

10 questions · 20 marks

**Q21. Finding large files**

Find all regular files larger than 500 MB inside `/home` and display their paths without displaying permission-denied errors.

**Q22. Advanced filtering**

You have the following file, `robots.txt`:

```
robot1,active,80
robot2,inactive,30
robot3,active,95
robot4,active,65
robot5,inactive,20
```

Using terminal commands, display only the names of active robots whose battery level is greater than 70\.

Expected output:

```
robot1
robot3
```

**Q25. Symbolic and hard links**

Consider:

```
touch original.txt
ln original.txt hardlink.txt
ln -s original.txt symlink.txt
rm original.txt
```

Which links will still work after deleting the original file? Explain why and describe the relationship between links and inodes.

**Q26. Network troubleshooting**

A ROS 2 application cannot communicate with another computer on the same network.

Write commands to check the local IP address, network interfaces, remote host connectivity, routing table and listening TCP/UDP ports.

**Q27. Find and delete**

Write a command to find all `.log` files older than seven days inside `~/robot_ws/logs`.

First display the matching files, then write a separate command to delete them.

**Q28. System resources**

Your Ubuntu computer becomes extremely slow while running Gazebo.

Write commands to identify:

- CPU consumption per process.  
- RAM consumption per process.  
- Available memory.  
- GPU utilization (NVIDIA).  
- Disk usage.  
- The five processes consuming the most memory.

**Q29. Bash scripting**

Write a Bash script that checks whether a directory called `robot_ws` exists in the current working directory.

If it exists, create a compressed backup containing the current date in its filename. Otherwise, print an error message and return a nonzero exit status.

**Q30. Command analysis**

Explain every component of this command and its final output:

```
ps aux | sort -nrk 3 | head -n 5
```

How would you modify it to sort by memory usage instead of CPU usage?

## **Section D — Linux permissions and ownership**

Very hard

10 questions · 25 marks

**Q31. Understanding permissions**

You execute `ls -l` and obtain:

\-rwxr-x---

Owner

# **rwx**

Value \= ?

Group

# **r-x**

Value \= ?

Others

# **\---**

Value \= ?

Owner: ahmed · Group: robotics · File: launch.sh

Answer the following:

a. What does each permission mean?

b. Can a member of the `robotics` group modify the file?

c. Can another user outside the group execute it?

d. What is the numerical representation of these permissions?

**Q32. Permission conversion**

Complete the following table.

| Numeric permission | Symbolic permission |
| :---- | :---- |
| `755` | ? |
| `644` | ? |
| `700` | ? |
| `640` | ? |
| ? | `rwxrwx---` |
| ? | `rw-r-----` |
| ? | `r-xr-xr-x` |
| ? | `rw-------` |

**Q33. Setting specific permissions**

A file called `controller.py` must have the following permissions:

| User | Read | Write | Execute |
| :---- | :---- | :---- | :---- |
| Owner | Yes | Yes | Yes |
| Group | Yes | No | Yes |
| Others | Yes | No | No |

Write two commands to achieve this:

a. Using numerical permissions.

b. Using symbolic permissions.

**Q34. Modifying existing permissions**

A file currently has permission `644`.

Without using numerical permissions:

a. Add execute permission to the owner.

b. Remove read permission from others.

c. Add write permission to the group.

d. What is the final numerical permission after all three operations?

**Q35. Ownership and groups**

A directory has the following ownership:

```
drwxr-x--- root root robot_ws
```

You have a user called `developer` and a group called `robotics`.

Write commands to:

a. Change the owner to `developer`.

b. Change the group to `robotics`.

c. Apply ownership changes recursively.

d. Add `developer` to the `robotics` group without removing existing group memberships.

e. Verify that the user belongs to the group.

**Q36. Directory permissions**

Consider the following directory:

```
drwxr--r-- ahmed robotics workspace
```

A member of the `robotics` group attempts to execute:

```
cd workspace
```

They receive:

```
Permission denied
```

Explain why this happens even though they have read permission.

Explain what read, write and execute permissions mean for a directory compared with a regular file.

**Q37. Recursive permission challenge**

You have the following project:

robot\_ws/  
&nbsp;&nbsp;&nbsp;&nbsp;├── src/  
&nbsp;&nbsp;&nbsp;&nbsp;│   ├── main.cpp  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── controller.cpp  
&nbsp;&nbsp;&nbsp;&nbsp;├── config/  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── params.yaml  
&nbsp;&nbsp;&nbsp;&nbsp;└── scripts/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── start.sh  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── stop.sh

Configure permissions according to these requirements:

| Type | Required permission |
| :---- | :---- |
| All directories | `755` |
| Regular non-script files | `644` |
| Shell scripts | `755` |

Write commands that work regardless of how many nested directories or files exist.

Why would the following command be inappropriate?

```
chmod -R 755 robot_ws
```

**Q38. Understanding umask**

A user executes:

```
umask 027
touch test.txt
mkdir test_dir
```

Assuming normal file creation modes and no inherited ACLs:

a. What is the permission of `test.txt`?

b. What is the permission of `test_dir`?

c. Why are the permissions different?

d. How would you configure the default permissions so that only the owner has access?

**Q39. Special permissions**

Explain the following special Linux permissions:

| Permission | Numeric value | Purpose |
| :---- | :---- | :---- |
| SUID | `4000` | ? |
| SGID | `2000` | ? |
| Sticky bit | `1000` | ? |

Then explain these permission outputs:

```
-rwsr-xr-x
drwxrwsr-x
drwxrwxrwt
```

Why does `/tmp` normally have the sticky bit enabled?

**Q40. Shared engineering workspace**

You are managing a robotics engineering team.

There are three users:

`ahmed`, `omar`, `sara`

Create a shared directory:

```
/opt/robot_project
```

Requirements:

- All three users belong to the `robotics` group.  
- All three can read, create and modify ordinary shared project files.  
- Other users cannot access the directory.  
- Newly created files inherit the `robotics` group.  
- Newly created ordinary files are group-writable by default.  
- New subdirectories remain accessible to the team.

Write all required administration commands. Consider ownership, SGID and default ACLs.

## **Section E — Git and real-world troubleshooting**

10 questions · 30 marks

**Q41. Git fundamentals**

Explain the differences between the following four areas.

**Working directory**

Which Git command?

**Staging area**

Which Git command?

**Local repository**

Which Git command?

**Remote repository**

Write the commands required to transfer changes from the working directory to the remote repository.

**Q42. Git repository setup**

You have an existing project in `~/robot_ws`.

Write commands to:

a. Initialize a Git repository.

b. Configure your Git username and email.

c. Stage all files.

d. Create your first commit.

e. Rename the current branch to `main`.

f. Connect it to a remote GitHub repository.

g. Push the branch and configure upstream tracking.

**Q43. git checkout main**

**git merge feature/localization**

**git push origin main**

**git branch \-d feature/localizationgit checkout main**

**git merge feature/localization**

**git push origin main**

**git branch \-d feature/localization**

Your repository contains a `main` branch.

Create a new branch called `feature/localization`, switch to it, commit your changes, push it to GitHub and then merge it into `main` locally.

Finally, delete the local feature branch.

**Q44. Git merge conflicts**

Two engineers modify the same line in `controller.cpp`.

Git produces:

```
<<<<<<< HEAD
double max_speed = 1.0;
=======
double max_speed = 2.0;
>>>>>>> feature/navigation
```

Explain:

a. What happened?

b. What does `HEAD` represent here?

c. How do you resolve the conflict if the correct value is `1.5`?

d. What commands complete the merge?

e. How can you abort the merge before completing it?

**Q45. Git reset and revert**

Consider the following commit history:

Explain what happens to the commit history, staging area and working directory when executing each command independently:

```
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert HEAD
```

Which approach is preferable when commit D has already been pushed to a shared branch? Why?

**Q46. Git stash**

You are working on `feature/slam`. Your changes are incomplete and include untracked files.

Your team leader asks you to immediately fix a bug on `main`.

Write a Git workflow that temporarily saves your current work, switches branches, fixes and commits the bug, returns to your original branch and restores your unfinished work.

Explain the difference between:

```
git stash apply
git stash pop
```

**Q47. Git merge vs rebase**

Consider the following commit history:

Draw the resulting commit history for each scenario independently, starting from the diagram above.

Scenario A:

```
git switch main
git merge feature
```

Scenario B:

```
git switch feature
git rebase main
```

Explain which approach rewrites commit history and why rebasing a shared branch can cause problems.

**Q48. GitHub authentication and permissions**

You attempt to push to a company repository:

```
git push origin feature/navigation
```

You receive:

```
remote: Permission to company/robotics.git
denied to developer.

fatal: unable to access repository:
The requested URL returned error: 403
```

Answer the following:

a. What are the possible causes of this error?

b. What is the difference between authentication and authorization?

c. How can you verify the configured remote URL?

d. Can you use your GitHub account password to authenticate Git operations over HTTPS?

e. How would you configure authentication using a personal access token or SSH?

f. Does successful authentication automatically give you write access to the repository?

g. Would executing `sudo git push` solve this problem? Explain.

**Q49. Recovering lost commits**

You accidentally execute:

```
git reset --hard HEAD~3
```

You discover that the three removed commits contained important work.

Assuming the commits are still available locally:

a. How can you find their commit hashes?

b. How can you recover them?

c. Can Git also recover uncommitted changes discarded by `git reset --hard`?

d. What is the difference between `git log` and `git reflog`?

**Q50. Final troubleshooting challenge**

You join a robotics project and encounter the following problems:

```
$ ls -ld robot_ws
drwx------  root root  robot_ws

$ cd robot_ws
bash: cd: robot_ws: Permission denied
```

Assume you have authorized `sudo` access. After fixing the directory access, you encounter:

```
$ ./scripts/start.sh
bash: ./scripts/start.sh: Permission denied
```

After fixing the script:

```
$ git push origin main
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs
```

After resolving the branch synchronization issue:

```
$ git status
Changes not staged for commit:
    modified: config/params.yaml

Untracked files:
    build/
    install/
    log/
```

Your objectives:

1. Fix the project ownership and permissions without using `chmod 777`.  
2. Make the startup script executable.  
3. Synchronize your local Git branch with the remote without losing existing work.  
4. Prevent `build/`, `install/` and `log/` from being tracked.  
5. Commit only the intended configuration and repository-management changes.  
6. Successfully push your changes, assuming you have the required remote authorization.  
7. Explain why using `sudo` for every command or force-pushing to `main` is considered bad practice.

Provide the complete sequence of commands and explain your decisions.
