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


## Remotes
`$ git clone https://github.com/kyucheolsim/hello-world.git`  

`$ git remote add hello https://github.com/kyucheolsim/hello-world.git`  

`$ git remote -v`  

`$ git remote rename hello hello-world`  

`$ git remote remove hello-world`  

`$ git fetch origin`  
\> _fetch only_    

`$ git pull origin `  
\> _fetch and merge_    

`$ git remote show origin`  
\> _show more information about a particular remote_    

`$ git push origin master`  
\> _push data to remote branch_    

## Tagging
**commit before tagging!!**  

`$ git tag -l`  
`$ git tag -l "v0.1.1*"`  
\> _show tag list_  

`$ git tag -a v0.1.1 -m "first tag"`  
\> _create an annotated tag (shows tagger name/email/date/tagging message)_  

`$ git log --pretty=oneline`  
\> _show commit history_    

`$ git tag -a v0.1.0 53e3b58e`  
\> _create an annotated tag with a specific commit checksum_    

`$ git show v0.1.0`  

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

## Branches
**have only stable code (released code) in the master branch!!**  
 
`$ git branch`  
\> _show branch list_  

`$ git branch -v`  
\> _show branch list with last commit message_  

`$ git branch --merged/--no-merged [<branch_name>]`  
\> _show branches already merged (not yet merged) into the current branch (or a specific branch)_  

`$ git branch branch_test`  
\> _create a branch_  

`$ git checkout branch_test`  
\> _checkout a branch_  

`$ git checkout -b branch_test`  
\> _create and checkout a branch at the same time_  

`$ git branch -d branch_test`  
\> _delete a branch_  

`$ git branch --list "*test*"`  
\> _list branches_  

`$ git log --oneline --graph --all`  
\> _show both master and branch_  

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


## Aliases
`$ git config (--local | --global) alias.st status`  

`$ git config (--local | --global) alias.last 'log -1 HEAD'`  

`$ git config (--local | --global) alias.log.one 'log --pretty=oneline'`  

`$ git config (--local | --global) alias.log.graph 'log --oneline --graph --all'`  

`$ git config (--local | --global) --unset alias.name`  