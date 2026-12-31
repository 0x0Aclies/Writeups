# Task 1

This task in a SOAP api endpoint firstly what is the api and it's uses :

The API is a protocol lets the applications to communicates with each others  also it used in the cloud platforms and in most application types like (web, mobile ...) so it is very important but this type of APIs uses XML so also we can find XXE , SQLI ...

what is WSDL : this is an xml file describes (Endpoints , operations , parameters , data types , requests and responses) overall you can name it the API Documentation 

WS : web services this contains WSDLs

![01_task](images/task1/01_task.png)

=============================================================================================================

let's go to WS endpoint to find WSDLs and select our target one our goal is to find a hidden operation so let's enter the first one and find our goal

![02_wsdl](images/task1/02_wsdl.png)

=============================================================================================================

mmm, we find an operation called get access tokens but this operation dosen't appear in the WS ui , let's open it

![03_wsdl](images/task1/03_wsdl.png)

=============================================================================================================

nice it tells us this endpoint for retrieving the internal audit access token and the service name is internal_audit we will use it to retrieve the flag , very intersting

![04_wsdl](images/task1/04_wsdl.png)

=============================================================================================================

those operations for the another service it appear regular for this task

![05_wsdl](images/task1/05_wsdl.png)

=============================================================================================================

let's make a request for userAccount.php and open it in burp suite

![06_term](images/task1/06_term.png)

=============================================================================================================

nice let's edit it and change the WS to (get access token) and the service name (internal_audit)

![07_flag](images/task1/07_flag.png)

got it, Bye
