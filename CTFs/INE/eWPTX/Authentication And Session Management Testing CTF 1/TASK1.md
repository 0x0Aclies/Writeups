# Task 1

username enumeration task you just we try to show the difference responses untill find the statement or the word that you will use to match the actual usernames so firstly you will try (unknown names, passwords) , (known name,unknown password) or both unknowns the idea behind this technique also used in another attacks specially injection attaks more specially blind based 

first look at api doc to gathering useful information 

![01_term](images/task1/01_term.png)

=============================================================================================================

try login using eliot and invalid password => invalid username (maybe this is the actual response or tis user deleted or ...)

![02_burp](images/task1/02_burp.png)

=============================================================================================================

let's remove the password field : the same

![03_burp](images/task1/03_burp.png)

=============================================================================================================

let's use a script or a tool and using a wordlist to gathering usernames

![04_term](images/task1/04_term.png)

found 2 users : admin and vagrant 

=============================================================================================================

this is a profile endpoint to show if the user exist or not like hacker in this example  

![05_burp](images/task1/05_burp.png)

=============================================================================================================

try vagrant and get the flag.

![06_burp](images/task1/06_burp.png)


Done.
