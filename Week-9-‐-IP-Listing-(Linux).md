# Lab

### 1. Complete the Script below

**Before**

<img width="430" height="255" alt="image" src="https://github.com/user-attachments/assets/f30cc66c-99e1-4525-ae13-793484342dd9" />


**After**

<img width="414" height="170" alt="image" src="https://github.com/user-attachments/assets/4223fbe4-2640-4c76-a8ae-fcded77fa62f" />


### 2. Add lines that verify the user input provided is at least 5 characters

<img width="308" height="108" alt="image" src="https://github.com/user-attachments/assets/10bd64f9-5a26-481e-adb5-170a4ca19d4a" />


### 3. Add code to your script that pings all the IP addresses in the user given network prefix and prints all the ones that gave a response

<img width="309" height="112" alt="image" src="https://github.com/user-attachments/assets/94355986-b79d-49e7-a70b-bff5eb701d3e" />


# Breakdown of Code

### [Initial Script](#1-complete-the-script-below)

**1. Argument Validation**

`[ $# -ne 1 ] && echo "Usage: $0 <Prefix>" && exit 1`

* `$#` is a special variable that automatically counts how many arguments were passed when the script was executed
   * If you run `bash script.sh arg1 arg2`, then `$#` equals 2 (arg1 (1) + arg2(1) = 2)
* `-ne` is a numeric comparison operator meaning "not equal to"
   * Used inside brackets `[ ]` for conditionals
* `$0` automatically contains the name of the script being used
   * If you type `bash IPList.bash`, then `$0` will be `IPList.bash`
* `&&` works as the next command only executes if the prior conditional or command runs or is met
* This entire line checks if exactly one argument was provided 


**2. Capturing User Input**

`prefix=$1`

* `$1` is a positional parameter containing the first argument (Ex: 10.0.17)
   * $2 would be the second argument given, and $3 the third, so on
* This assignment stores whatever the user typed after the script name into a variable, `prefix`
   * Example: `bash IPList.bash 10.0.17` makes `$1` equal "10.0.17"

**3. For Loop with Range**

`for i in {0..255}`

* `{0..255}` is a brace expansion that generates all numbers from 0-255
   * A /24 network means the first 24 bits are the network portion (8.8.8.), leaving 8 buts for hosts which gives 256 possible addresses
* The loop variable `i` automatically takes each value in the sequence, one at a time

**3A. Variable Concatenation (within the For Loop)** 

`echo "$prefix.$i"`

* `"$prefix.$i"` replaces `$prefix` and `$i` with their values
   * Example: if `prefix="10.0.17"` and `i=5`, this outputs `10.0.17.5`


### [Verifying User Input](#2-add-lines-that-verify-the-user-input-provided-is-at-least-5-characters)

**1. String Length Validation**

`[ ${#prefix} -lt 5 ] &&`

* `${#variable}` special parameter syntax that return the number of characters in a variable's value
* `-lt` numeric comparison operator meaning "less than"


### [Print Responding IPs](#3-add-code-to-your-script-that-pings-all-the-ip-addresses-in-the-user-given-network-prefix-and-prints-all-the-ones-that-gave-a-response)

**1. Filtering with `grep` and `awk`**

`grep "64 bytes from" | awk '{print $4}' | tr -d ':'`

* `grep "64 bytes from"` is a literal string search that matches only successful ping response lines
   * Failed pings won't contain that phrase
* `awk '{print $4}'` awk is a text processing language that by default splits white space or "spaces" into fields
   * `$4` refers to the fourth field (word) in each line
   * In the line "64 bytes from 10.0.17.5: icmp_seq=1...", the fourth word is "10.0.17.15:"
* `tr -d ':'` uses the "translate" command with `-d`(delete) flag, which removes all occurrences of the colon character ":"


