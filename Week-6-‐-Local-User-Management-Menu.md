# Lab

### 1. Create a function called `checkUser` in `Users.ps1` that:

- Checks if User exists
- If user exists return true, if user doesn't exist return false

<img width="385" height="129" alt="image" src="https://github.com/user-attachments/assets/3a3923cd-4411-4d9f-b734-de7ae0464682" />


### 1A. Check the given username with `checkUser` that:

- If false is returned, continue with the rest of the function
- If true is returned, do not continue and inform the user

<img width="513" height="119" alt="image" src="https://github.com/user-attachments/assets/e0bc5c5e-fe6f-48a7-90d9-81c77a8bca6e" />


### 2. Create a function called `checkPassword` in `StringHelper.ps1` that

- Checks if the given string is at least 6 characters
- Checks if the given string contains at least 1 special character
- If the given string does not satisfy conditions, returns false
- If the given string satisfies the conditions, returns true

<img width="614" height="138" alt="image" src="https://github.com/user-attachments/assets/6d042a15-93fa-4a1c-98a5-8c7c0d825b98" />


### 2A. Check the given password with your `checkPassword` function

- If false is returned, do not continue and inform the user
- If true is returned, continue with the rest of the function


### 3. Change the selected line so that the 90 days should be taken from the user

**Before**

<img width="522" height="116" alt="image" src="https://github.com/user-attachments/assets/8c559baa-b4a2-4d13-9dad-d759700f4dd9" />

**After**

<img width="518" height="94" alt="image" src="https://github.com/user-attachments/assets/92bb3916-59c4-4b5c-a8c9-e1c4aebe8d40" />


### 4. Create another choice "List at Risk Users" that:

- Lists all the users with more than 10 failed logins in the last <User Given> days

<img width="565" height="100" alt="image" src="https://github.com/user-attachments/assets/385ab9b8-9f17-45e2-a159-861e25c99e5c" />


# Breakdown of Code 

### [`function checkUser`](#1-create-a-function-called-checkuser-in-usersps1-that)

**What it does**

The checkUser function is used to determine wether a specific user exists on the local Windows system being used. It returns a simple boolean value ($true or $false) 

**1. Function Definition and Parameter**

`function checkUser($name){`

* The function takes a parameter `$name`, which represent the username to check
* The $name parameter is defined in `main-1.ps1` as such below:

<img width="442" height="64" alt="image" src="https://github.com/user-attachments/assets/bdafa015-14e1-4478-8cbf-d624d28ee0a6" />

   * `Users.ps1` dot sources, `main-1.ps1` to use the $name variable defined in `Users.ps1`

**2. Querying the Local User Database**

`$getUser = Get-LocalUser | Where-Object { $_.name -ilike $name }`

* Get-LocalUser is a PowerShell cmdlet that queries Windows local user account database and returns all user accounts on the system
   * The output is then filtered using `Where-Object` with a condition to be met, `$_.name -ilike $name`
   * The `$_.name` expression accesses the **name** property of the user account objects returned by `Get-LocalUser`, while `-ilike $name` is a comparison against the functions parameter `$name`

**3. Evaluating if the User Exists**

<img width="120" height="83" alt="image" src="https://github.com/user-attachments/assets/ec6d1c99-3e6b-4196-a97d-f55fe19a6b72" />

* The `if` statement evaluates `$getUser`, where any value evaluates to `$true` or empty evaluates to `$false` 
   * When a matching user was found, the function will return $true an exit, while if no matches are found, the `else` block returns `$false`

### [Implementing `checkUser`](#1A-Check-the-given-username-with-checkUser-that)

**What it Does**

This validation check prevents the creation of duplicate user accounts by verifying whether a username already exists in the system

**1. The Validation Statement**

<img width="216" height="50" alt="image" src="https://github.com/user-attachments/assets/8a9cb7e8-f908-4904-8247-6f1205863118" />

* The `if` statement calls the `checkUser` function passing the `$name` variable that was taken from the user's input
   * The `checkUser` function returns `$true` if a user with that name exists on the system or $false if no user is found
   * If the function returns $true (user exists) the if statement runs; if it's $false (user doesn't exist) the if statement is skipped and execution continues to the password validation
* The `continue` statement skips the remaining code and jumps back to the beginning of the loop, which prompts the user to enter their `$name` (username) again


### [`checkPassword`](#2-create-a-function-called-checkpassword-in-stringhelperps1-that)

**What it Does**

The `checkPassword` function validates that the user-give password meets minimum security requirements before allowing for account creation

**1. Function Definition and Parameter**

`function checkPassword($password)`

* The function accepts one parameter `$password`, which is a SecureString object
* The password comes from `Read-Host -AsSecureString` which encrypts the input in memory

<img width="496" height="66" alt="image" src="https://github.com/user-attachments/assets/359495ec-02c5-4033-b66a-8d3eb9a01bf1" />


