# Task 3

this is a SQLI challenge we solved alot in eWPTX CTFS you can see them , so we will solve directly

![01_task](images/task3/01_task.png)

=============================================================================================================

the search url parameter is injectable and we broke the logic usinf (')

![02_burp](images/task3/02_burp.png)

=============================================================================================================

we used union based SQLI and we find our payload after union statement must include 3 tables to match the state before the union

![03_burp](images/task3/03_burp.png)

=============================================================================================================

now we try to extract DBs' names , tables' name and the schema 

![04_burp](images/task3/04_burp.png)

nice we found that the table calls users contains flag3 column we will dump this table and extract the 3 columns values

=============================================================================================================

nice we found the flag

![05_flag](images/task3/05_flag.png)

Done
