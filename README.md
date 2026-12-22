project 1:
git init
mkdir project
cd project
git init
echo The content to be added in the file>file.txt
ls
git add .
git commit -m "test commit"

project 2:
mkdir project1
cd project1
git init
echo "hello" >index.txt
git add index.txt
git commit -m "intial ommit"
git branch -M master
git branch feature-branch
git switch feauture-branch
echo "new feauture added" >> index.txt
git add index.txt
git commit -m "Added new feauture"
git switch master
git merge feature-branch
git log --oneline --graph
ls
project3:
  mkdir program3
  cd program3
  git init
  echo "project management with git" > project.txt
  git add project.txt
  git commit -m "Intial commit"
  git branch -M master
  git branch feauture-branch
  echo "unfinished work">>project.txt
  git status
  git stash
  git status
  git stash list
  git switch feauture-branch
  git branch
  git switch master
  git stash apply
  git status
  cat project.txt
  git stash list
project 4:
   cd Desktop
   git clone https://github.com/user-name/respository-name.git
   cd repository-name
   ls
   git status
   git remote -v
   git branch
   git branch -a
   git log --oneline
project 6:
    mkdir exp6
    cd exp6
    git init
    git checkout -B master
    echo "Project baeline struture" > index.html
    git add index.html
    git commit -m "Intial commit:Set up project struture"
    git checkout -b feauture-branch
    echo "Adding user authentication module" > auth.js
    git add auth.js
    git commit -m "Feat: Add authentication module"
    git checkout master
    git merge feature-branch --no-ff -m "Merge branch 'feature-branch' into master: Integrated auth module"
    git log --oneline --graph -n 3

project 7:
    mkdirgit-experiment-07
 cdgit-experiment-07
 git init
 echo ProjectVersion1 > project.txt
 git add project.txt 
git commit -m "Createprojectversion1"
 echo New feature added>>project.txt 
gitaddproject.txt 
git commit -m "Add new feature" 
git log --oneline 
git tag v1.0 
git tag 
git show v1.0
 git log --oneline  --decorate

program 9:
   mkdir exp9
 cd exp9
 git init 
echo Project Management with Git>project.txt 
git addproject.txt
git commit -m "Create project file" 
 echo Git commit history experiment>>project.txt 
git add project.txt 
git commit -m "Add Git history content"
 echo Experiment 09>experiment.txt 
git add experiment.txt
 git commit -m "Add experiment information"
 git log --oneline
 git show 
git show --stat gitlog-1
program 10:
cd git-project 
git status 
git log 
git log --oneline
 git log--author="JohnDoe"
 git log--since="2025-01-01 00:00:00"
 git log--until="2025-12-31 23:59:59"
 git log--author="JohnDoe"--since="2025-01-01 00:00:00"--until="2025-12-31 23:59:59" git log--author="JohnDoe"--since="2025-01-01 00:00:00"--until="2025-12-31 23:59:59"--oneline
