# Project Invoice Demo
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

Only authenticate client can access the Rest API's. **Both the micro-services are secured with basic authentication.**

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

## 5. Sample Rest Requests
### a. Invoice Service
**1. Create Invoice**

**Request -**

```http
POST /invoiceDemo/invoice HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk
Cache-Control: no-cache
Postman-Token: 35ff2c64-6850-a331-afac-0232b415887c

{
        "createdDate": "11-09-2017 05:22:57",
        "customer": {
            "id": 21,
            "createdDate": "11-10-2017 05:22:00",
            "name": "Test",
            "emailId": "test@test.com"
        },
        "items": [
            {
                "createdDate": "11-09-2017 05:22:57",
                "amount": 10,
                "description": "Item1"
            },
            {
                "createdDate": "11-09-2017 05:22:57",
                "amount": 20,
                "description": "Item2"
            }
        ]
}        
```

**Response -**
```http
{
    "responseCode": "CREATE_SUCCESS",
    "message": "Data sucessfully created",
    "causes": [
        "Data sucessfully created"
    ],
    "object": {
        "id": 30,
        "createdDate": "11-09-2017 05:22:57",
        "updatedDate": null,
        "amount": 30,
        "customer": {
            "id": 21,
            "createdDate": "11-10-2017 05:22:00",
            "updatedDate": null,
            "name": "Vaibhav",
            "emailId": "test_Update@test.com"
        },
        "items": [
            {
                "id": 48,
                "createdDate": "11-09-2017 05:22:57",
                "updatedDate": null,
                "amount": 10,
                "description": "Item1"
            },
            {
                "id": 49,
                "createdDate": "11-09-2017 05:22:57",
                "updatedDate": null,
                "amount": 20,
                "description": "Item2"
            }
        ]
    },
    "responseType": "INVOICE"
}
```

**2. Update Invoice**

**Request -**

```http
PUT /invoiceDemo/invoice HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk
Cache-Control: no-cache
Postman-Token: dd92e6d7-c1e2-65ea-bc3a-9a891d487cfb

{
        "id": 30,
        "createdDate": "11-09-2017 05:22:57",
        "updatedDate": "11-10-2017 05:22:00",
        "amount": 30,
        "customer": {
            "id": 21,
            "createdDate": "11-10-2017 05:22:00",
            "updatedDate": null,
            "name": "Vaibhav",
            "emailId": "test_Update@test.com"
        },
        "items": [
            {
                "id": 48,
                "createdDate": "11-09-2017 05:22:57",
                "amount": 10,
                "description": "Item1"
            },
            {
                "id": 49,
                "createdDate": "11-09-2017 05:22:57",
                "amount": 20,
                "description": "Item2"
            }
        ]
    }     
```

**Response -**
```http
{
    "responseCode": "UPDATE_SUCCESS",
    "message": "Data sucessfully updated",
    "causes": [
        "Data sucessfully updated"
    ],
    "object": {
        "id": 30,
        "createdDate": "11-09-2017 05:22:57",
        "updatedDate": "11-10-2017 05:22:00",
        "amount": 30,
        "customer": {
            "id": 21,
            "createdDate": "11-10-2017 05:22:00",
            "updatedDate": null,
            "name": "Vaibhav",
            "emailId": "test_Update@test.com"
        },
        "items": [
            {
                "id": 48,
                "createdDate": "11-09-2017 05:22:57",
                "updatedDate": null,
                "amount": 10,
                "description": "Item1"
            },
            {
                "id": 49,
                "createdDate": "11-09-2017 05:22:57",
                "updatedDate": null,
                "amount": 20,
                "description": "Item2"
            }
        ]
    },
    "responseType": "INVOICE"
}
```

**3. Read Invoice**

**Request -**

```http
GET /invoiceDemo/invoice/30 HTTP/1.1
Host: localhost:8080
Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: c229f8b4-31d5-b851-a86b-1affff08ee50       
```

**Response -**
```http
{
    "responseCode": "READ_SUCCESS",
    "message": "Data sucessfully fetched",
    "causes": [
        "Data sucessfully fetched"
    ],
    "object": {
        "id": 30,
        "createdDate": "11-09-2017 05:22:57",
        "updatedDate": "11-10-2017 05:22:00",
        "amount": 30,
        "customer": {
            "id": 21,
            "createdDate": "11-10-2017 05:22:00",
            "updatedDate": null,
            "name": "Vaibhav",
            "emailId": "test_Update@test.com"
        },
        "items": [
            {
                "id": 49,
                "createdDate": "11-09-2017 05:22:57",
                "updatedDate": null,
                "amount": 20,
                "description": "Item2"
            },
            {
                "id": 48,
                "createdDate": "11-09-2017 05:22:57",
                "updatedDate": null,
                "amount": 10,
                "description": "Item1"
            }
        ]
    },
    "responseType": "INVOICE"
}
```

**4. Read Items of Invoice**

**Request -**

```http
GET /invoiceDemo/item/invoice?id=30 HTTP/1.1
Host: localhost:8080
Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 89292ada-7ee6-05ff-2af6-81ea59439515       
```

**Response -**
```http
{
    "responseCode": "READ_SUCCESS",
    "message": "Data sucessfully fetched",
    "causes": [
        "Data sucessfully fetched"
    ],
    "object": [
        {
            "id": 48,
            "createdDate": "11-09-2017 05:22:57",
            "updatedDate": null,
            "amount": 10,
            "description": "Item1"
        },
        {
            "id": 49,
            "createdDate": "11-09-2017 05:22:57",
            "updatedDate": null,
            "amount": 20,
            "description": "Item2"
        }
    ],
    "responseType": "ITEM"
}
```

**5. Delete Invoice**

**Request -**

```http
DELETE /invoiceDemo/invoice/30 HTTP/1.1
Host: localhost:8080
Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk
Cache-Control: no-cache
Postman-Token: c30ed344-113a-eb45-1396-0eb88637a01c
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW        
```

**Response -**
```http
{
    "responseCode": "DELETE_SUCCESS",
    "message": "Data sucessfully deleted",
    "causes": [
        "Invoice with id=30 is deleted"
    ],
    "object": true,
    "responseType": "STATUS"
}
```

