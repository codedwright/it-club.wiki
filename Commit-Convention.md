Commit Conventions
# Git Basics
[Git Guide](http://rogerdudler.github.io/git-guide/)<br>
Git is an incredibly powerful tool, but it can be hard to learn.

# Steps
Assuming you have some specific update to files.xyz (referenced as "files")

## Workflow
* `git checkout -b feature` creates a new branch named "feature" and switches to it using. 
  * Branches are used to develop features isolated from each other. 
  * The master branch is the "default" branch when you create a repository. 
  * Use other branches for development and merge them back to the master branch upon completion.
* `git add files` copies files (at their current state) to the stage.
* `git commit -m "Commit message"` saves a snapshot of the stage as a commit.
  * `git commit -a -m "Commit message"` is equivalent to running git add on all filenames that existed in the latest commit, and then running `git commit`.
  * `git add -A && git commit -m "Commit message"` is equivalent to running git add ALL and then running `git commit`.
  * Where `-m "Commit message"` (your commit message) will be structured in the ways described below.
  * Your changes then go to the HEAD of your local working copy.
* `git push origin master` sends all committed changes to your remote repository. 
  * Change master to whatever branch you want to push your changes to.
  * If you have not cloned an existing repository and want to connect your repository to a remote server add it with `git remote add origin <server>`

## Processes
* `git prune` prunes tracked files / branches that are no longer on the origin.
* `git fetch remoteName branchName` updates tracked files / branches in your local repo.
* `git fetch/pull --all`
* `git reset -- files` unstages files; that is, it copies files from the latest commit to the stage. 
  * Use this command to "undo" a `git add _files_`. You can also git reset to unstage everything.
* `git checkout -- files` copies files from the stage to the working directory. 
  * Use this to throw away local changes.
* View commits on an added remote or origin that has been fetched, then `git cherry-pick --signoff requiredCommitNumberOrSHA` cherry-pick the specific commits. After dealing with merge conflicts push changes to remote.
* Remove remotes
  1. `git remote -v` view remotes.
  2. `git remote rm destination` use the name of the remote.
* Move previous commits to a new branch
  * `git branch newbranch` creates a new branch, saving the desired commits
  * `git reset --hard HEAD~3` move master/current branch back by 3 commits which removes those commits
  * `git checkout newbranch` checks out the new branch that still has the desired commits

## View Commits
* `git log --name-status HEAD^..HEAD` view last commit.
* `git diff HEAD~1` views what you changed 1 time ago, ~1 is the number of commits ago, can be ~2 or ~3 etc.
* `git status` shows you what's going on in git.

## Undo
* View commits first to see what needs changed.
* `git reset --soft HEAD~1` undo command that keeps changes, so that you can recommit with an updated message.
* `git reset --hard HEAD~1` undo command that deletes all changes.
* `git merge --abort` discard all changes in merge conflict.

## Quit
* The less program, which makes the output of git log scrollable. Type `q` to exit this screen. Type `h` to get help.

# Commit message 
* Only first line required*
* Presentense verbs only
* Lowercase only

## Format
`<type>(<scope>): <subject>`<br>
`<body>`<br>
`<footer>`<br>

## Allowed `<type>` values
This describes the kind of change that this commit is providing.
* feat (new feature for the user, not a new feature for build script)
* fix (bug fix for the user, not a fix to a build script)
* docs (changes to the documentation)
* style (formatting, missing semi colons, etc; no production code change)
* refactor (refactoring production code, eg. renaming a variable)
* test (adding missing tests, refactoring tests; no production code change)
* chore (updating grunt tasks etc; no production code change)

## `<scope>` values
One word, general scope of task

[Git Commit Msg](http://karma-runner.github.io/3.0/dev/git-commit-msg.html)

Table Of Contents
=================
* [Setup](Setup)
* [Automated Tasks](Automated-Tasks)
* [Commit Convention](Commit-Convention)
* [Storyboard](Storyboard)
* [Reading Materials](Reading-Materials)
* [Products](Products)
