# Task 2

If you don't see the previous task please see it first then continue with me , this time the flag in the DNS Look up serviece in (WS) endpoint and it's a SQLI 

![01_task](images/task2/01_task.png)

=============================================================================================================

so let's visit firstly this service in (WS) to show the operations then open dnslookup.php

![02_wsdl](images/task2/02_wsdl.png)

=============================================================================================================

the same format and evrything like task1 let's make a request and intercept it in burp suite

![03_term](images/task2/03_term.png)

=============================================================================================================

let's try unknow hostname for this service and show the response 

![04_burp](images/task2/04_burp.png)

expected : No records found 

=============================================================================================================

now we will try a simple payload and get how many tables we need to pass our union payload and also to break the logic and show the error message (injectable)

![06_burp](images/task2/06_burp.png)

1 table dosen't work

=============================================================================================================

2 tables works correctly , nice

![05_burp](images/task2/05_burp.png)

=============================================================================================================

after we know how to create payloads now try to show the schema of the data base and show the tables and it's columns 

![07_burp](images/task2/07_burp.png)

we have a table called secrets and a column called flag 

=============================================================================================================

this payload to select the tables and verify it's already exists and not dropped  

![08_burp](images/task2/08_burp.png)

=============================================================================================================

now , we select the flag from the secrets table 

![09_flag](images/task2/09_flag.png)

solved.
