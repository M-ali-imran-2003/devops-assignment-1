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
