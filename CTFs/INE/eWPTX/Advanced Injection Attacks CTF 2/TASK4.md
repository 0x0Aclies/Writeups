# Task 4

The task needs from us to exploit the document import endpoint and it uses xml format to communicate to the server (XML)

this bug happens when XML Parser accepts XML External Entity from the user , Entity = variable 

![04_portal](images/task4/04_portal.png)

=============================================================================================================

firstly , let's visit this endpoint 

![01_term](images/task4/01_term.png)

very obvious the body of the xml request 

=============================================================================================================

let's try add a new entity and print a text value and show how the parser will act

![02_term](images/task4/02_term.png)

nice , accepted let's continue

=============================================================================================================

let's retrieve our target file in the challenge 

![03_term](images/task4/03_term.png)

oh, we got the flag.

=============================================================================================================

finished.

![05_done](images/task4/05_done.png)

Bye Hackers
