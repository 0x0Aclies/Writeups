# Task 2

actually from the description we solve it 😂 JSON payload , non-relational (document store), Authentication Bypass very obvious , It is a NO SQLI  

![01_task](images/task2/01_task.png)

=============================================================================================================

this is the endpoint and it's accept Post method requests not Get 

![02_web](images/task2/02_web.png)

=============================================================================================================

intercept the request and send it to repeater and change it's method and write the body request data and see the response 

![03_burp](images/task2/03_burp.png)

okay, unauthorized we are in the right way 

=============================================================================================================

let's make the value of the admin's  password != null or space or any value that make the condition equal true to bypass it

![04_flag](images/task2/04_flag.png)

we got the flag and solve it more easy 
