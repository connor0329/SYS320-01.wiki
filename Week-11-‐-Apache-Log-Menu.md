# Lab

### 1. function displayOnlyPages


<img width="248" height="130" alt="image" src="https://github.com/user-attachments/assets/5ee37bb8-8032-4b3b-a831-67a1eb56d010" />

<img width="223" height="27" alt="image" src="https://github.com/user-attachments/assets/61300250-3a55-4195-8453-a5fc18d53180" />




# Breakdown of Lab

### ['function displayOnlyPages'](#1-function-displayOnlyPages)

<img width="223" height="27" alt="image" src="https://github.com/user-attachments/assets/61300250-3a55-4195-8453-a5fc18d53180" />

* `cat "$logFile"` reads the Apache access log file 
* `cut -d ' ' -f 7` extracts field 7 (which is the requested page from each log entry using space as the delimiter for fields
   * `sort -n` sorts the extracted page names numerically to group identical copies together
   * `uniq -c` removes duplicate entries and give each unique page its count number of how many times it appeared
