# Task 1

we must login using j.smith and bypass the login 

![01_task](images/task1/01_task.png)

=============================================================================================================

firstly let's get the apk and make some  static analysis 

![02_adb](images/task1/02_adb.png)

=============================================================================================================

it takes from us username and password and check it's not null , nice

![03_jadx](images/task1/03_jadx.png)

=============================================================================================================

nice there  is and X-user-role header note it we may need it letter.

![04_jadx](images/task1/04_jadx.png)

=============================================================================================================

the login also expect from us a username and a password

![05_jadx](images/task1/05_jadx.png)

=============================================================================================================

important endpoints note them also we will use them letter.

![06_jadx](images/task1/06_jadx.png)

=============================================================================================================

try SQLI in the password value field to make it always = true  (we will use this token to be authenticated in coming tasks)

![07_flag](images/task1/07_flag.png)

nice, solved and got the flag
