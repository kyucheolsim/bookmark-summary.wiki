## States
**modified, staged, committed**

## Installing
`$ sudo apt-get install git`  
\> _Ubuntu/Debian_  

`$ sudo yum install git`  
`$ sudo dnf install git`  
\> _Fedora (up to Fedora 21, Fedora 22 and later)_  

`$ git --version`  

## Basics
`$ git init`  
\> _initialize a repository_  

`$ git status [-s]`  
\> _show which files are in which states (-s for short status)_  

`$ git add <new_file>`  
\> _track a new/modified file (stage a new/modified file)_  

`$ git reset HEAD <file>`  
\> _unstage the file_  

`$ git checkout -- <file>`  
\> _discard changes in working directory_  

`$ git commit -m "initial commit"`  
`$ git commit -a -m "initial commit"`  
\> _commit changes_  

`$ git diff [<path> <path>]`  
\> _compare what is in your working directory with what is in your staging area_  

`$ git diff (--staged / --cached) [<path> <path>]`  
\> _compare your staged changes to your last commit_  

`$ git diff --check`  
\> _show possible whitespace errors_  

`$ git rm [-f] <file>`  
`$ git rm -r <directory>`    
\> _remove a file from your staging area and from your working directory !!!_  

`$ git rm --cached <file>`  
`$ git rm --cached log/\*.log`  
`$ git rm --cached -r <directory>`  
\> _remove a file from your staging area (keep the file in your working directory)_  
`$ git commit -m "file removed"`  


`$ git mv <old_file> <new_file>`  
\> _move (rename) a file_  

`$ mv <old_file> <new_file>`  
`$ git rm <old_file>`  
`$ git add <new_file>`  
\> _move (rename) a file_  

`$ cat .gitignore`  
`# ignore this line`  
`*~`  
`*.[ao]`  
`*.so`  
`!must_include.so`  
`.venv/`  
`venv/`  
\> _ignore files_  


## Commit History
`$ git log --oneline`  
`$ git log --pretty=oneline`  
\> _show each commit on a single line_  

`$ git log -p -2`  
\> _show the difference (--patch) of the last two entries_  

`$ git log --graph  `  
\> _(ASCII graph) show the branch and merge history_  

`$ git log --since=2.weeks `   
\> _Options: --after / --until / --before / --author / --committer / --grep_  
\> _Format: 1.month / '1 day' / '2020-01-15'_  

`$ git log --oneline --graph --all`  
\> _show how the commit history has diverged (master, branch)_  

`$ git log master..origin/master`  
\> _log filter (commit range)_  

## Undoing
`$ git commit -m 'initial commit'`  
`$ git add <another_file>`  
`$ git commit --amend`  
\> _redo a commit (overwrite the previous commit)_  

`$ git reset HEAD <added_file>`  
\> _unstage <added_file> (staged -> unstaged)_  

`$ git checkout -- <file_name>`  
\> _discard changes in working directory (unstaged file only)_  

`$ git fetch origin`  
`$ git reset --hard origin/master`  
\> _discard everything changed !!! (reset to origin/master)_  


## Remotes
`$ git clone [-o <remote_name>] [-b <branch_name>] https://github.com/kyucheolsim/hello-world.git [<directory>]`  
\> _clone a repository into a new directory (origin/master)_  

`$ git remote add hello https://github.com/kyucheolsim/hello-world.git`  
\> _add a remote for the repository at url_  

`$ git remote -v`  
\> _show remote url after name_  

`$ git remote rename <old> <new>`  
\> _rename the remote named \<old\> to \<new\>_  

`$ git remote remove <name>`  
\> _remove the remote named \<name\>_  
 
`$ git fetch origin`  
\> _fetch only (synchronize with a given remote)_    

`$ git merge origin/master`  
\> _merge origin/master into your local master_  

`$ git pull origin `  
`$ git pull origin --rebase`  
\> _fetch and merge_    

`$ git push origin master`  
\> _push data to remote branch_    

`$ git push [-u | --set-upstream] origin [<local_branch>:<remote_branch>]`  
\> _push local_branch to remote_branch_  

`$ git push --delete [<branch> | <tag>]`  
\> _delete a remote branch or tag_  

`$ git ls-remote origin`  
\> _show remote references_  

`$ git remote show origin`  
\> _show more information about a particular remote_    


## Tagging
**commit before tagging !!!**  

`$ git tag -l`  
`$ git tag -l "v0.1.1*"`  
\> _show tag list_  

