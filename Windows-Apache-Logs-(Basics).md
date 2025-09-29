# Lab

### List all of the apache logs of xampp

<img width="871" height="422" alt="image" src="https://github.com/user-attachments/assets/95037708-c518-4c14-b8c9-250f39e4b0e5" />

### List only the last 5 apache logs of xampp

<img width="873" height="141" alt="image" src="https://github.com/user-attachments/assets/c03f4085-37ff-4a71-8838-5278e8abc6ad" />

### Display only logs that contain 404 or 400

<img width="868" height="383" alt="image" src="https://github.com/user-attachments/assets/865d1545-0510-40de-a685-cd254eed8234" />

### Display only logs that do not contain 200

<img width="872" height="433" alt="image" src="https://github.com/user-attachments/assets/ab1518a8-69c9-4df1-97d3-137cdbb9980c" />

### From every file with the .log extension, only get logs that have the word "error"

<img width="680" height="87" alt="image" src="https://github.com/user-attachments/assets/57871ea4-73fd-4512-8419-af8b86f70fda" />

Code:

<img width="525" height="127" alt="image" src="https://github.com/user-attachments/assets/eabff5e6-4e01-42c9-834b-d3da4ee89c53" />


### Display only IP addresses for 404 (Not Found) records

<img width="315" height="254" alt="image" src="https://github.com/user-attachments/assets/bfe8feaa-8f22-4841-9dda-3c02bc84004f" />

Code:

<img width="574" height="220" alt="image" src="https://github.com/user-attachments/assets/e12dba87-6024-4ddc-af4f-6beb1a46949e" />


### Count $ips from Number 8

<img width="312" height="103" alt="image" src="https://github.com/user-attachments/assets/897673c0-0527-46ba-956c-d959e256c7f1" />

Code:

<img width="655" height="302" alt="image" src="https://github.com/user-attachments/assets/b1e80e54-c8c1-4da7-a5cc-0b14b8814602" />


# Main Script

**Write a function in a file called Apache-Logs.ps1 that will take 3 inputs:**

A) The page visited or referred from (index.html, page1.html, ...)

B) HTTP code returned

C) Name of the web browser

Gives 1 output:
IP addresses that have visited the given page or referred from, with the given web browser, and got the given HTTP response

Use dot notation to call your function from a file called main.ps1
(Count the IP addresses as you did in Deliverable 8)

<img width="610" height="96" alt="image" src="https://github.com/user-attachments/assets/8197e763-1261-49ba-909b-9415a20dc044" />

Code : 

Apache-Logs.ps1

<img width="885" height="451" alt="image" src="https://github.com/user-attachments/assets/0641a634-a545-4367-9d0e-f5f2f23b1de4" />

main.ps1

<img width="403" height="128" alt="image" src="https://github.com/user-attachments/assets/fe401b72-4056-4180-b74b-ec913a3ce48d" />


# Breakdown of Code 

### [w4n1.ps1](#from-every-file-with-the-log-extension-only-get-logs-that-have-the-word-error)

**What it does**

* Searches every `*.log` in `C:\xampp\apache\logs\` for the word `error`
* Saves all matches to `$A`
* Prints the **last 5** matches 

**How it Works**

1. `Get-ChildItem C:\xampp\apache\logs\*.log`

   * Lists all files in the logs folder that have the `.log` extension

2. `| Select-String 'error'`

   * Search inside those files for the pattern `error`

3. `$A = ...`

   * Saves all matches into an array `$A`

4. `$A[-5..-1]`

   * `-5..1` = slice the last 5 matches in `$A` (oldest-->newest order in that slice)
   * Prints the last 5 matches in the array `$A`


### [w4n2.ps1](#display-only-IP-addresses-for-404-Not-Found-records)

**What it does**

* Finds access log lines that have the HTTP `404` error code
* Uses a regex to filter out IP addresses from those lines 
* Takes each match in a small object `([pscustomobject])` with an `IP` field 
* Prints out only the IPs in the **10.*** private range

**How it works**

1. `$notfounds = Get-Content ... | Select-String '404'`

   * Reads the apache log, `apache.log`
   * Select-String returns objects for lines that have the `404` error code
   * Saves all objects into an array `$notfounds`

2. `[regex] "\d{1,3}(\.\d{1,3}){3}"`

   * Matches four 1-3 digit (Ex: 1, 10, 100) groups separated by dots 

3. `$ipsUnorganized = $regex.Matches($notfounds)`

   * Runs the regex against `$notfounds` and returns a collection of match objects
   * Saves all the matching objects into an array `$ipsUnorganized`

4. <img width="449" height="65" alt="image" src="https://github.com/user-attachments/assets/796ed776-f994-4153-a025-f966857b783a" />

   * `$ips`: Starts an empty Array
   * `for ($i = 0; $i -lt $ipsUnorganized.Count; $i++)`: loops through `$ipsUnorganized` until every match object has been selected
   *  `$ips += [pscustomobject]@{ "IP" = $ipsUnorganized[$i].Value`
      * Creates a structured object 
      * Assigns each index's (`[$i]`) value in `$ipsUnorganized` to the `IP` Property 
      * Appends each new object to the $ips array

5. `$ips | Where-Object { $_.IP -ilike "10.*" }`

   * Prints out all objects within the `$ips` array that's property (`$_.IP`) has string containing `"10.*"`


### [ApacheLogs.ps1](#main-script)

**What it does**

* Reads the Apache access.log
* Filters log lines that match the specified file path, HTTP code, and browser by the user
* Extracts the IP addresses from those filtered lines using a specified regex
* Normalizes each match into a `[pscustomobject]` with an IP property
* Groups and counts repeating IPs to show which addresses matched and how many times
* Returns a table with the `Count` and `Name` (IP)

**How it works**

1. `function Get-ApacheIPs {
    param (
        [string]$page,
        [string]$code,
        [string]$browser
    )`

* Defines the name for a function that takes multiple parameters from the user
   * $page --> file path
   * $code --> HTTP status code
   * $browser --> browser identifier inside the User-Agent

2. `$logs = Get-Content C:\xampp\apache\logs\access.log`

   * Loads each log line from `\access.log`as a string into the array

3. `$filtered = $logs | Where-Object {
    $_ -like "*$page*" -and
    $_ -like "*$code*" -and
    $_ -like "*$browser*"
}
`

   * Keeps only lines that contain all three parameters and puts them in the $filtered array

4. `[regex] "\d{1,3}(\.\d{1,3}){3}"`

   * Matches four 1-3 digit (Ex: 1, 10, 100) groups separated by dots 

5. `$ipsUnorganized = $regex.Matches($notfounds)`

   * Runs the regex against `$notfounds` and returns a collection of match objects
   * Saves all the matching objects into an array `$ipsUnorganized`

6.  <img width="449" height="65" alt="image" src="https://github.com/user-attachments/assets/796ed776-f994-4153-a025-f966857b783a" />

   * `$ips`: Starts an empty Array
   * `for ($i = 0; $i -lt $ipsUnorganized.Count; $i++)`: loops through `$ipsUnorganized` until every match object has been selected
   *  `$ips += [pscustomobject]@{ "IP" = $ipsUnorganized[$i].Value`
      * Creates a structured object 
      * Assigns each index's (`[$i]`) value in `$ipsUnorganized` to the `IP` Property 
      * Appends each new object to the $ips array



