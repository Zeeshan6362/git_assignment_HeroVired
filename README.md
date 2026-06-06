# git_assignment_HeroVired
Git hub practice assessment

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
