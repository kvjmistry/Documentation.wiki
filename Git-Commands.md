**Reset the Author**  
`git config --global --edit`

**Change the author of the last commit**  
`git commit --amend --reset-author`

**If no coloured git commands add this into the ./.git/.config file**  
```   
[color]
  diff = auto
  status = auto
  branch = auto
  interactive = auto
  ui = true
  pager = true

```  

and or add this command in:
`git config --global color.ui auto`