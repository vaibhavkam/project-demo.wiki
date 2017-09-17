# Project Invoice Demo
1. [Component Design](https://github.com/vaibhavkam/project-demo/wiki/Home/#1-component-diagram)
2. [Class Diagram](https://github.com/vaibhavkam/project-demo/wiki/Home/#2-class-diagram)  
    a. [Domain Class](https://github.com/vaibhavkam/project-demo/wiki/Home/#a-domain-classes)  
    b. [Response Object](https://github.com/vaibhavkam/project-demo/wiki/Home/#b-response-object)
3. [Installation and Deployment](https://github.com/vaibhavkam/project-demo/wiki/Home/#3-installation-and-deployment)
4. [Basic Authentication](https://github.com/vaibhavkam/project-demo/wiki/Home/#4-basic-authentication)   
5. [Rest API Request Formats](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats)    
6. [Unit Tests and Integrations Tests](https://github.com/vaibhavkam/project-demo/wiki/Unit-Tests-and-Integrations-Tests)     
***
## 1. Component Diagram
The project consists of two micro-services, Invoice Service, and Customer service.
 
Invoice Service provides rest API's for basic Invoice CRUD operation and has its own database instance. Similarly, Customer Service provides rest API's for Customer CRUD operations and also has its own database instance. **Both these microservices are independent, can be hosted on different servers and communicate with each other via rest call only. Ex. Invoice service calls Customer service to get customer information for invoice**.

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
    
    customerDemo.war will get created at project-customer-service/target
   ```
5. Build **project-invoice-service**
   ```shell
    $cd project-invoice-service
    $mvn clean package
    
    invoiceDemo.war will get created at project-invoice-service/target
   ```
6. Create **a4acustomer** and **a4ainvoice** schema's in the database and keep the database running.
7. Deploy **customerDemo.war** and **invoiceDemo.war** in local tomcat instance.
***

## 4. Basic Authentication

Only authenticated client can access the Rest API's. **Both the micro-services are secured with basic authentication.**

Each Rest request should include authentication attributes in the request header. All valid client have username and password details to access Rest Service. **Authorization header is Base64 encoded string of "username:password".**

For all unauthorized request, service returns http 401 Unauthorized Access error response.

**Following is sample valid http request-**

   ```http
      GET /invoiceDemo/invoice/27 HTTP/1.1
      Host: localhost:8080
      Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk
      Content-Type: application/json
   ```
***



