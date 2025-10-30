# Lab

### 1. Create a function called `checkUser` in `Users.ps1` that:

- Checks if User exists
- If user exists return true, if user doesn't exist return false

<img width="385" height="129" alt="image" src="https://github.com/user-attachments/assets/3a3923cd-4411-4d9f-b734-de7ae0464682" />


### 1A. Check the given username with `checkUser` that:

- If false is returned, continue with the rest of the function
- If true is returned, do not continue and inform the user

<img width="513" height="119" alt="image" src="https://github.com/user-attachments/assets/e0bc5c5e-fe6f-48a7-90d9-81c77a8bca6e" />





# Breakdown of Code 

### [`function checkUser`](#1-Create-a-function-called-checkUser-in-Users.ps1-that)

**What it does**

The checkUser function is used to determine wether a specific user exists on the local Windows system being used. It returns a simple boolean value ($true or $false) 

**1. Function Definition and Parameter**

`function checkUser($name){`

* The function takes a parameter `$name`, which represent the username to check
* The $name parameter is defined in `main-1.ps1` as such below:

<img width="442" height="64" alt="image" src="https://github.com/user-attachments/assets/bdafa015-14e1-4478-8cbf-d624d28ee0a6" />

   * `Users.ps1` dot sources, `main-1.ps1` to call the $name variable defined in `Users.ps1`
 