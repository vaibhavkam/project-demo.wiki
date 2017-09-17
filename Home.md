# Project Invoice Demo
***
## 1. Component Diagram
The project consists of two micro-services, Invoice Service, and Customer service.
 
Invoice Service provides rest API's for basic Invoice CRUD operation and has its own database instance. Similarly, Customer Service provides rest API's for Customer CRUD operations and also has its own database instance. Both these microservices are independent, can be hosted on different servers and communicate with each other via rest call only. Ex. Invoice service calls Customer service to get customer information for invoice.

Following diagram shows the different components and their communication.
 
![](https://github.com/vaibhavkam/project-demo/blob/master/Component%20Diagram.png)
***
## 2. Class Diagram

### a. Domain classes
Following is the class diagram of domain classes.

![](https://github.com/vaibhavkam/project-demo/blob/master/project-model/src/main/java/Model.jpg)

### b. Response object
Response class represents the response of rest API's. A response has type attribute which indicates whether the response is data resource or error.
 
![](https://github.com/vaibhavkam/project-demo/blob/master/project-model/src/main/java/Response%20Object.jpg)
***
