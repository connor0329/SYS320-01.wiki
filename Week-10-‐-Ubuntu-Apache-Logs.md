# Lab

### 1. Access the default Apache 2 webpage

<img width="467" height="309" alt="image" src="https://github.com/user-attachments/assets/4cff6e10-e4cf-4cc9-af4b-edd302caeff9" />

### 2. Create a script, `basic_access_intruder.bash`, that simulates repeated web access by using curl to connect to a local Apache web server 20 times

<img width="212" height="73" alt="image" src="https://github.com/user-attachments/assets/f5833a6e-905e-4e2a-b624-aa3db4c60bae" />

<img width="496" height="485" alt="image" src="https://github.com/user-attachments/assets/03fcf8a0-8e47-4495-b10c-7c8612d8e02c" />

### 3. Create a script, `lecture.bash`, that only displays IP address and page name for records that indicate access to page2.html

<img width="501" height="101" alt="image" src="https://github.com/user-attachments/assets/fc711e79-a56c-4640-8c84-fbf8900c2f12" />

<img width="395" height="49" alt="image" src="https://github.com/user-attachments/assets/09ef0497-1114-4ce7-bf9f-9494f742141a" />

### 4. Create a function within `lecture.bash`, called `getAllLogs`, that returns how many times each page was accessed



# Breakdown of Lab

### [Setting up Apache2](#1-access-the-default-apache-2-webpage)

**1. Installing Apache**

`sudo apt-get install apache2`

**2. Starting and checking status of Apache**

`service apache2 start`
`service apache2 status`


### [`basic_access_intruder.bash`](#2-create-a-script-basic_access_intruderbash-that-simulates-repeated-web-access-by-using-curl-to-connect-to-a-local-apache-web-server-20-times)

**Purpose**

Bash script that simulates repeated web access by using curl to connect to the local Apache web server 20 times

<img width="182" height="73" alt="image" src="https://github.com/user-attachments/assets/1c209040-f45d-4eb8-95af-e3a35fc9bb00" />

* `for i in {1..20}` creates a loop that iterates exactly 20 times
* `curl 10.0.17.29` makes HTTP request to the local Apache server each iteration
   * Each curl execution creates a new entry in `/var/log/apache2/access.log`


### [`lecture.bash`](#3-create-a-script-lecturebash-that-only-displays-ip-address-and-page-name-for-records-that-indicate-access-to-page2html)

**Purpose**

Bash script that filter Apache access logs to display only IP addresses and page names for records accessing `page2.html`

<img width="425" height="72" alt="image" src="https://github.com/user-attachments/assets/bf56067c-ffe8-4e4a-a518-858cba2176cf" />

* `file="/var/log/apache2/access.log"` creates a variable, file, that stores the full oath to Apache's access log file
* `sudo cat "file" | grep "page2"` Uses elevated privileges to read the log file, then pipes the output to `grep` which filter for only lines containing "page2"
* `awk '{print $1, $7}'` Processes the above filtered results by extracting field 1 (IP address) and field 7 (requested page path) for each line
* `tr -f "/"` Removes all forward slashes from the output to clean up page names
   * Turns "/page2.html" into "page2.html"
* `echo "$results"` Displays the stored output to the terminal


### [`function getAllLogs`](#4-create-a-function-within-lecturebash-called-pagecount-that-returns-how-many-times-each-page-was-accessed)

**Purpose**

Bash function that analyzes Apache access logs to count and display how many times each page was accessed on the web server

<img width="301" height="66" alt="image" src="https://github.com/user-attachments/assets/ddd89159-6fca-448e-978f-0f8707bbd68e" />

* `sudo cat "file | awk '{print $7}'` Reads Apache log file with elevated privileges and extracts field 7 (requested page path) from each entry
* `sort | uniq -c` Alphabetically sorts page names, which groups duplicates together, then counts the occurrences of the duplicates and displays the count for each unique page

