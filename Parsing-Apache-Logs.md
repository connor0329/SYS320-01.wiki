




### Notable commands

**Get-Content**: reads the contents of a file and outputs it line by line (just like "cat" from linux)
   
   Ex: Get-Content C:\xampp\apache\logs\access.log

**@()** : Used to create an array
* $a = @(1,2,3) makes an array
* $a = @() makes an empty array 
   
Ex: $tableRecords = @()

**for($i=0; $i -lt $Variable.Count; $i++) {** : Creates a for loop that says "Start at the first line, go until the last line, one by one"
* $i=0 --> Starts the Counter at 0 
* $i -lt $Variable.Count --> Keeps looping as long as $i is less than the total number of "$Variable.Count"
* $i++ --> After each loop add 1 to $i




