git add .

git commit -m "comment"

git remote add origin git@rbcgithub.fg.rbc.com:RI00/Test_Baymax.git

git push -u origin master


git remote -v

git remote show origin

git remote update

git merge

git status

git pull origin master


tep 1:

git fetch origin

Step 2:

git checkout -b localTempOfOriginMaster origin/master

git difftool HEAD~3 HEAD~2

git difftool HEAD~2 HEAD~1

git difftool HEAD~1 HEAD~0

Step 3:

git checkout master

git branch -D localTempOfOriginMaster

git merge origin/master

git reset --hard HEAD

git checkout <version>
