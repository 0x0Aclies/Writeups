# Task 5

our mission this time is to forge the JWT token take an admin access and get the flag

![01_task](images/task5/01_task.png)

=============================================================================================================

firstly visit the target endpint

![02_web](images/task5/02_web.png)

it refuse the get method intercept and go to repeater then edit it

=============================================================================================================

change to POST and use the credentials to take a JWT token 

![03_burp](images/task5/03_burp.png)

=============================================================================================================

go to JWT.io examine it and edit it

![04_jwt](images/task5/04_jwt.png)

=============================================================================================================

change the from 2 to 1 then change the role to admin

![05_jwt](images/task5/05_jwt.png)

=============================================================================================================

finally use this JWT toekn to get the flag inside the user profile 

![06_flag](images/task5/06_flag.png)

GOT it

=============================================================================================================

All Tasks Done

![07_done](images/task5/07_done.png)

Good Bye Hackers
