




# Notable commands

### **Get-Content**: reads the contents of a file and outputs it line by line (just like "cat" from linux)
   
   Ex: $logsNotformatted = Get-Content C:\xampp\apache\logs\access.log

**@()** : Used to create an array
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

$words[0]  = 127.0.0.1       # client IP
$words[1]  = -               
$words[2]  = -               
$words[3]  = [25/Sep/2025:14:32:10
$words[4]  = -0400]
$words[5]  = "GET
$words[6]  = /index.html
$words[7]  = HTTP/1.1"
$words[8]  = 200
$words[9]  = 1024




