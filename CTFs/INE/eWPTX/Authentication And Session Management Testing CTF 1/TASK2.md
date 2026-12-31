# Task 2

this challenge combine with recon and weak authorization vulnerabilities , Our goal is to access the admin panel 

![01_term](images/task2/01_term.png)

=============================================================================================================

let's visit directly 

![02_src](images/task2/02_src.png)

403 forbidden , let's analyze the code

=============================================================================================================

oh found a comment that contain *auth admin* cookie (refactor (to do))

![03_burp](images/task2/03_burp.png)

=============================================================================================================

let's intercept the request in burp and send it to repeater for analyzing 

![04_burp](images/task2/04_burp.png)

=============================================================================================================

add a cookie header *auth admin* = true 

![05_burp](images/task2/05_burp.png)

got the flag

=============================================================================================================

also try *auth admin* = 1

![06_done](images/task2/06_done.png)

nice also worked 

Bye hackers 
