## Remotes
`$ git clone https://github.com/kyucheolsim/hello-world.git`  
`$ git remote add hello https://github.com/kyucheolsim/hello-world.git`  
`$ git remote -v`  
`$ git remote rename hello hello-world`  
`$ git remote remove hello-world`  
`$ git fetch origin` (fetch only)  
`$ git pull origin ` (fetch and merge)  
`$ git remote show origin` (more information about a particular remote)  
`$ git push origin master` (_remote_ _branch_)  

## Tagging
**commit before tagging!!**  
`$ git tag -l`  
`$ git tag -l "v0.1.1*"`  
`$ git tag -a v0.1.1 -m "first tag"` (annotated tag, shows tagger name/email/date/tagging message)  
`$ git log --pretty=oneline` (check commit history)  
`$ git tag -a v0.1.0 53e3b58e` (annotated tag with a specific commit checksum)  
`$ git show v0.1.0`  
`$ git push origin v0.1.0 ` (push a tag)  
`$ git push origin --tags` (push all tags)  
`$ git checkout -b branch_v1.0.0 v1.0.0` (create a new branch starting at v1.0.0)  
`$ git tag v0.1.2-lw` (lightweight tag)

## Aliases
`$ git config --local alias.st status`  
`$ git config --local alias.last 'log -1 HEAD'`  
`$ git config --local alias.pretty 'log --pretty=oneline'`