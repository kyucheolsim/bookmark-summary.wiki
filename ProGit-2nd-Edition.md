## History
`$ git log --oneline`  
`$ git log --pretty=oneline`  
`$ git log -p -2`  
\> _the difference (--patch) and the last two entries_  
`$ git log --graph  `  
\> _ASCII graph showing the branch and merge history_  
`$ git log --since=2.weeks `   
\> _Options: --after / --until / --before / --author / --committer / --grep_  
\> _Format: 1.month / '1 day' / '2020-01-15'_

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
\> _more information about a particular remote_    
`$ git push origin master`  
\> _push data to remote branch_    

## Tagging
**commit before tagging!!**  
`$ git tag -l`  
`$ git tag -l "v0.1.1*"`  
`$ git tag -a v0.1.1 -m "first tag"`  
\> _annotated tag (shows tagger name/email/date/tagging message)_  
`$ git log --pretty=oneline`  
\> _check commit history_    
`$ git tag -a v0.1.0 53e3b58e`  
\> _annotated tag with a specific commit checksum_    
`$ git show v0.1.0`  
`$ git push origin v0.1.0 `  
\> _push a tag_    
`$ git push origin --tags`  
\> _push all tags_    
`$ git checkout -b branch_v1.0.0 v1.0.0`  
\> _create a new branch starting at v1.0.0_    
`$ git tag v0.1.2-lw`  
\> _lightweight tag_  

## Aliases
`$ git config --local alias.st status`  
`$ git config --local alias.last 'log -1 HEAD'`  
`$ git config --local alias.pretty 'log --pretty=oneline'`