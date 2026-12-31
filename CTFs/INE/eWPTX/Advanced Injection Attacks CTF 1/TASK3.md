# Task 3

the description tells us the respond return one of two values also (binary messages only) it may be boolean based but wait there is no errors, result data and no timing differences , may be boolean based blind in the recovery form 

![01_task](images/task3/01_task.png)

=============================================================================================================

let's try the mail in the descrition 

![02_term](images/task3/02_term.png)

yeah this is the first message

=============================================================================================================

let's try unmatched email  

![03_term](images/task3/03_term.png)

this is the second message and this is the error message or it tells us that we break the system

=============================================================================================================

let's try a simple payload

![04_term](images/task3/04_term.png)

very nice it's injectable

=============================================================================================================

let's try sqlmap with boolean based technique and pass the actual data to the tool

![05_term](images/task3/05_term.png)

very nice sqlmap prove our expectations 

=============================================================================================================

this results from the previous command also it tells us that there is 4 available DBs one of them called flags_boolean

![06_term](images/task3/06_term.png)

=============================================================================================================

let's show the tables in this DB

![07_term](images/task3/07_term.png)

Nice we found a Flag3 table very interesting 

=============================================================================================================

let's dump this DB

![08_term](images/task3/08_term.png)

=============================================================================================================

Found IT.

![09_flag](images/task3/09_flag.png)

actually I solved labs like this before and I love challenges like this (port swigger, THM, HTB)
