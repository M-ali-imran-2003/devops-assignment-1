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
```
