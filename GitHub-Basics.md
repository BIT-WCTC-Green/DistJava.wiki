How to:
1. Determine if git is installed
`git --version ` 

2. Determine git user
`git config user.name`

3. Determine git user email
`git config user.email`

4. Set user name
`git config user.name "Your Name"`

5. Set user email
`git config user.email "your@email.com"`

6. Create a repository (folder for an)
`git init repository_name`

`git add` -> copies files from working directory to staging area

`git commit` -> copies files from staging area to Repository

7. Check for commits
`git status`

8. check changes since last commit
`git diff`

9. Check changes since last add
`get diff --staged`

10. Take a file out of staging and back to working
`git reset file.txt`

11. View git history within a local repository
`git log`

== "Adding a remote allows you to transfer your commits to another machine"

12. Check to see if there is a remote location set-up for a local repository.
`git remote`

13. Add a remote repository for a local repository.
`git remote add origin http://xxgitxx.com/xxxxxx`

14. Push contents of local to remote
`git push origin master`

15. Copy files from repository to local 
`git fetch`

16. View all branches.
`tree .git/refs`

17. Establish connection to remote repo (Bookmark)
`git remote add origin (REPO Location)`
  Origin is the name of the remote connection - for latter use (defined by this command - user defined)

18. To determine if there is a remote connection to repository
`git remote`

19. Push branch to repo
`git push origin master (mater is the default branch)`

20. Bookmarking the connection
`git push -u origin master`
 After that git push will push master

21. List bookmarks
`git remotes -v (verbose)`

22. Retrieve files from GitHub
fetch 

23. Merge issues
#fetching remote 'feature/my_feature_branch' branch to the 'tmp' local branch 
git fetch origin feature/my_feature_branch:tmp

#rebasing on local 'tmp' branch
git rebase tmp

#pushing local changes to the remote
git push origin HEAD:feature/my_feature_branch

#removing temporary created 'tmp' branch
git branch -D tmp
