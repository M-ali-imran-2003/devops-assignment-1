# Answers

### Part 1, Task 1

- Problem 1: Developers and Operations work in separate strategies and blame each other. So when release breaks, noone owns it. DevOps fixes this with a culture where one team owns a feature from code to production, with reviews that look for the cause instead of blaming each other.

- Problem 2: Releases happen every three months, so each release is huge and risky, and the developers' two-week work waits a long time before reaching users. DevOps fixes this with CI/CD pipelines that automatically build, test and deploy, so small changes go out often, bugs are found early and each release is low at risk.


### Part 1, Task 2

1. Plan: GitHub Issues
2. Code: Git
3. Build: GitHub Actions
4. Test: pytest
5. Release: Docker Images
6. Deploy: Kubernetes
7. Operate: Terraform
8. Monitor: Grafana


### Part 1, Task 3

- Culture: hold a short blameless retrospective after every sprint.
- Automation: set up a GitHub Actions workflow that runs tests on every push.
- Lean: break work into small tasks and limit how many are in progress at once.
- Measurement: track how long builds take and how many times we deploy per week.
- Sharing: keep a shared README/wiki and review each other's code with pull requests.


### Part 1, Task 4

a. The four DORA metrics are deployment frequency, lead time for changes, change failure rate and time to restore service. Deployment frequency and lead time for changes measure speed. Change failure rate and time to restore service measure stability.

b. An automated test that fails a push within minutes = Feedback. A blameless review after an outage = Continual learning. Releasing small changes every day instead of one big quarterly release = Flow.


### Part 2, Task 1

Commands:
```bash
mkdir -p ~/assignment/linux/data/reports ~/assignment/linux/data/archive
ls -R ~/assignment/linux
```

Output:
```text
/home/ali/assignment/linux:
data

/home/ali/assignment/linux/data:
archive  reports

/home/ali/assignment/linux/data/archive:

/home/ali/assignment/linux/data/reports:
```


### Part 2, Task 2

Commands:
```bash
cd ~/assignment/linux
touch report.txt run.sh
chmod 640 report.txt
chmod 754 run.sh
ls -l
```

Output:
```text
total 4
drwxrwxr-x 4 ali ali 4096 Dec  7 01:19 data
-rw-r----- 1 ali ali    0 Dec  7 01:22 report.txt
-rwxr-xr-- 1 ali ali    0 Dec  7 01:22 run.sh
```

![Part 2 Task 2](screenshots/p2t2.png)

Explanation:
- report.txt uses 640 (rw-r-----): the owner can read and write, the group can only read, and others have no access.
- run.sh uses 754 (rwxr-xr--): the owner can read, write and execute, the group can read and execute, and others can only read.


### Part 2, Task 3

Commands:
```bash
printf 'INFO start\nERROR disk full\nINFO user login\nWARN slow response\nERROR timeout\nINFO user logout\nERROR disk full\nINFO backup done\nWARN memory high\nERROR timeout\nINFO restart\nERROR disk full\n' > server.log
grep ERROR server.log | wc -l
grep WARN server.log | wc -l
grep ERROR server.log | grep disk
```

Output:
```text
5
2
ERROR disk full
ERROR disk full
ERROR disk full
```

Explanation:
grep filters the lines that match, and wc -l counts the lines it receives through the pipe. The last command pipes the ERROR lines into a second grep to keep only those that also contain 'disk'.


### Part 2, Task 4

Commands:
```bash
sleep 600 &
ps
kill 11049
ps
sleep 600 &
ps
kill -9 11060
ps
```

Output:
```text
[1] 11049

    PID TTY          TIME CMD
   6626 pts/0    00:00:00 bash
  11049 pts/0    00:00:00 sleep
  11050 pts/0    00:00:00 ps

    PID TTY          TIME CMD
   6626 pts/0    00:00:00 bash
  11058 pts/0    00:00:00 ps
[1]+  Terminated              sleep 600

[1] 11060

    PID TTY          TIME CMD
   6626 pts/0    00:00:00 bash
  11060 pts/0    00:00:00 sleep
  11061 pts/0    00:00:00 ps

    PID TTY          TIME CMD
   6626 pts/0    00:00:00 bash
  11062 pts/0    00:00:00 ps
[1]+  Killed                  sleep 600
```

![Part 2 Task 4](screenshots/p2t4.png)

Explanation:
A plain kill sends SIGTERM, which politely asks the process to stop so it can clean up first. kill -9 sends SIGKILL, which the process cannot ignore and which ends it immediately. I use plain kill first, and kill -9 only when a process is frozen and ignores SIGTERM.


