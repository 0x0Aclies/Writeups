# Task 1

discover and access an internal services on port 7777 = 127.0.0.1:7777 => SSRF

![01_task](images/task1/01_task.png)

=============================================================================================================

open the challenge endpoint then write  127.0.0.1:7777 and show the reflection 

![02_term](images/task1/02_term.png)

got it , we found some internal services the endpoint : /internal/status and /admin/....

=============================================================================================================

let's access /internal/status and get the flag the link 127.0.0.1:7777/internal/status

![03_flag](images/task1/03_flag.png)

found the flag .

SSRF => one of the most interesting bugs and it's more dangerous you can use it to make the server request an endpoint or URL you want
specially in the cloud  environment will leak very dangerous data

notes : search more about its techniques

Bye, Hackers 
