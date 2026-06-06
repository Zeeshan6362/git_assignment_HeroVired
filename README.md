zeeshanshaikh@Zeeshans-MacBook Practise Assignments % git init
Reinitialized existing Git repository in /Users/zeeshanshaikh/Desktop/Practise Assignments/.git/
zeeshanshaikh@Zeeshans-MacBook Practise Assignments % git clone https://github.com/Zeeshan6362/git_assignment_HeroVired.git
Cloning into 'git_assignment_HeroVired'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.
zeeshanshaikh@Zeeshans-MacBook Practise Assignments % cd git_assignment_HeroVired
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout -b dev
Switched to a new branch 'dev'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % touch calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % ls 
README.md       calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git status
On branch dev
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        calculator.py

nothing added to commit but untracked files present (use "git add" to track)
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git add .
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git commit -m "added calculator.py"
[dev e8b99d1] added calculator.py
 1 file changed, 20 insertions(+)
 create mode 100644 calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git merge dev
Updating 7cb283e..e8b99d1
Fast-forward
 calculator.py | 20 ++++++++++++++++++++
 1 file changed, 20 insertions(+)
 create mode 100644 calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git push origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 6 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 383 bytes | 383.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/Zeeshan6362/git_assignment_HeroVired.git
   7cb283e..e8b99d1  main -> main
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git push origin dev
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote: 
remote: Create a pull request for 'dev' on GitHub by visiting:
remote:      https://github.com/Zeeshan6362/git_assignment_HeroVired/pull/new/dev
remote: 
To https://github.com/Zeeshan6362/git_assignment_HeroVired.git
 * [new branch]      dev -> dev
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout dev
Switched to branch 'dev'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout -b feature/sqrt
Switched to a new branch 'feature/sqrt'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git status
On branch feature/sqrt
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   calculator.py

no changes added to commit (use "git add" and/or "git commit -a")
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git add .
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git commit -m "Added sq root feature"
[feature/sqrt 7174b88] Added sq root feature
 1 file changed, 27 insertions(+)
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout dev
Switched to branch 'dev'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git add .
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git commit -m "Hotfix: Handled divide by zero error"
[dev c1994ed] Hotfix: Handled divide by zero error
 1 file changed, 3 insertions(+), 3 deletions(-)
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout feature/sqrt
Switched to branch 'feature/sqrt'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git merge dev
Auto-merging calculator.py
CONFLICT (content): Merge conflict in calculator.py
Automatic merge failed; fix conflicts and then commit the result.
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout feature/sqrt
calculator.py: needs merge
error: you need to resolve your current index first
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano calculator.py                                  
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git add .
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git commit -m "Resolved conflict"
[feature/sqrt 80a60a9] Resolved conflict
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout dev
Switched to branch 'dev'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git merge feature/sqrt
Updating c1994ed..80a60a9
Fast-forward
 calculator.py | 31 +++++++++++++++++++++++++++++++
 1 file changed, 31 insertions(+)
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % python3 calculator.py
  File "/Users/zeeshanshaikh/Desktop/Practise Assignments/git_assignment_HeroVired/calculator.py", line 5
    def add(self, a, b):
    ^^^
IndentationError: expected an indented block after class definition on line 3
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % python3 calculator.py 
16 + 4 = 20
16 - 4 = 12
16 * 4 = 64
16 / 4 = 4.0
The square root of 25 = 5.0
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout main
error: Your local changes to the following files would be overwritten by checkout:
        calculator.py
