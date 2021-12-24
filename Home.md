### Notes:
### Getting Started Pointers
1. Google Firebase Cloud Function is similar to AWS Lambda. Firebase offers Back-end as a Service. Meaning at has a lot of micro-services like Authentication, Database and functions that can be triggered or can act as a module. 
To use Google Cloud functions you need to add your credit/debit card (in order to upgrad to Blaze Pricing Plan :p)
![](https://user-images.githubusercontent.com/35925360/147318946-404f8067-72dc-43e5-910d-111fe4bed7e8.png)
Google Cloud Function / AWS Lambda and similar others flow:
- You basically create a function (has some lines of code), and after deploying you get a URL (domain + URI ). And on hitting that URL you execute that function. And these cloud providers charge you on the basis of the amount of resources ( time taken to execute ) you used. (Pay Per Use Model)
Your Own Server ( Using REST Framework )
- You can also create a route and a function that will be executed when that URL is hit. ( Exactly the same thing as above. The only difference our own server ( traditional server - handles a lot of things ) and these cloud providers offer services with plug in and play option. (Modularization approach for Micro-services architecture) 
2. These Google Cloud functions have direct access to the database
![](https://user-images.githubusercontent.com/35925360/147319256-ac9b54ae-916c-4009-8be8-b6c924f70151.png)
- To have access to the database we need the service account credentials (.json) which will get from Project settings.(service a/c -> admin sdk)
3. Now we will setup the authentication ( Authentication Tab in Firebase console -> `Setup Sign In Method` -> Enable Anonymous ( means we will manage ourselves )