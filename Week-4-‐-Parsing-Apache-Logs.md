




# Notable commands

### **Get-Content**



 reads the contents of a file and outputs it line by line (just like "cat" from linux)
   
   Ex: $logsNotformatted = Get-Content C:\xampp\apache\logs\access.log



### **@()** 



Used to create an array

* $a = @(1,2,3) makes an array
* $a = @() makes an empty array 
   
Ex: $tableRecords = @()

### **for($i=0; $i -lt $logsNotformatted.Count; $i++)** 



Creates a for loop that goes through each line in the $logsNotFormatted array

* $i=0 --> Starts the Counter at 0 
* $i -lt $logsNotformatted.Count --> Keeps looping as long as $i is less than the total number of "$logsNotformatted.Count"
* $i++ --> After each loop add 1 to $i

### **$words = $logsNotformatted[$i].Split("")** 



Function to split string up word by word and assign it to the variable "words" which becomes an array of each word

* $logNotformatted[$i] --> grabs one log line 
* .Split("") 
* $words = becomes an array of all of the words

Example : 

Say you have a one liner of string like this "127.0.0.1 - - [25/Sep/2025:14:32:10 -0400] "GET /index.html HTTP/1.1" 200 1024"

After the split:

<img width="349" height="221" alt="image" src="https://github.com/user-attachments/assets/90c96ee6-618b-4ac3-a164-c134ed69d565" />

-----------------------------------------------------------------------------------------------------------------------------------------------------------

<img width="523" height="123" alt="image" src="https://github.com/user-attachments/assets/5b5c7c8f-f447-4a70-b255-f3ef68f8b012" />

Creates a pscustomobject for each line and assigns each index in the `$words` array a property

   * `$words[0]`: IP address 
   * `$words[3]`: Timestamp 
   * `$words[5]`: Request Method 
   * `$words[6]`: Requested Page
   * `$words[7]`: Protocol Version
   * `$words[8]`: Response code 
   * `$words[10]`: Referrer


### **return $tableRecords | Where-Object { $_.IP -ilike "10.*" }**



### **$tableRecords = ApacheLogs1**

Calls the function `ApacheLogs1` and stores the results in `$tableRecords`

### **$tableRecords | Format-Table -AutoSize -Wrap**

Displays the results in a clean table with automatic column sizing and wrapping for long objects







