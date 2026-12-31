# Task 3

the description needs from us to change our access level to admin

![01_briefing](images/task3/01_briefing.png)

=============================================================================================================

firstly login using given credentials 

![02_login](images/task3/02_login.png)

=============================================================================================================

intercept a request after login then analyze the JWT token in the cookie header in jwt.io

![03_burp](images/task3/03_burp.png)

=============================================================================================================

nice there is a parameter called admin:"false"

![04_jwt](images/task3/04_jwt.png)

=============================================================================================================

you can can change from the same site or by a script we do both and change to admin:"true" 

![05_term](images/task3/05_term.png)

=============================================================================================================

copy the new token value then use it again in the same request

![06_flag](images/task3/06_flag.png)

yes, got it the flag appear

=============================================================================================================

submitted

![08_done](images/task3/08_done.png)

done
