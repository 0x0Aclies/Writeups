# Task 4

this task about bypassing the OTP (there is no rate limit) = brute force attack

![01_task](images/task4/01_task.png)

=============================================================================================================

after we enter the admin dashboard we need to verify our access through the OTP  (multi factor auth)

![03_web](images/task4/03_web.png)

=============================================================================================================

let's try to enter the page and write any otp (4 digits easy and fast to brute force )

![06_web](images/task4/06_web.png)

=============================================================================================================

we need to guess the otp from 0000 to 9999 we can make this using burp (will take years in community edition 🤣) or zap proxy but i will use a custom script to automate everything and retrieve the flag directly no need to hard work 

![09_term](images/task4/09_term.png)

=============================================================================================================

got the OTP and the flag after it

![10_flag](images/task4/10_flag.png)

=============================================================================================================

submitted

![11_done](images/task4/11_done.png)

done
