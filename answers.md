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
2. Partner's PR: https://github.com/M-ali-imran-2003/devops-assignment-1/pull/2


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


### Part 5, Task 1

Commands:
```bash
systemctl status apache2 --no-pager
sudo systemctl stop apache2
systemctl status apache2 --no-pager
systemctl is-active apache2
sudo systemctl start apache2
sudo systemctl enable apache2
systemctl is-enabled apache2
journalctl -u apache2 --since today --no-pager
```

Output:
```text
○ apache2.service - The Apache HTTP Server
     Loaded: loaded (/lib/systemd/system/apache2.service; enabled; vendor preset: enabled)
     Active: inactive (dead) since Mon 2026-12-07 20:56:48 PKT; 27s ago
       Docs: https://httpd.apache.org/docs/2.4/
    Process: 721 ExecStart=/usr/sbin/apachectl start (code=exited, status=0/SUCCESS)
    Process: 5007 ExecStop=/usr/sbin/apachectl graceful-stop (code=exited, status=0/SUCCESS)
   Main PID: 807 (code=exited, status=0/SUCCESS)
        CPU: 251ms

Dec 07 20:18:18 ali-HP-ProBook-630-G8-Notebook-PC systemd[1]: Starting The Apache HTTP Server...
Dec 07 20:18:19 ali-HP-ProBook-630-G8-Notebook-PC apachectl[761]: AH00558: apache2: Could not reliab…sage
Dec 07 20:18:19 ali-HP-ProBook-630-G8-Notebook-PC systemd[1]: Started The Apache HTTP Server.
Dec 07 20:56:48 ali-HP-ProBook-630-G8-Notebook-PC systemd[1]: Stopping The Apache HTTP Server...
Dec 07 20:56:48 ali-HP-ProBook-630-G8-Notebook-PC apachectl[5009]: AH00558: apache2: Could not relia…sage
Dec 07 20:56:48 ali-HP-ProBook-630-G8-Notebook-PC systemd[1]: apache2.service: Deactivated successfully.
Dec 07 20:56:48 ali-HP-ProBook-630-G8-Notebook-PC systemd[1]: Stopped The Apache HTTP Server.
Hint: Some lines were ellipsized, use -l to show in full.
```

![Part 5 Task 1a](screenshots/p5t1a.png)

![Part 5 Task 1b](screenshots/p5t1b.png)


Explanation:
systemctl start runs the service right now, but it won't come back after a reboot. systemctl enable makes it start automatically at boot, but doesn't start it right now.


### Part 5, Task 2

Commands:
```bash
export APP_ENV=staging
echo $APP_ENV
printenv APP_ENV
```

Output:
```text
staging
staging


```

![Part 5 Task 2a](screenshots/p5t2a.png)

![Part 5 Task 2b](screenshots/p5t2b.png)


Explanation:
- In the first terminal it showed staging. In the new terminal it was empty, because export only sets the variable in that shell and its child processes. A new terminal is a different shell.
- To make it permanent I'd add export APP_ENV=staging to ~/.bashrc.


### Part 5, Task 3

Commands:
```bash
hostname -I
ssh-keygen -t ed25519 -f ~/.ssh/id_devops
ssh-copy-id -i ~/.ssh/id_devops.pub $USER@localhost
ssh -i ~/.ssh/id_devops localhost
exit
cd /tmp && echo "hi from ali" > hello-from-ali.txt
scp -i ~/.ssh/id_devops hello-from-ali.txt localhost:~/
ls ~/hello-from-ali.txt
cat ~/.ssh/authorized_keys
```

