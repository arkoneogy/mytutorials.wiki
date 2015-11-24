Welcome to the mytutorials wiki!

## repo migration
1. fork this repo by clicking the "Fork" button on the top right corner of the page
2. remove all your remotes pointing to gitlab (`git remote rm xxx`), and add this original repo and the forked repo as remotes on your local machine, by running 

    ```
(run  "git init" if the current directory is newly created)
git remote add origin https://github.com/arkoneogy/mytutorials.git
git remote add fk https://github.com/tanmoypatra/mytutorials.git
```

   if you run `git remote -v` now, you should be able to see something like 
    ```
    fk	https://github.com/tanmoypatra/mytutorials.git (fetch)
    fk	https://github.com/tanmoypatra/mytutorials.git (push)
    origin	https://github.com/arkoneogy/mytutorials.git (fetch)
    origin	https://github.com/arkoneogy/mytutorials.git (push)
    ```
3. now sync your code with upstream by running `git pull origin develop` 

## code checking in
1. push code to your fork `git push fk develop`
2. make a merge request (go to https://github.com/arkoneogy/mytutorials and click the link of "pull requests" on the right, and then follow the steps).  
   1. new pull request
   2. compare across forks 
   3. choose the original as base, and your fork and branch as head 
   4. summarize your code modification, review the code changes 
   5. and then submit the pull request 
3. tell the team members to review your code and merge into the original repo 