# Task 3

the challenge about : Insecure Deserialization , PHP Object Injection in the view endpoint

![01_task](images/task3/01_task.png)

=============================================================================================================

let's show it , nice the reference is the injection point let's go to /files/source.php 

![02_term](images/task3/02_term.png)

=============================================================================================================

nice we have the format that we will encode it now *weakup_ function* (Found it)

![03_term](images/task3/03_term.png)

=============================================================================================================

this is the paylaod let's examin it :

O → Defines a PHP Object.

10 → Length of the class name.

"FileReader" → Class name.

2 → Number of object properties.

s:4:"path" → Property name is path.

s:22:"/var/secrets/flag3.txt" → File path to read.

s:7:"content" → Second property name is content.

N → Sets the content property to NULL.

![04_web](images/task3/04_web.png)

=============================================================================================================

inject the payload inside the data parameter and retrieve the  flag

![05_flag](images/task3/05_flag.png)

got it.

Impact:

* Arbitrary File Read (read sensitive server files).

* Sensitive Information Disclosure (leak credentials, secrets, or configuration files).

* Potential Remote Code Execution (RCE), depending on available gadget chains.

BYE Hackers
