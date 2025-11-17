# Lab

### 1. function displayOnlyPages


<img width="248" height="130" alt="image" src="https://github.com/user-attachments/assets/5ee37bb8-8032-4b3b-a831-67a1eb56d010" />

<img width="223" height="27" alt="image" src="https://github.com/user-attachments/assets/61300250-3a55-4195-8453-a5fc18d53180" />

### 2. function frequentVisitors

<img width="105" height="106" alt="image" src="https://github.com/user-attachments/assets/c6fa8580-94be-4338-9d68-39029e8453fc" />

<img width="217" height="69" alt="image" src="https://github.com/user-attachments/assets/a85ba8ca-ccb4-4eef-8851-e27681d7d04e" />

### 3. function suspiciousVisiters

<img width="127" height="75" alt="image" src="https://github.com/user-attachments/assets/f21b3669-443d-45c1-bc2c-b79a584116fd" />

<img width="285" height="28" alt="image" src="https://github.com/user-attachments/assets/603e1279-122c-49e2-a79e-c22c40c392d4" />




# Breakdown of Lab

### [`function displayOnlyPages`](#1-function-displayOnlyPages)

<img width="223" height="27" alt="image" src="https://github.com/user-attachments/assets/61300250-3a55-4195-8453-a5fc18d53180" />

* `cat "$logFile"` reads the Apache access log file 
* `cut -d ' ' -f 7` extracts field 7 (which is the requested page from each log entry using space as the delimiter for fields
   * `sort -n` sorts the extracted page names numerically to group identical copies together
   * `uniq -c` removes duplicate entries and give each unique page its count number of how many times it appeared

### [`function frequentVisitors`](#2-function-frequentvisitors)

Function that filters the histogram output to display only IP addresses that have visited the server more than 10 times in one single day

**1. Calling Histogram and Processing Output**

`histogram | while read -r line; do`

* `histogram` calls an existing function within the Apache log menu file that outputs visit count per IP per day
   * Expected histogram output: 15 192.168.1.102 01/Nov/2024
* The output is then piped in a `while` loop that reads each line individually
   * `read -r line` reads each line of the histogram output and, stores the line in the `$line variable`

**2. Extracting the Visit Count**

`local count=$(echo "$line" | cut -d " " -f 1)`

* `echo "$line"` outputs the current line being processed
* `cut -d " " -f 1` extracts the first field, which is the visit count, of the line being processed
* The extracted count is stored in the local variable `$count`

**3. Filtering Based on Visit Threshold**

<img width="106" height="20" alt="image" src="https://github.com/user-attachments/assets/660db4b5-8137-4212-82db-8e73e2ce1a58" />

* Checks if the visit count is greater than 10 using the `-gt` operator
* If the condition is true, `echo "$line"` prints the whole line showing only the IPs along with their count and day that have high visit frequency
   * Only IPs with more than 10 visits per day are shown


### [`function suspiciousVisiters`](#3-function-suspiciousvisiters)

Function that identifies and counts IP addresses that have accessed suspicious URLs or paths listed in the indicators of compromise file, `ioc.txt`

`tail $logFile | egrep -i -f ioc.txt | cut -d " " -f 1 | sort | uniq -c`

* `tail $logFile` reads the Apache access log file 
* `egrep -i -f ioc.txt` searches the logs in `$logFile` for any pattern listed in the ioc.txt file (/bin/bash)
   * `-f ioc.txt` tells egrep to read search patterns from the ioc.txt file
   * `-i` makes the search case-insensitive 
* `cut -d " " -f 1` extracts the first field (IP Address) from each suspicious log entry
* `uniq -c` removes duplicate IPs and prepends each unique IP with the count of how many times it appeared