# Lab

### 1. Complete the Script below

**Before**

<img width="430" height="255" alt="image" src="https://github.com/user-attachments/assets/f30cc66c-99e1-4525-ae13-793484342dd9" />


**After**

<img width="414" height="170" alt="image" src="https://github.com/user-attachments/assets/4223fbe4-2640-4c76-a8ae-fcded77fa62f" />


# Breakdown of Code

### [Initial Script](#1-complete-the-script-below)

**1. Argument Validation**

`[ $# -ne 1 ] && echo "Usage: $0 <Prefix>" && exit 1`

* `$#` is a special variable that automatically counts how many arguments were passed when the script was executed
   * If you run `bash script.sh arg1 arg2`, then `$#` equals 2 (arg1 (1) + arg2(1) = 2)
* `-ne` is a numeric comparison operator meaning "not equal to"
   * Used inside brackets `[ ]` for conditionals
* `$0` automatically contains the name of the script being used
   * Uf you type `bash IPList.bash`, then `$0` will be `IPList.bash`