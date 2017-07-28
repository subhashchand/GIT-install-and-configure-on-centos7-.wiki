Welcome to the GIT-install-and-configure-on-centos7- wiki!
Git-An Overview
Git is a fairly popular free open source distributed Version Control System (VCS) expressly designed to tackle projects of varying scales (from the small ones to the significantly large ones with incredible speed and efficiency. It is mainly used for source code management, and remains primarily focused on speed, seamless support for distributed non-linear workflows and data integrity. This tutorial explains the process of installing and using GIT on CentOS in a detailed manner.
Before installing Git from source code, make sure you have already installed required packages on your system. If not use following command to install required packages.
# yum groupinstall "Development Tools"
# yum install curl-devel expat-devel gettext-devel openssl-devel zlib-devel gcc perl-ExtUtils-MakeMaker perl-CPAN
Download latest Git source code from kernel git or simply use following command to download Git 2.8.11.
# cd /usr/src
#wget https://www.kernel.org/pub/software/scm/git/git-2.8.5.tar.gz
#tar -xzvf git-2.8.5.tar.gz
After downloading and extracting Git source code, use following command to compile source code.
#cd git-2.8.5
# make prefix=/usr/local/git all
# make prefix=/usr/local/git install
# echo "export PATH=$PATH:/usr/local/git/bin" >> /etc/bashrc
# source /etc/bashrc
# git –version
git version 2.8.5

# useradd -m -s /bin/bash subhash
#passwd subhash
#git config --global user.name "username"
#git config --global user.email "your@email.com"
#git config –list

# git init
Initialized empty Git repository in /root/.git/
# git clone https://github.com/subhashchand/git
Cloning into 'git'...
remote: Counting objects: 6, done.
remote: Total 6 (delta 0), reused 0 (delta 0), pack-reused 6
Unpacking objects: 100% (6/6), done.
Checking connectivity... done.
   OR # git clone https://github.com/subhashchand/git  mytestgit
That command does the same thing as the previous one, but the target directory is    mytestgit.
Git has a number of different transfer protocols you can use. The previous example uses the https:// protocol, but you may also see git:// or user@server:path/to/repo.git, which uses the SSH transfer protocol. 
#cd git
# touch 1 2 3
# git status
On branch master
Your branch is up-to-date with 'origin/master'.
Untracked files:  (use "git add <file>..." to include in what will be committed)
        1
        2
        3
nothing added to commit but untracked files present (use "git add" to track)
# git add 1 2 3
# git status
On branch master                Your branch is up-to-date with 'origin/master'.
Changes to be committed:       (use "git reset HEAD <file>..." to unstage)
        new file:   1
        new file:   2
        new file:   3
Ignoring Files
# touch .gitignore
To see what you’ve changed but not yet staged, type git diff with no other arguments:
# git diff --staged
diff --git a/testingrepo b/testingrepo
index 5896893..93d6a8c 100644
--- a/testingrepo
+++ b/testingrepo
@@ -1 +1 @@
-Hello welcome for GIT pull from remote to local
+Hello welcome for GIT pull from remote to local 
# git add testingrepo
# echo "HI this is second line fot modification" >> testingrepo
# echo "HI this is first line fot modification" >> a
# git status
(use "git checkout -- <file>..." to discard changes in working directory)
 modified:   testingrepo
Untracked files:
  (use "git add <file>..." to include in what will be committed)
       .gitignore
        A

# git diff
diff --git a/testingrepo b/testingrepo
index 93d6a8c..b9b9625 100644
--- a/testingrepo
+++ b/testingrepo
@@ -1 +1,2 @@
 Hello welcome for GIT pull from remote to local 
+HI this is second line fot modification
and git diff --cached to see what you’ve staged so far (--staged and --cached are synonyms):

#git diff --cached
@@ -1 +1 @@
-Hello welcome for GIT pull from remote to local
+Hello welcome for GIT pull from remote to local 
#git commit
# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
# On branch master
# Your branch is up-to-date with 'origin/master'.
# Changes to be committed:
#       new file:   1
#       new file:   2
#       new file:   3
#       modified:   testingrepo
# Changes not staged for commit:
#       modified:   testingrepo
# Untracked files:
#       .gitignore
#       a
#       b
# git commit -m "testing for local to git repo"
[master 1f63062] testing for local to git repo
 4 files changed, 1 insertion(+), 1 deletion(-)
 create mode 100644 1
 create mode 100644 2
 create mode 100644 3
Removing Files:  You can pass files, directories, and file-glob patterns to the git rm command. That means you can do things such as:
#git rm project
#git rm –cached README
#git rm log/\*.log
Note the backslash (\) in front of the *. This is necessary because Git does its own filename expansion in addition to your shell’s filename expansion. This command removes all files that have the .log extension in the log/ directory.
#git log
commit 4e1a07bc0b323b0f594eef9fda9a0699aec573f0
Author: subhash <>
Date:   Fri Jul 28 15:20:48 2017 +0530
  added new benchmarks
commit 1f6306224a1b573a311acd9da05e068d2a2569e6
Author: subhash <>
Date:   Fri Jul 28 15:19:09 2017 +0530
    testing for local to git repo
commit b2624528275f4c287c1e54f1cc134441b9f579bc
Author: Subhash Chand <@gmail.com>
Date:   Sat Jun 17 12:20:12 2017 +0530
    Create testingrepo
commit 431ab71fd2e74c26b247b5390ffa3fbe1f6d7312
Author: Subhash Chand <@gmail.com>
Date:   Sat Jun 17 10:38:17 2017 +0530
    Initial commit
Moving Files:
Unlike many other VCS systems, Git doesn’t explicitly track file movement. If you rename a file in Git, no metadata is stored in Git that tells it you renamed the file. However, Git is pretty smart about figuring that out after the fact – we’ll deal with detecting file movement a bit later.

Thus, it’s a bit confusing that Git has a mv command. If you want to rename a file in Git, you can run something like:
# git mv file_from file_to
However, this is equivalent to running something like this:
# mv README.md README
# git rm README.md
# git add README
#git log --state
# git log --pretty=oneline
4e1a07bc0b323b0f594eef9fda9a0699aec573f0 added new benchmarks
1f6306224a1b573a311acd9da05e068d2a2569e6 testing for local to git repo
b2624528275f4c287c1e54f1cc134441b9f579bc Create testingrepo
431ab71fd2e74c26b247b5390ffa3fbe1f6d7312 Initial commit
# git log --pretty=format:"%h - %an, %ar : %s"
4e1a07b - subhash, 20 minutes ago : added new benchmarks
1f63062 - subhash, 22 minutes ago : testing for local to git repo
b262452 - Subhash Chand, 6 weeks ago : Create testingrepo
431ab71 - Subhash Chand, 6 weeks ago : Initial commit

#git log --pretty=format:"%h %s" --graph
Limiting Log Output
#git log --since=2.weeks
This command works with lots of formats – you can specify a specific date like "2008-01-15", or a relative date such as "2 years 1 day 3 minutes ago".
#git commit --amend
As an example, if you commit and then realize you forgot to stage the changes in a file you wanted to add to this commit, you can do something like this:
# git commit -m 'initial commit'
#git add forgotten_file
#git commit –amend
# git commit -m 'initial commit'
[master 0452075] initial commit
 2 files changed, 3 insertions(+)
 create mode 100644 a
 create mode 100644 b

Pushing to Your Remotes:

# git push origin master
Username for 'https://github.com': 
Password for 'https://your@github.com':
Counting objects: 11, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (9/9), done.
Writing objects: 100% (11/11), 943 bytes | 0 bytes/s, done.
Total 11 (delta 3), reused 0 (delta 0)
remote: Resolving deltas: 100% (3/3), done.
To https://github.com/your/git
   b262452..0452075  master -> master

Inspecting a Remote:

# git remote show origin
* remote origin
  Fetch URL: https://github.com/your/git
  Push  URL: https://github.com/your/git
  HEAD branch: master
  Remote branch:
    master tracked
  Local branch configured for 'git pull':
    master merges with remote master
  Local ref configured for 'git push':
    master pushes to master (up to date)

Removing and Renaming Remotes:
#git remote rename pb paul
#git remote
#git remote remove paul
#git remote

Git Branching - Basic Branching and Merging:
# git checkout master
Already on 'master'
Your branch is up-to-date with 'origin/master'.
Let’s create a hotfix branch on which to work
# git checkout -b hotfix 
# git branch
  hotfix
* master
# git branch -a
  hotfix
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/master
# git branch -r
  origin/HEAD -> origin/master
  origin/master

# git checkout hotfix
Switched to branch 'hotfix'
# git branch
* hotfix
  master
# vim subhash
# git commit -a -m 'file created in new branch-hotfix'
On branch hotfix
Untracked files:
        .gitignore
        subhash
# git add subhash
#git commit -a -m 'file created in new branch-hotfix'
[hotfix 1005a57] file created in new branch-hotfix
 1 file changed, 1 insertion(+)
 create mode 100644 subhash

You can run your tests, make sure the hotfix is what you want, and merge it back into your master branch to deploy to production. You do this with the git merge command:
#git checkout master
Switched to branch 'master'
Your branch is up-to-date with 'origin/master'.

# git merge hotfix
Updating 0452075..1005a57
Fast-forward
 subhash | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 subhash
You can delete it with the -d option to  git branch
# git branch -d hotfix

Branch Management:
# git branch -v
  hotfix 1005a57 file created in new branch-hotfix
* master 1005a57 [ahead 1] file created in new branch-hotfix
The useful --merged and --no-merged options can filter this list to branches that you have or have not yet merged into the branch you’re currently on. To see which branches are already merged into the branch you’re on, you can run git branch --merged:
# git branch --merged