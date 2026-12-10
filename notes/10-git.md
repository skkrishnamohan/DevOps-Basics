# Git

Every application in the later labs arrives as a folder of files that more than one person changes. I need a way to answer three questions:

- What changed?
- When did it change?
- Who changed it?

That is source control, also called a version control system. Git is the one I learn. Git is a program on my machine. GitHub and GitLab are websites that host a copy of a Git repository so other people can reach it. I can use Git with no GitHub at all. I cannot use GitHub without Git.

## What a repository is

A repository is a project folder Git is tracking. The example I keep in my head is a small Python app:

```text
my-application/
  LICENSE
  README.md
  requirements.txt
  main.py
  utils.py
  db.py
  backend.py
  cache.py
  notes.txt
```

People edit different files. Someone changes a colour string in `main.py` from blue to green, someone changes the welcome text, someone changes a return value in another function. Git stores each saved snapshot so I can see that history. A snapshot I choose to keep is a **commit**.

Git does this in a few stages. This is the picture I redraw until it sticks:

```text
1. Initialise a repository     git init
2. Tell Git which files        git add
3. Git notices later edits     (automatic, once a file is tracked)
4. Stage the edits I want      git add again
5. Commit the staged edits     git commit
```

The **staging area** is the waiting room. A commit records only what is staged, not every change in the folder. That is why I can edit `main.py` and leave `notes.txt` out.

## Install and create the repository

On the CentOS lab:

```bash
sudo yum install git
git version
cd my-application
git init
```

`git version` prints something like `git version 1.8.3.1`. `git init` says it created an empty repository in `my-application/.git/`. The `.git` directory is the history. I do not edit it by hand. If I delete it, the history is gone and the project files stay.

## See what Git thinks, then stage

```bash
git status
```

On a brand-new repository:

```text
On branch master
No commits yet

Untracked files:
  LICENSE
  README.md
  main.py
  ...
nothing added to commit but untracked files present
```

Untracked means “the file is in the folder and Git is not keeping it.” I stage the files I care about:

```bash
git add LICENSE README.md requirements.txt main.py utils.py db.py backend.py cache.py
```

`git add .` stages everything in the current folder, including files I might not want. I use the explicit list when I am learning, and `git add .` when I already know the folder is clean. `notes.txt` is my scratch file, so I leave it untracked.

`git status` again. Staged new files show up under “Changes to be committed.” If I edit `main.py` after staging it, Git shows two facts at once: the staged copy, and a newer unstaged modification. I `git add main.py` again to put the latest copy into the waiting room.

## Commit

```bash
git commit -m "Initial Commit"
```

`-m` is the message. I write it in the present tense and say what the snapshot is: `Initial Commit`, `Add health check`, `Fix database host`. The output lists the files in the commit and a short id such as `f5cdb03`. That id is how I refer to this snapshot later.

`git status` now no longer says “No commits yet.” `notes.txt` is still untracked, which is what I wanted.

A branch is a line of commits. The default name in this material is `master`. Newer Git versions call the default `main`. The commands are the same. I use the name `git status` prints.

## One laptop is not a team

After the commit, the history lives only in my `.git` folder. Mark, Aditi, and Lee have their own copies, or they have nothing yet. A **remote repository** is a third copy on a server they can all reach. Each person **pushes** commits up to it and **pulls** other people’s commits down.

GitHub and GitLab are two places to host that remote. The Git program does not care which one I use. It cares about the URL.

## Create an empty remote

On GitHub I use the plus menu, choose a new repository, and name it `my-application`. I leave it empty: I do not add a generated README, because I already have a repository locally and I want the first push to be my commit. The page then shows me an HTTPS URL:

```text
https://github.com/<my-user>/my-application.git
```

Public means anyone can see it. Private means only people I invite. The visibility does not change the Git commands.

## Push my existing repository

From the project folder, where I already ran `git init` and `git commit`:

```bash
git remote add github https://github.com/<my-user>/my-application.git
git push github master
```

`git remote add` saves a nickname and a URL. I used the nickname `github`. Many guides use the nickname `origin`. The nickname is local to me. It is not a GitHub feature.

`git push github master` sends the `master` branch to the remote named `github`. The first time, Git may ask me to log in. After a successful push, the GitHub page shows the same files.

The next time I commit, I push again with the same command. `-u` remembers the relationship so that later a plain `git push` knows where to go:

```bash
git push -u github master
```

I only need `-u` once per branch.

## Clone: give another person the whole project

Mark does not copy my USB stick. He clones the remote:

```bash
git clone https://github.com/<my-user>/my-application.git
cd my-application
```

`clone` creates the folder, downloads every file, downloads the history, and sets up a remote nickname automatically. That automatic nickname is `origin`, even if I called mine `github`. Both names are just labels for the same URL.

Mark checks:

```bash
git remote -v
```

```text
origin  https://github.com/<my-user>/my-application.git (fetch)
origin  https://github.com/<my-user>/my-application.git (push)
```

Fetch is “download.” Push is “upload.” One remote can do both.

## Pull: take commits that arrived after the clone

I change `main.py`, commit, and push. Mark’s folder is now stale. He runs:

```bash
git pull
```

Pull downloads the new commits and merges them into his current branch. If he has not edited the same lines, it finishes by itself. If we both edited the same lines, Git stops and asks him to resolve a conflict. I expect that later. For this prerequisite, `git pull` on a clean clone is enough.

## The three commands I used to mix up

| Command | When I use it | What I have first |
| --- | --- | --- |
| `git init` | this folder is not a repository yet | a folder of files |
| `git clone <url>` | I want a folder I do not have yet | a remote URL |
| `git pull` | I already have a clone and I want new commits | a repository with a remote |
| `git push` | I committed locally and I want the remote to have it | a commit and a remote |

I do not `git init` inside a folder I just cloned. Clone already did that. I do not clone into the folder where I have been editing. Clone creates a new folder.

## A full loop I rehearse

On my machine:

```bash
mkdir my-application && cd my-application
git init
echo "print('hello')" > main.py
git add main.py
git commit -m "Initial Commit"
git remote add origin https://github.com/<my-user>/my-application.git
git push -u origin master
```

On a second machine, or a second folder:

```bash
git clone https://github.com/<my-user>/my-application.git
cd my-application
git pull
```

Back on the first machine, after another edit:

```bash
git add main.py
git commit -m "Update greeting"
git push
```

Then `git pull` on the second machine brings that greeting over.

## Names I want straight before the next course

- **Git** tracks history in `.git`.
- **GitHub** hosts a remote repository.
- A **commit** is a snapshot with a message and an author.
- The **staging area** is what the next commit will contain.
- A **remote** is a nickname for a URL.
- **Push** uploads commits. **Pull** downloads them. **Clone** is the first download that creates the folder.
