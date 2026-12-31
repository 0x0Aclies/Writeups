# Task 4

this is a JWT Signing vulnerability so we will need the jwt secret then change the role and send a request 

![01_task](images/task4/01_task.png)

=============================================================================================================

we found the secret in constants file let's go to JWT and take  the previous token

![02_jadx](images/task4/02_jadx.png)

=============================================================================================================

now we will change the role and put the secret to sign the token

![03_jwt](images/task4/03_jwt.png)

=============================================================================================================

the old token

![04_burp](images/task4/04_burp.png)

=============================================================================================================

after edit the role to faculty 

![05_flag](images/task4/05_flag.png)

Nice we got the flag , the challenges in the mobile and the web don't appear more different from each others 
