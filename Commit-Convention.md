Commit Conventions
# Git Basics
[Git Guide](http://rogerdudler.github.io/git-guide/)<br>
Git is an incredibly powerful tool, but it can be hard to learn.

# Steps
Assuming you have some specific update to files.xyz (referenced as "files")
* `git add files` copies files (at their current state) to the stage.
* `git commit -m "Commit message"` saves a snapshot of the stage as a commit.
  * Where `-m "Commit message"` (your commit message) will be structured in the ways described below.
* `git reset -- files` unstages files; that is, it copies files from the latest commit to the stage. 
  * Use this command to "undo" a `git add _files_`. You can also git reset to unstage everything.
* `git checkout -- files` copies files from the stage to the working directory. 
  * Use this to throw away local changes.
* `git commit -a -m "Commit message"` is equivalent to running git add on all filenames that existed in the latest commit, and then running `git commit`.
  * Where `-m "Commit message"` (your commit message) will be structured in the ways described below.

# Commit message 
* Only first line required*
* Presentense verbs only
* Lowercase only

## Format
type(scope): subject<br>
_BLANK LINE_* <br>
body* <br>
_BLANK LINE_* <br>
footer* <br>

## "type"
This describes the kind of change that this commit is providing.
* feat (feature)
* fix (bug fix)
* docs (documentation)
* style (formatting, missing semi colons, …)
* refactor
* test (when adding missing tests)
* chore (maintain)

Table Of Contents
=================
* [Setup](Setup)
* [Automated Tasks](Automated-Tasks)
* [Commit Convention](Commit-Convention)
* [Storyboard](Storyboard)
* [Reading Materials](Reading-Materials)
* [Products](Products)
