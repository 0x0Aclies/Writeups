# Task 2

this challenge combine with recon and weak authorization vulnerabilities , Our goal is to access the admin panel 


![01_task](images/task3/01_task.png)

=============================================================================================================
let's visit directly 

![01_term](images/task2/01_term.png)

403 forbidden , let's analyze the code

=============================================================================================================

oh found a comment that contain *auth admin* cookie (refactor (to do))

![02_src](images/task2/02_src.png)

=============================================================================================================

let's intercept the request in burp and send it to repeater for analyzing 

![03_burp](images/task2/03_burp.png)

=============================================================================================================

add a cookie header *auth admin* = true 

![04_burp](images/task2/04_burp.png)

got the flag

=============================================================================================================

also try *auth admin* = 1

![05_burp](images/task2/05_burp.png)

nice also worked 

=============================================================================================================

![06_done](images/task2/06_done.png)

Bye hackers 
