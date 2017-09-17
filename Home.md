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

## 3. Installation and Deployment
### a. Requirements
1. Java 1.8
2. Tomact 7
3. Maven 3.X
4. MySQL Database

### b. Steps
1. Download/clone the code
2. Install **project-model**
   ```shell
    $cd project-model
    $mvn clean install
   ```
3. Install **project-util-service**
   ```shell
    $cd project-util-service
    $mvn clean install
   ```
4. Build **project-customer-service**
   ```shell
    $cd project-customer-service
    $mvn clean package
    
    project-customer-service.war will get created at project-customer-service/target
   ```
5. Build **project-invoice-service**
   ```shell
    $cd project-invoice-service
    $mvn clean package
    
    project-invoice-service.war will get created at project-invoice-service/target
   ```


