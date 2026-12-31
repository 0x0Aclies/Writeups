# Task 3

This is LDAP vulnerability but i need to explain it in the first to understand this ctf,

What is LDAP : Lightweight Directory Access Protocol , a Protocol used for access directory services that contain data 

it uses filters like (&(uid=USER)(userPassword=PASS)) : & is the operator that determine the condition , uid and the other one are the attributes 

this Bug works if we put  (uid=*) and the protocal acceptes it and respond with the data

(uid=admin*) : this filter means respond me with all uids that begins with admin word but if we made this (*admin) this means the uids that ends with admin word and if we write it  (*admin*) this means any uid containing the admin word 

this is the main idea 

![01_task](images/task3/01_task.png)

=============================================================================================================

this is the main site that contains our challenges to access them and  solve directly 

![02_term](images/task3/02_term.png)

=============================================================================================================

the filter is search for the usernames only like (username=john.smith)

![03_term](images/task3/03_term.png)

=============================================================================================================

here if we write joh* filter :(username=joh*) we will get the previous result but here we broke it 

![04_term](images/task3/04_term.png)

=============================================================================================================

let's try * and show the results 

![05_term](images/task3/05_term.png)

=============================================================================================================

oh , works directly and got the flag 

![06_flag](images/task3/06_flag.png)

I hope that I can explain this obviously and have a nice day
