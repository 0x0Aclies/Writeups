# Task 2

our goal is to get the access and get the users details 

![01_task](images/task2/01_task.png)

=============================================================================================================

in the constants page we found => a username and a pin we will use them but we need firstly determine the endpoint 

![02_jadx](images/task2/02_jadx.png)

=============================================================================================================

below this screen you can show the function send a request to the login endpoint (Demo_user & password) we already have both

![03_jadx](images/task2/03_jadx.png)

=============================================================================================================

we found the both endpoints we need , the first one to retrieve the users details and the second one to access the app using our credentials 

![04_jadx](images/task2/04_jadx.png)

=============================================================================================================

let's login and get the token

![06_burp](images/task2/06_burp.png)

=============================================================================================================

now let's use this token to be authenticated and retrieve the flag value 

![07_flag](images/task2/07_flag.png)

DONE
