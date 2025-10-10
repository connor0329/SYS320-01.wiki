# Lab


### 1. Write a PowerShell function that Scrapes the table from the web page and saves the content to a custom object.

<img width="567" height="433" alt="image" src="https://github.com/user-attachments/assets/b8bbff01-9bf8-40b0-8c7a-a8c2271d10d6" />


<img width="353" height="582" alt="image" src="https://github.com/user-attachments/assets/81839f52-d097-46dd-aeaa-ae5d2866ad9d" />


### 2. Lets improve on it. Days property does not seem very standard. We can turn it to an array by a translator function

<img width="334" height="263" alt="image" src="https://github.com/user-attachments/assets/597b6d97-06ff-47e6-94b7-1e832a18c515" />


### 3. List all the classes of the instructor Furkan Paligu

<img width="702" height="122" alt="image" src="https://github.com/user-attachments/assets/8075f021-e4d8-4ac3-98c7-7c2f5d5619a2" />


<img width="267" height="555" alt="image" src="https://github.com/user-attachments/assets/73927be5-ad23-4118-bca7-246b15e25c0f" />


### 4. List all the classes of JOYC 310 on Mondays, only display Class Code and Times. Sort by Start Time

<img width="690" height="49" alt="image" src="https://github.com/user-attachments/assets/ad0b681e-88c9-4873-9d27-7b0c063780e7" />


<img width="259" height="187" alt="image" src="https://github.com/user-attachments/assets/02695a09-1764-44e7-bfef-609880e29b0e" />


### 5. Make a list of all the instructors that teach at least 1 course in one of the courses: SYS, NET, SEC, FOR, CSI, DAT. Sort by name and make it unique

<img width="620" height="176" alt="image" src="https://github.com/user-attachments/assets/851d3283-c31a-40fd-a445-75c4ba88a7cb" />


<img width="312" height="507" alt="image" src="https://github.com/user-attachments/assets/1d108989-1f5b-4cf3-991f-c2c9ce564fa7" />


### 6. Group all the instructors by the number of classes they are teaching, sort by the number of classes they are teaching

<img width="826" height="46" alt="image" src="https://github.com/user-attachments/assets/8f309e5e-8890-4286-96af-62fa2aed7523" />


<img width="261" height="574" alt="image" src="https://github.com/user-attachments/assets/247b45f3-d7b8-4d88-99e6-402cdf3fa94a" />



# Breakdown of Code

### [gatherClasses.ps1](#1-Write-a-PowerShell-function-that-Scrapes-the-table-from-the-web-page-and-saves-the-content-to-a-custom-object)

**What it does**

The `gatherClasses.ps1` extracts structured data from an HTML table on a web page and organize it into a PowerShell object that can be easily manipulated and queried. This script scrapes course information from a college course listing webpage and returns it as a collection of custom objects

**1. Fetching the Web Page**

`$page = Invoke-WebRequest -TimeoutSec 2 http://10.0.17.19/Courses2025FA.html`

* Uses `Invoke-WebRequest`, Powershell's cmdlet for making HTTP request
   * Opens a web browser and loads the page, but captures the HTML code and metadata instead of actually displaying it 
* The `-TimeoutSec 2` param sets a maximum wait time of two seconds for the server to respond 
* Stores the result in the `$page` variable, which has not just raw HTML but an object with many useful properties 
* Creates a parsed representation of the webpage that we can interact with

**2. Accessing the HTML Structure**

`$trs = $page.ParsedHtml.body.getElementsByTagName("tr")`

* `ParsedHtml` property gives access to the Document Object Model (DOM) structure 
* `.body` accesses the body element containing all visible webpage content 
* `getElementsByTageName("tr")` is a DOM method that locates every table row ("tr") element in the HTML
   * Returns and array-like collection of all table rows that is stored in the `$trs` variable
* The parsed structure allows you to navigate the HTML like a tree of elements instead of working with raw text

**3. Preparing for Data Collection**

`FullTable = @()`

* Creates an empty array using the `@()` syntax
* Gives storage spave for collecting data as each table row is processed 
* The array grows as items are added during the loop

**4. Looping through each row**

`for($i=1; $i -lt $trs.Length; $i++){`

* Starts at index 1 instead of 0 to skip the header row 
   * The first row (index 0) normally has headers like "Class Code" and "Instrcutor"
* Continues while $i is less than the total number of rows 
* Increments $i by one after each iteration to move to the next row

**5. Extracting Cell Data**

`$tds = $trs[$i].getElementsByTagName("td")`