### Part 2, Task 5

Commands:
```bash
whoami
groups
sudo apt update
```

Output:
```text
ali

ali adm cdrom sudo dip plugdev lpadmin lxd sambashare

[sudo] password for ali: 
Hit:1 https://dl.google.com/linux/chrome-stable/deb stable InRelease
Hit:2 http://security.ubuntu.com/ubuntu jammy-security InRelease          
Hit:3 http://us.archive.ubuntu.com/ubuntu jammy InRelease                 
Hit:4 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease
Hit:5 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
30 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

Explanation:
With sudo I get admin rights only for the one command that needs it, so a typo can't damage the whole system. It also asks for my password and records who ran what. A root shell gives full power to every command, which is much riskier.


### Part 3, Task 1

Commands:
```bash
mkdir devops-assignment-1 && cd devops-assignment-1
git init -b main
git config user.name "Muhammad Ali Imran"
git config user.email "muhammadaliimran2023@gmail.com"
```

Output:
```text
Muhammad Ali Imran
muhammadaliimran2023@gmail.com
```

![Part 3 Task 1](screenshots/p3t1.png)


### Part 3, Task 2

Commands:
```bash
echo "# DevOps Assignment 1" > README.md
echo "# Answers" > answers.md
printf '*.log\ntmp/\n.env\n' > .gitignore
echo "test" > server.log
mkdir tmp && echo "x" > tmp/file.txt
echo "SECRET=1" > .env
git status
git add .
git commit -m "Part 3: initial commit with README, answers and .gitignore"
git status
```

Output:
```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.gitignore
	README.md
	answers.md
	screenshots/
	scripts/
	tips/

nothing added to commit but untracked files present (use "git add" to track)
[main (root-commit) d8356fc] Part 3: initial commit with README, answers and .gitignore
 6 files changed, 5 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
 create mode 100644 answers.md
 create mode 100644 screenshots/.gitkeep
 create mode 100644 scripts/.gitkeep
 create mode 100644 tips/.gitkeep
 On branch main
nothing to commit, working tree clean
```

![Part 3 Task 2](screenshots/p3t2.png)

Explanation:
.gitignore tells Git to skip the files and folders matching the patterns *.log, tmp/ and .env, so logs, temporary files and secrets are never committed.


### Part 3, Task 3

Commands:
```bash
echo "This repo holds my DevOps Assignment 1 work." >> README.md
git status
git add README.md
git status
git commit -m "Part 3: update README"
git status
```

Output:
```text
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   README.md
	
[main a046ef9] Part 3: update README
 1 file changed, 1 insertion(+)
 
On branch main
nothing to commit, working tree clean
```

Explanation:
First git status: README is "modified, not staged", so the change is in the working directory.
After git add: "Changes to be committed", so it's in the staging area.
After git commit: "working tree clean", so it's saved in the repository.


### Part 3, Task 4

Commands:
```bash
git remote add origin git@github.com:M-ali-imran-2003/devops-assignment-1.git
git push -u origin main
git remote -v
git log --oneline
```

Output:
```text
origin	git@github.com:M-ali-imran-2003/devops-assignment-1.git (fetch)
origin	git@github.com:M-ali-imran-2003/devops-assignment-1.git (push)

60e6174 (HEAD -> main) Part 2: Linux command line answers
5b93887 (origin/main) added img reference
3c607c6 Part 1: DevOps concepts answers
a046ef9 Part 3: update README
d8356fc Part 3: initial commit with README, answers and .gitignore
```

### Part 4, Task 1

Commands:
```bash
git switch -c add-notes
echo "# Notes" > notes.md
git add notes.md && git commit -m "Add notes.md"
echo "DevOps is culture plus automation." >> notes.md
git commit -am "Edit notes.md"
git switch main
git merge add-notes
git branch -d add-notes
git log --oneline --graph
```

Output:
```text
Switched to a new branch 'add-notes'
[add-notes 7ad532a] Add notes.md
 1 file changed, 1 insertion(+)
 create mode 100644 notes.md
[add-notes 4e93fbb] Edit notes.md
 1 file changed, 1 insertion(+)
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
Updating eec13e4..4e93fbb
Fast-forward
 notes.md | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 notes.md