Please commit your changes or stash them before you switch branches.
Aborting
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git add .
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git commit -m "corrected indentations in the program"
[dev 0ec950f] corrected indentations in the program
 1 file changed, 25 insertions(+), 31 deletions(-)
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git merge dev
Updating e8b99d1..0ec950f
Fast-forward
 calculator.py | 41 +++++++++++++++++++++++++++++++++--------
 1 file changed, 33 insertions(+), 8 deletions(-)
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git push origin main
To https://github.com/Zeeshan6362/git_assignment_HeroVired.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/Zeeshan6362/git_assignment_HeroVired.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git pull git pull
fatal: 'git' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git pull         
remote: Enumerating objects: 8, done.
remote: Counting objects: 100% (8/8), done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 6 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (6/6), 2.59 KiB | 331.00 KiB/s, done.
From https://github.com/Zeeshan6362/git_assignment_HeroVired
   e8b99d1..62fdc21  main       -> origin/main
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint:
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint:
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
fatal: Need to specify how to reconcile divergent branches.
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git config pull.rebase false
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git pull
Merge made by the 'ort' strategy.
 README.md | 3 +--
 1 file changed, 1 insertion(+), 2 deletions(-)
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git push origin main
Enumerating objects: 18, done.
Counting objects: 100% (17/17), done.
Delta compression using up to 6 threads
Compressing objects: 100% (14/14), done.
Writing objects: 100% (14/14), 1.95 KiB | 1.95 MiB/s, done.
Total 14 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), done.
To https://github.com/Zeeshan6362/git_assignment_HeroVired.git
   62fdc21..79888b8  main -> main
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git push origin dev
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/Zeeshan6362/git_assignment_HeroVired.git
   e8b99d1..0ec950f  dev -> dev
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % 





Q2: I am not solving Question 2, as it is above my expertise and what was thought in the live classes. Git LFS concept was never convered in live classes






Q3:
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout main
Already on 'main'
Your branch is up to date with 'origin/main'.
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout -b geometry-calculator
Switched to a new branch 'geometry-calculator'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % touch geometry_calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano geometry_calculator.py 
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git add .
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git commit -m "Added Geometry_calculator file"
[geometry-calculator a908110] Added Geometry_calculator file
 1 file changed, 20 insertions(+)
 create mode 100644 geometry_calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout -b feature/circle-area
Switched to a new branch 'feature/circle-area'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano geometry_calculator.py                   
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git stash
Saved working directory and index state WIP on feature/circle-area: a908110 Added Geometry_calculator file
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git status
On branch feature/circle-area
nothing to commit, working tree clean
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % nano geometry_calculator.py
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout geometry-calculator
Switched to branch 'geometry-calculator'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout -b feature/rectangle-area
Switched to a new branch 'feature/rectangle-area'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git stash
No local changes to save
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git stash pop
On branch feature/rectangle-area
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   geometry_calculator.py

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (5e662dc868fd6519390c6ee015af74ea283aeec3)
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git stash    
Saved working directory and index state WIP on feature/rectangle-area: a908110 Added Geometry_calculator file
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git stash list
stash@{0}: WIP on feature/rectangle-area: a908110 Added Geometry_calculator file
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout feature/circle-area
Switched to branch 'feature/circle-area'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git stash pop stash@{1}
fatal: log for 'stash' only has 1 entries
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git add geometry_calculator.py
git commit -m "Completed circle area feature"
git push origin feature/circle-area
On branch feature/circle-area
nothing to commit, working tree clean
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 6 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 623 bytes | 623.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote: 
remote: Create a pull request for 'feature/circle-area' on GitHub by visiting:
remote:      https://github.com/Zeeshan6362/git_assignment_HeroVired/pull/new/feature/circle-area
remote: 
To https://github.com/Zeeshan6362/git_assignment_HeroVired.git
 * [new branch]      feature/circle-area -> feature/circle-area
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git checkout feature/rectangle-area
Switched to branch 'feature/rectangle-area'
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git stash pop
On branch feature/rectangle-area
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   geometry_calculator.py

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (39e02a5756f0b36c708084dd681edc1f191a7cc6)
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % git add geometry_calculator.py
git commit -m "Completed rectangle area feature"
git push origin feature/rectangle-area
[feature/rectangle-area 799efa1] Completed rectangle area feature
 1 file changed, 5 insertions(+), 5 deletions(-)
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 6 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 345 bytes | 345.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
remote: 
remote: Create a pull request for 'feature/rectangle-area' on GitHub by visiting:
remote:      https://github.com/Zeeshan6362/git_assignment_HeroVired/pull/new/feature/rectangle-area
remote: 
To https://github.com/Zeeshan6362/git_assignment_HeroVired.git
 * [new branch]      feature/rectangle-area -> feature/rectangle-area
zeeshanshaikh@Zeeshans-MacBook git_assignment_HeroVired % 

