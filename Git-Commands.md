**Reset the Author**  
`git config --global --edit`

**Change the author of the last commit**  
`git commit --amend --reset-author`

**If no coloured git commands add this into the ./.git/.config file**  
```   
[color]
          ui = auto
[color "branch"]
          current = yellow reverse
          local = magenta
          remote = green
[color "diff"]
          meta = yellow bold
          frag = magenta bold
          old = red bold
          new = green bold
[color "status"]
          added = magenta
          changed = green
          untracked = cyan
```  