Output:
```text
192.168.1.14 

Generating public/private ed25519 key pair.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/ali/.ssh/id_devops
Your public key has been saved in /home/ali/.ssh/id_devops.pub
The key fingerprint is:
SHA256:CklaiaiXgtHJAtNGCO9fLbTF5tLDGgW2Q5aJTEDmNJw ali@ali-HP-ProBook-630-G8-Notebook-PC
The key's randomart image is:
+--[ED25519 256]--+
|=*B=..=o         |
|oXE+o=o+         |
|+.B + + =        |
|o+ = o @         |
|+ = o * S        |
| o . o * .       |
|    . o          |
|                 |
|                 |
+----[SHA256]-----+

/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/ali/.ssh/id_devops.pub"
The authenticity of host 'localhost (127.0.0.1)' can't be established.
ED25519 key fingerprint is SHA256:Eb/VmAqXDNb2lM1I5oHUPfoCoZKhGoI3qWnQeDk07N4.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
ali@localhost's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'ali@localhost'"
and check to make sure that only the key(s) you wanted were added.

Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-149-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

Expanded Security Maintenance for Applications is not enabled.

30 updates can be applied immediately.
28 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

6 additional security updates can be applied with ESM Apps.
Learn more about enabling ESM Apps service at https://ubuntu.com/esm

New release '24.04.5 LTS' available.
Run 'do-release-upgrade' to upgrade to it.

logout
Connection to localhost closed.

hello-from-ali.txt                                                                                                                                                               100%   12    20.0KB/s   00:00    

/home/ali/hello-from-ali.txt

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAICOVU5bYwEx1LwcgmHZrDWOnyvV2wIA748lOrXsWBhJr ali@ali-HP-ProBook-630-G8-Notebook-PC
```

![Part 5 Task 3a](screenshots/p5t3a.png)

![Part 5 Task 3b](screenshots/p5t3b.png)


Explanation:
- I couldn't reach a partner's machine from WSL, so I used ssh localhost as the assignment allows.
- The private key (id_devops, without .pub) must stay secret. Only the public key (.pub) is shared. If someone gets my private key, they can log in as me to every machine that trusts my public key, and I'd have to remove the key from authorized_keys and make a new pair.


### Part 6, Task 1

Commands:
```bash
#!/bin/bash
HOST_NAME=$(hostname)
TODAY=$(date +%Y-%m-%d)
echo "Hostname: $HOST_NAME"
echo "Date: $TODAY"
echo "User: $(whoami)"
echo "Disk usage of /:"
df -h /

./scripts/sys_report.sh
```

Output:
```text
Hostname: ali-HP-ProBook-630-G8-Notebook-PC
Date: 2026-12-07
User: ali
Disk usage of /:
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p5   30G   13G   16G  45% /

```

![Part 6 Task 1](screenshots/p6t1.png)


### Part 6, Task 2

Commands:
```bash
#!/bin/bash
SRC="$HOME/assignment/linux"
DEST="$HOME/assignment/backups"
TS=$(date +%Y-%m-%d-%H%M)

if [ ! -d "$SRC" ]; then
    echo "Error: source folder $SRC does not exist" >&2
    exit 1
fi

mkdir -p "$DEST"
tar -czf "$DEST/linux-$TS.tar.gz" -C "$HOME/assignment" linux
echo "Backup created: $DEST/linux-$TS.tar.gz"

./scripts/backup_linux.sh
echo $?
ls ~/assignment/backups
tar -tzf ~/assignment/backups/linux-2026-12-07-2129.tar.gz
mv ~/assignment/linux ~/assignment/linux_old
./scripts/backup_linux.sh
echo $?
mv ~/assignment/linux_old ~/assignment/linux
```

Output:
```text
0
1
```

![Part 6 Task 2](screenshots/p6t2.png)


### Part 6, Task 3

Commands:
```bash
#!/bin/bash
CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost)
if [ "$CODE" -eq 200 ]; then
    echo "OK"
else
    echo "FAIL $CODE"
    exit 1
fi

sudo systemctl start apache2
./scripts/site_check.sh
echo $?
sudo systemctl stop apache2
./scripts/site_check.sh
echo $?
sudo systemctl start apache2
```

Output:
```text
OK
0
FAIL 000
1
```

![Part 6 Task 3](screenshots/p6t3.png)


### Part 6, Task 4

Commands:
```bash
crontab -e

*/2 * * * * /home/ali/devops-assignment-1/scripts/site_check.sh >> /home/ali/assignment/cron.log 2>&1

crontab -l
tail ~/assignment/cron.log
```

Output:
```text
OK
OK
OK
OK
```

![Part 6 Task 4](screenshots/p6t4.png)

- Every day at 14:30: 30 14 * * *
- Monday to Friday at 06:00: 0 6 * * 1-5
