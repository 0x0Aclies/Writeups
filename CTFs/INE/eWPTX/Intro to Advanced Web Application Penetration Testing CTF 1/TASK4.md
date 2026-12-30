# Task 4

This task about one of the most common bugs in injection types (SQLI)

okay I solved lots of labs about SQLI , there are many techniques, many fields to inject and many bypass methods ,Love it .

The task Description tells us the vulnerability in a URL parameter in product page there are many possible bugs it was a SQLI 

![01_task](images/task4/01_task.png)

=============================================================================================================

found the target

![02_term](images/task4/02_term.png)

=============================================================================================================

try to break the  logic or the code to gather info and create the specific payload

![03_term](images/task4/03_term.png)

=============================================================================================================

this is a Union based ,this payload extracted the name and the schema of the tables in the master DB and we found a table called secrets contains Id,Name,value

![04_term](images/task4/04_term.png)

=============================================================================================================

this payload extracted the name and the value from the secrets table , and we got the flag.

![05_flag](images/task4/05_flag.png)

=============================================================================================================

I finished the first CTF.

![06_done](images/task4/06_done.png)

Thanks about your attention 

BYE HACKERS 
