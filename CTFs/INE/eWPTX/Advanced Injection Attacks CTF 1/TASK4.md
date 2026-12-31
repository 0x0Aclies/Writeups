# Task 4

This time is very different cuz it tells us (fixed binary response) this means we will never depend on the output also (one request is fired silently ) this means the type is time based SQLI we will depend on the difference in the time to find it but i will use the sqlmap to automate this process and find the injection point.

![01_task](images/task4/01_task.png)

=============================================================================================================

firstly let's find the exact endpoint from the js files 

![02_src](images/task4/02_src.png)

yes found it it's /api/log.php

=============================================================================================================

we will put the risk and level options to 3 to avoid wasting time and take a block from the WAF, also the technique is time based 

![03_term](images/task4/03_term.png)

=============================================================================================================

Oh, injectable and we found 4 DBs one of them called flags_time 

![04_term](images/task4/04_term.png)

=============================================================================================================

Show the tables and we found a table called flag4

![06_term](images/task4/06_term.png)

=============================================================================================================

let's dump this DB

![07_term](images/task4/07_term.png)

=============================================================================================================

we found the flag and finished this challenge 

![08_flag](images/task4/08_flag.png)

=============================================================================================================

<!-- Write step 9 here -->

![09_done](images/task4/09_done.png)

<!-- Write your takeaway here -->