Deleted branch add-notes (was 4e93fbb).
* 4e93fbb (HEAD -> main) Edit notes.md
* 7ad532a Add notes.md
* eec13e4 (origin/main) Part 2: Linux command line answers and part 3 commits
* 60e6174 Part 2: Linux command line answers
* 5b93887 added img reference
* 3c607c6 Part 1: DevOps concepts answers
* a046ef9 Part 3: update README
* d8356fc Part 3: initial commit with README, answers and .gitignore
```

Explanation:
Yes, it was a fast-forward merge. main had no new commits after I created the branch, so Git just moved the main pointer forward to the branch's last commit and didn't need a merge commit.


### Part 4, Task 2

Commands:
```bash
echo "Hello from main" > greeting.txt
git add greeting.txt && git commit -m "Add greeting.txt"

git switch -c branch-a
echo "Hello from A" > greeting.txt
git commit -am "Change greeting to A"

git switch main
git switch -c branch-b
echo "Hello from B" > greeting.txt
git commit -am "Change greeting to B"

git switch main
git merge branch-a
git merge branch-b

cat greeting.txt
nano greeting.txt
git add greeting.txt
git commit -m "Resolve merge conflict: keep both greetings"
git push
```

Output:
```text
[main 07a362c] Add greeting.txt
 1 file changed, 1 insertion(+)
 create mode 100644 greeting.txt
Switched to a new branch 'branch-a'
[branch-a 1c0a4b8] Change greeting to A
 1 file changed, 1 insertion(+), 1 deletion(-)
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 3 commits.
  (use "git push" to publish your local commits)
Switched to a new branch 'branch-b'
[branch-b e649254] Change greeting to B
 1 file changed, 1 insertion(+), 1 deletion(-)
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 3 commits.
  (use "git push" to publish your local commits)
Updating 07a362c..1c0a4b8
Fast-forward
 greeting.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
Auto-merging greeting.txt
CONFLICT (content): Merge conflict in greeting.txt
Automatic merge failed; fix conflicts and then commit the result.

<<<<<<< HEAD
Hello from A
=======
Hello from B
>>>>>>> branch-b

[main ac52dff] Resolve merge conflict: keep both greetings
Enumerating objects: 19, done.
Counting objects: 100% (19/19), done.
Delta compression using up to 8 threads
Compressing objects: 100% (12/12), done.
Writing objects: 100% (18/18), 1.44 KiB | 736.00 KiB/s, done.
Total 18 (delta 7), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (7/7), completed with 1 local object.
To github.com:M-ali-imran-2003/devops-assignment-1.git
   eec13e4..ac52dff  main -> main
```

Explanation:
<<<<<<< HEAD starts the version from the current branch (main). ======= separates the two versions. >>>>>>> branch-b ends the version coming from branch-b. Git couldn't resolve it itself because both branches changed the same line in different ways from the same starting point, and Git can't know which version is correct.


### Part 4, Task 3

Commands:
```bash
cd ~
git clone git@github.com:YOURUSER/devops-assignment-1.git partner-fork
cd partner-fork
git switch -c add-ali-tip
mkdir -p tips
printf 'Automate everything you repeat.\nCommit small and often.\nNever commit secrets.\n' > tips/ali.md
git add tips/ali.md
git commit -m "Add DevOps tips from Ali"
git push -u origin add-ali-tip
```

Output:
```text
printf 'Automate everything you repeat.\nCommit small and often.\nNever commit secrets.\n' > tips/ali.md
git add tips/ali.md
git commit -m "Add DevOps tips from Ali"
git push -u origin add-ali-tip
[add-ali-tip f654de4] Add DevOps tips from Ali
 1 file changed, 3 insertions(+)
 create mode 100644 tips/ali.md
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 8 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 426 bytes | 426.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote: 
remote: Create a pull request for 'add-ali-tip' on GitHub by visiting:
remote:      https://github.com/M-ali-imran-2003/devops-assignment-1-partner/pull/new/add-ali-tip
remote: 
To github.com:M-ali-imran-2003/devops-assignment-1-partner.git
 * [new branch]      add-ali-tip -> add-ali-tip
Branch 'add-ali-tip' set up to track remote branch 'add-ali-tip' from 'origin'.
```

Explanation:
1. My PR: https://github.com/Muhammad-Arsam/devops-assignment-1/pull/2
2. Partner's PR: 


### Part 4, Task 4

Commands:
```bash
cd ~/devops-assignment-1
echo "Part 6 notes: scripts and cron done." >> notes.md
git commit -am "Add Part 6 notes. Closes #1"
git push
```

Output:
```text
[main d17edc6] Add Part 6 notes. Closes #1
 1 file changed, 1 insertion(+)
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 357 bytes | 357.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To github.com:M-ali-imran-2003/devops-assignment-1.git
   ac52dff..d17edc6  main -> main
```

Explanation:
- Github Issue: https://github.com/M-ali-imran-2003/devops-assignment-1/issues/1