**2. Converting SecureString to Plain Text**

`$plainPassword = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto([System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($password))`

* Converts the user given password back into a regular string variable that can be used, and or examined with length checks and pattern matching, and stores it in `$plainPassword`

**3. Validating Password Requirements**

<img width="610" height="137" alt="image" src="https://github.com/user-attachments/assets/10aca737-2819-4f8b-8a9b-b4542d55a994" />

* The `if` statement combines four separate requirements using the `-and` operator, meaning ALL conditions must be true for the expression to be true
* `$plainPassword.Length -ge 6` checks that the user given password has at least 6 characters using the `ge` (greater than or equal) operator
* `$plainPassword -match "[0-9]"` uses regex pattern matching to verify the password contains at least one digit (0-9), where the `-match` operator returns true if the pattern is found
* `$plainPassword -match "[a-zA-Z]"` checks for at least one letter (uppercase or lowercase) that includes all letter from a-z and A-Z
* `$plainPassword -match "[^a-zA-Z0-9]"` searches for special characters by using the `^` inside brackets to means "NOT". so this pattern matches anything that isn't a letter or number (symbols like !,@,#,$,ect.)

**4. Handling Validation Failure**

<img width="605" height="134" alt="image" src="https://github.com/user-attachments/assets/4ae86416-2ec8-47bf-988d-4e66cf601371" />

* If any single requirement fails (password too short, missing numbers, missing letters, or missing special characters), the entire condition evaluates to `$false` and the `else` block executes


### [Implementing `checkPassword`](#2A-check-the-given-password-with-your-checkpassword-function)

**What it Does**

This validation check makes sure the password meets the system's security requirements by calling the `checkPassword` function and blocking account creation if the password is too weak

**1. The Validation Statement**

<img width="244" height="63" alt="image" src="https://github.com/user-attachments/assets/ab6a4f09-309a-4bb1-8a4d-31339462c0b7" />

* The `if` statement uses the `-not` operator applied to the result of `checkPassword $password`, making the condition `$true` when the password is invalid rather than valid
* By using the `-not` operator the logic reads as "if the password is NOT valid"   when `checkPassword` returns `$false` (invalid password) `-not $false` become `$true` executing the code within the `if` statement


### [User Given Days](#3-change-the-selected-line-so-that-the-90-days-should-be-taken-from-the-user)

**What it Does**

This modification transforms the log query functions from using a hardcoded 90 day loopback period to accepting user-given days

**The Original Hardcoded Approach:**

`$userLogins = getLogInAndOffs 90`

* The original code passed the number `90` directly to the `getLogInAndOffs` function, meaning every search would look back exactly 90 days regardless of user needs

**1. The Fixed User Input Approach**

`$numberDays = Read-Host -Prompt "Number of Days for User Logs"`

* `Read-Host` pauses the script execution and displays the prompt text, waiting for the user to type a value before continuing
* Whatever the user types is captured as string and stored in the `$numberDays` variable to be passed to the `getLogInAndOffs` function

**2. Passing the User-Defined Value**

`$userLogins = getLogInAndOffs $numberDays`

* Instead of passing the hardcoded `90`, this line now passes the `$numberDays` variable containing whatever the user entered
* The `getLogInAndOffs` function receives this value through its `$timesBack` parameter


### [List at Risk Users](#4-create-another-choice-list-at-risk-users-that)

**What it Does**

Option 9, list at risk users, provides a security monitor that identifies potentially compromised or targeted user accounts by detecting patterns of failed login attempts

**1. Capturing the Time Range**

`$numberDays1 = Read-Host -Prompt "Number of Days for User Logs"`

* This is broken down in the above breakdown for "User Given Days"


**2.Retrieving Failed Login Data**

`$failedLogins = getFailedLogins $numberDays1 | Group-Object -Property User | Where-Object { $_.Count -gt 10 }`

* `getFailedLogins $numberDays1` calls a function from `Event-Logs.ps1` that queries the Window Security event log for "Event ID 4265" (failed login attempts) within the specified time range
   * It returns an array of custom objects where each object represent one failed login event with properties like Time, User, and Event 
* The pipe operator sends these failed login event to `Group-Object -Property User`, which organizes all events by the `User` property 
   * This creates grouped objects where each group represents represents one unique user and contains a Count property that shows how many failed logins that user had
* `Where-Object { $_.Count -gt 10 }` filters the grouped results to keep only the users whose Count property is greater than 10


**Displaying the Results**

`Write-Host ($failedLogins | Select-Object Name, Count | Format-Table | Out-String)`

* `Select-Object Name, Count` narrows the output to just two properties, the username (`Name`), and the number of failed logins (`Count`)
* `Format-Table` arranges the results in a column table format with headers 
* `Out-String` converts the formatted table into a single string object, which is needed because `Write-Host` expects string input and without this conversion the table formatting wouldn't display proper;ly