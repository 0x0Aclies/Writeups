# Task 1

from the description we can determine there is  a second order SQLI the main idea there is 2 endpoints one of them takes our payload and don't execute it and act safely but there is another endpoint that execute our payload and act unsafe , we have 2 endpoints register (safe) , profile (unsafe) and we have test accounts let's continue

![01_task](images/task1/01_task.png)

=============================================================================================================

let's visit the register endpoint and make a request

![02_term](images/task1/02_term.png)

=============================================================================================================

let's observe this request in burp and take the data line to pass it to sqlmap 

![04_burp](images/task1/04_burp.png)

=============================================================================================================

in sqlmap we give it the first URL with it's request data and the second URL

![03_term](images/task1/03_term.png)

=============================================================================================================

sqlmap find it and it tells us that is a time based and there is 4 DBs one of them called injectvault 

![05_term](images/task1/05_term.png)

=============================================================================================================

now show its tables 

![06_term](images/task1/06_term.png)

interesting , there is a Flag1 table

=============================================================================================================

let's dump this DB's table data

![07_term](images/task1/07_term.png)

=============================================================================================================

Got it .

![08_flag](images/task1/08_flag.png)

Bye
