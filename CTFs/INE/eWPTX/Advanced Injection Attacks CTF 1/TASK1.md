# Task 1

The description tells us our target is a parameter in the product page and the most interesting part (verbose error handling) it's a SQLI error based 

![01_task](images/task1/01_task.png)

=============================================================================================================

we found the endpoint and it's parameter 

![02_web](images/task1/02_web.png)

=============================================================================================================

Just make an error using ' to show if it works or not then extract useful info from the error (Mysql server)

![03_term](images/task1/03_term.png)

=============================================================================================================

try 2-1 this didn't break the logic , there is no error 

![04_term](images/task1/04_term.png)

=============================================================================================================

here we broke the syntax again 

![05_term](images/task1/05_term.png)

=============================================================================================================

let's go to sqlmap to finish this task --batch to respond auto about the tool's questions , Technique error based, --dbs to show available DBs, we found it's injectable and payload that cuz this issue

![06_term](images/task1/06_term.png)

=============================================================================================================

and we found 4 available DBs one of them is flag_error 

![07_term](images/task1/07_term.png)

=============================================================================================================

here we observe the tables inside this DB and we found one table called Flag1

![08_term](images/task1/08_term.png)

=============================================================================================================

here we observe the columns inside this table we found one called flag 

![09_term](images/task1/09_term.png)

=============================================================================================================

Now we dump the table data to extract the flag

![10_flag](images/task1/10_flag.png)

Got It , as a hacker don't stop here try scale up your attack as possible as you can
