# Task 3

this time we attack a REST API and it uses a Json format to communicate , it's running on port 1337 and we have credentials , the path : sign in using given credentials => take a JWT token => decode the JWT to show it's  content => using it to create a new user with role:1 (admin) => sign in using the new created user => visit /api/users/me to show this user data and get the flag

but we need to know the endpoints so let's start

![01_task](images/task3/01_task.png)

=============================================================================================================

let's visit the service port and show the listed files and gathering information

![02_term](images/task3/02_term.png)

=============================================================================================================

files.html isn't directly accessable 

![03_web](images/task3/03_web.png)

=============================================================================================================

nice this file contain a comment tells us rate limiting doesn't work yet 

![04_web](images/task3/04_web.png)

=============================================================================================================

users.json contain the admin email,username and also (role=1) useful for us if we need gain admin access 

![05_web](images/task3/05_web.png)

=============================================================================================================

token_api.py : the most interesting file cuz it has a JWT_Secret and we will use it to sign JWT tokens 

![06_web](images/task3/06_web.png)

=============================================================================================================

server.js : contains what we need for now (Routes) 

api/auth/local : sign in 

api/users : create new users

api/users/me : current user data 

we need them

![07_web](images/task3/07_web.png)

=============================================================================================================

now we will sign in using given credentials to get JWT token and create the new user

![08_burp](images/task3/08_burp.png)

=============================================================================================================

here we create the new user with role:1 admin using the another account token

![10_burp](images/task3/10_burp.png)

=============================================================================================================

login using the new user credentials 

![11_burp](images/task3/11_burp.png)

=============================================================================================================

just retrieve the profile and get the flag 

![12_flag](images/task3/12_flag.png)

solved , all we do register a new user  only .