`$ git tag -a v0.1.1 -m "first tag"`  
\> _create an annotated tag (shows tagger name/email/date/tagging message)_  

`$ git tag -a v0.1.0 53e3b58e`  
\> _create an annotated tag with a specific commit checksum_    

`$ git show v0.1.0`  
\> _show tag and commit information_  

`$ git push origin v0.1.0 `  
\> _push a tag_    

`$ git push origin --tags`  
\> _push all tags_    

`$ git checkout -b branch_v1.0.0 v1.0.0`  
\> _create and checkout a new branch starting at v1.0.0_    

`$ git tag v0.1.2-lw`  
\> _create a lightweight tag_  

`$ git tag -d v0.1.0`  
\> _delete a tag_  

`$ git push --delete [<branch> | <tag>]`  
\> _delete a remote branch or tag_  


## Branches
**create a branch when you need to make changes (`git checkout -b <branch_name>`)**  
**have only stable code (released code) in the master branch !!!**  
**`git checkout <branch>` will change files in your working directory**  
 
`$ git branch`  
\> _show branch list_  

`$ git branch -v`  
\> _show branch list with last commit message_  

`$ git fetch --all; git branch -vv`  
\> _show tracking branches_  

`$ git branch --merged/--no-merged [<branch_name>]`  
\> _show branches already merged (not yet merged) into the current branch (or a specific branch)_  

`$ git branch branch_test`  
\> _create a branch_  

`$ git checkout branch_test`  
\> _checkout a branch_  

`$ git checkout -b branch_test [<start_point>]`  
\> _create and checkout a branch at the same time_  
\> _start_point: tag, branch name, commit id_   

`$ git checkout -b <branch> <remote>/<branch>`  
`$ git checkout --track <remote>/<branch>`  
\> _create and checkout a tracking branch_  

`$ git branch (-u | --set-upstream-to) origin/<remote_branch>`  
\> _set a local branch to a remote branch (change the upstream branch)_  

`$ git branch -d branch_test`  
\> _delete a branch_  

`$ git branch --list "*test*"`  
\> _list branches_  

`$ git checkout master`  
`$ git merge branch_test`  
`$ git branch -d branch_test`  
\> _merge branch_test into master and delete branch_test_    

`$ git merge --abort`  
\> _abort the merge (conflict)_  

`$ vi <unmerged_file>`  
\> _<<<<<<< HEAD: HEAD version, >>>>>>> branch_test: Branch version_  

`$ git mergetool --tool=<tool>`  
\> _run mergetool such as vimdiff, vimdiff2, vimdiff3_  

`$ git diff branch_one branch_two`  
\> _show the difference between branch_one and branch_two_  

## Settings & Aliases
**--global: ~/.gitconfig, --local: .git/config**  

`$ git config --show-origin user.name`  
\> _show origin for the value_  

`$ git config --list`  
\> _show all the settings_  

`$ git config color.ui true`  
\> _display color output_  

`$ git config --global pull.rebase true`  
\> _make --rebase the default_  

`$ git config (--local | --global) user.name "John Doe"`  
`$ git config (--local | --global) user.email johndoe@example.com`  
\> _set your user name and email address_  

`$ git config (--local | --global) credential.helper cache`  
\> _keep credentials in memory for a few minutes_  

`$ git config (--local | --global) alias.unstage 'reset HEAD --'`  
\> _unstage a staged_file_  

`$ git config (--local | --global) alias.st status`  

`$ git config (--local | --global) alias.last 'log -1 HEAD'`  

`$ git config (--local | --global) alias.log.one 'log --pretty=oneline'`  

`$ git config (--local | --global) alias.log.graph 'log --oneline --graph --all'`  

`$ git config (--local | --global) --unset alias.name`  

## SSH
**add your SSH public key (id_rsa.pub) to the `~/.ssh/authorized_keys` file of the remote account**  

`$ sudo adduser useraccount`  
`$ su useraccount`  
`$ cd`  
`$ mkdir .ssh && chmod 700 .ssh`  
`$ touch .ssh/authorized_keys && chmod 600 .ssh/authorized_keys`  
`$ cat user.id_rsa.pub >> ~/.ssh/authorized_keys`  
\> _create a user account and a .ssh directory for that user_  

`$ ssh-keygen`  
\> _generate a new SSH key_  

`$ ls ~/.ssh`  
`authorized_keys  config  id_rsa  id_rsa.pub  known_hosts`  
\> _check to see if you have a key_  