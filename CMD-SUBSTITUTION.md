```
Basic Syntax Example:
 VAR=$(command) or VAR=$(command | command | commmand..)
 command $(command)
 VAR='command' Legacy way using backticks (`)

Examples:
 proc=$(ps -elf) Assign the output of ps -elf to the variable $proc
 echo "Today is $(date)" Substitute output of date command into echo
```