* Accesses one specific table row using `$trs[$i]`, where `$i` represents the current loop position
* Calls `getElementsByTageName("td")`to retrieve all table data cells within that row 
   * Each cell contains one piece of information like class code, title, or instructor name
* Stores the collection of cells in `$tds`, which you can accessed by index
* Creates a structured way to access individual pieces of data from the current row 

**6. Handling the Time Field**

`$Times = $tds[5].innerText.Split("-")`

* The time field has both the start and ending times in a single cell, Ex: "9:00-10:50"
* `innerText` property extracts only the visible text, removing any HTML tags
* 'Split("-")' method breaks the string into an array with the hyphen (-) as the seperator
* After splitting, `Times[0]` hold the start time and `Times[1]` holds the end time 
* Index 5, in `$tds[5]` is the column (cell) that contains the start and end time

**7. Building Custom Objects**


<img width="527" height="142" alt="image" src="https://github.com/user-attachments/assets/2a306ab8-6c93-40f2-bd45-28500a17487a" />


* `[PSCustomObject]` creates an object that is used for data representation
* `@{}` defines a hashtable where each key-value pair represents a property name and its value 
   * Specific indexes access specific columns in the HTML table (`$tds[0]` is the first column containing the class code
* `innerText` extracts the visible text 
* The += operator appends each newly created object to the $FullTable array
* This process repeats for each row, eventually building a complete structured dataset

**8. Understanding the Index Mapping**

<img width="254" height="112" alt="image" src="https://github.com/user-attachments/assets/3f47d303-d458-48cc-a59c-29ff5fd3c503" />

* Index numbers (0,1,4,5,6,9) directly correspond to column positions in the HTML table

<img width="712" height="250" alt="image" src="https://github.com/user-attachments/assets/4a9e9611-8aea-4d5c-bf09-8fbe59bfea1a" />

* As you can see in this image when I hover over the first element in the table row, it highlights the Class code column, which corresponding's index would then be 0

**Returning the Results**

`return $FullTable`

* After processing every row, returns the complete $FullTable array
* Makes the collected data available to whatever code happens to call this function
* When another script dot-sources this file and calls `gatherClasses()`, they will receive the array of course objects


### [daysTranslator()](#2-Lets-improve-on-it-Days-property-does-not-seem-very-standard-We-can-turn-it-to-an-array-by-a-translator-function)

**What it does**

The `daysTranslator.ps1` script transforms abbreviated day codes (like "M, W, F") into full readable day names.


**1. Function Definition with Parameter**

`function daysTranslator($FullTable)`

* Defines a function named `daysTranslator` that accepts one parameter
   * `$FullTable` is the parameter that will receive the array of course objects

**2. The Main Processing Loop**

`for($i=0; $i -lt $FullTable.Length; $i++)`

* Iterates through every course object in the `$FullTable` array
* Starts at index 0 because were working with data objects, not an HTML table with headers, unlike the first script (`gatherClasses()`)
   * Continues while $i is less than the total number of items in the array
   * Increments $i after each iteration to move to next course
* This loop allows to modify each course's day info individually

**3. Initializing the Days Array**

`$Days = @()`

* Creates a new empty array to store full day names for the current course
* This happens inside the loop so each course gets its own `$Days` array
* The array will hold strings like "Monday", "Tuesday", ect.
* This array gets rebuilt from scratch for each course 

**4. Pattern Matching for Monday, Wednesday, Thursday, and Friday**

`if($FullTable[$i].Days -ilike "M"{ $Days += "Mondays"c})`

* Accessing the current course using `$FullTable[$i]`, where `$i` is the loop position
* Gets the `Days` property, which contains abbreviations like "M,W,F" 
   * Pulls the `Days` property from the `pscustomtable` in the `gatherClasses()` function
* Checks if the `Days` string contains the letter "M"
   * If a match is found, appends the string "Monday" to the `$Days` array using the `+=` operator

**5. Pattern Matching for Tuesday**

`if($FullTable[$i].days -ilike "*[T,W,F]*"){ $Days += "Tuesday" }`

* Handles the edge case where "T" appears alone without being followed by other characters
* The asterisks `*` are wildcards that match any characters
* The brakcets `[T,W,F]` create a character class matching any single charcater inside 
   * The pattern reads as: "matches if T is followed by W, F, or another T"
   * Any pattern excluding "TH" would indicate Tuesday

**6. Replacing the Abbreviated Days**

`$FullTable[$i].Days = $Days`

* Takes the `$Days` array you built and assigns and replaces it directly to the Days property of the current course object
   * Overwrites the original abbreviated value (like "MWF")
* The course object is modified in place instead of making a new object


### [Furkan.ps1 Part 1](#3-List-all-the-classes-of-the-instructor-Furkan-Paligu)

**What it does**

The `Furkan.ps1` script uses script integration and data filtering techniques in PowerShell. It applies specific filtering to extract only courses taught by a particular professor, "Furkan Paligu"

**1. Building the Data Pipeline with Select-Object**

`$FullTable | Select-Object "Class Code", Instructor, Location, Days, "Time Start, "Time End" |`

* `$FullTable` has the complete dataset returned from the daysTranslator function with all course information
* `Select-Object` narrows down which properties (columns) you want to display
   * Property names with spaces (like "Class Code", "Time Start", and "Time End") must be enclosed with quotes ""
   * Single word properties (like Instructor, Location, Days) don't require quotes
* This operation creates a new set of objects that contain only these specified properties

**2. Filtering with Where-Object**

`Where-Object { $_.Instructor -eq "Furkan Paligu" }`

* `Where-Object` is PowerShell's filtering cmdlet that evaluates each object against a condition
* The dot notation `$_.Instructor` accesses the Instructor property of the current object
* Only objects where the Instructor property equals "Furkan Paligu" pass through this filter
* The result is the filtered collection containing only courses taught by the specific instructor


### [Furkan.ps1 Part 2](#4-List-all-the-classes-of-JOYC-310-on-Mondays-only-display-Class-Code-and-Times-Sort-by-Start-Time)

**What it does**

This script finds all courses that meet on Monday in a specific location (JOYC 310), then presents them in a time ordered format showing when each class starts and ends along with the course code

**1. Multi Condition Filtering with Where-Object**

* This `Where-Object` script block contains two separate conditions combined with the `-and` operator
   * The first condition `{$_.Location -ilike "JOYC 310"}` checks if the course's location matches the building and room number
   * The second condition `{$_.days -ilike "Monday"}` examines whether the `Days` property contains "Monday"
   * The `-and` operator makes sure both conditions to be true for a course to pass through the filter

**2. Sorting the Results**

`Sort-Object "Time Start" |`

* After filtering, we have our target courses, but they're in whatever order they happened to appear in the original data
* Were sorting by "Time-Start" using `Sort-Object` 
   * This arranges courses chronologically, showing the earliest class first and last class, last 

**Selecting the Final Output Columns**

`Select-Object "Time Start", "Time End", "Class Code"`

* This final `Select-Object` determines exactly which properties appears in the output
   * "Time Start" appears first, followed by "Time End", then "Class Code"


### [Furkan.ps1 Part 3(1)](#5-Make-a-list-of-all-the-instructors-that-teach-at-least-1-course-in-one-of-the-courses-SYS-NET-SEC-FOR-CSI-DAT-Sort-by-name-and-make-it-unique)

**What it does**

This script identifies and prints out all instructors teaching courses in specific IT or Computer Science related departments (SYS,NET,FOR,CSI,DAT) 

**1. Filtering with Multiple OR Conditions**

<img width="590" height="100" alt="image" src="https://github.com/user-attachments/assets/797b0dd5-bcd9-41f7-8709-f7aaccf90949" />


* This `Where-Object` contains six separate conditions joined by `-or` operators
   * Any matching single condition is good enough for an object to pass through
* Each condition follows the same pattern, it accesses the "Class Code" property of the current course object using `$_."Class Code"`
   * The wildcard asterisk (`*`) is important because it matches any charcater that follow "SYS" (EX: SYS 328-01, SYS 401-02, ect.)

**2. Extracting Only the Instructor Property**

`Select-Object "Instructor" |`

* At this point in the pipeline each course still contains all of its properties (Class,Code,Location,Days,Time Start,Time End,Instructor)
* Creates a set of new objects that contain only the `Instructor` property

**Removing Duplicates with Sort-Object -Unique**

`Sort-Object "Instructor" -Unique`

* Serves two purposes here, alphabetically organizes the instructor names and eliminates duplicates
* The `-Unique` parameter is the key feature, tells PowerShell to keep only the first occurrence of each distinct value

**3. Storing and Displaying the Result**

`$ITSInstructors`

* The entire pipelines output is stored int the variable `$ITSInstructors`


### [Furkan.ps1 Part 3(2)](#6-Group-all-the-instructors-by-the-number-of-classes-they-are-teaching-sort-by-the-number-of-classes-they-are-teaching)



