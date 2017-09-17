# API Requests
1. [Invoice Service](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#invoice-service)  
    a. [Create Invoice](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#create-invoice)  
    b. [Update Invoice](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#update-invoice)   
    c. [Read Invoice](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#read-invoice)      
    d. [Read Invoice of Invoice](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#read-items-of-invoice)       
    e. [Delete Invoice](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#delete-invoice)      
2. [Customer Service](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#customer-service)  
    a. [Create Customer](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#create-customer)  
    b. [Update Customer](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#update-customer)   
    c. [Read Customer](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#read-customer)       
    d. [Delete Customer](https://github.com/vaibhavkam/project-demo/wiki/Rest-API-Request-Formats/#delete-customer)    
## Invoice Service
### Create Invoice

**Request -**

```http
POST /invoiceDemo/invoice HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk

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

### Update Invoice

**Request -**

```http
PUT /invoiceDemo/invoice HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk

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

### Read Invoice

**Request -**

```http
GET /invoiceDemo/invoice/30 HTTP/1.1
Host: localhost:8080
Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk
Content-Type: application/json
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

### Read Items of Invoice

**Request -**

```http
GET /invoiceDemo/item/invoice?id=30 HTTP/1.1
Host: localhost:8080
Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk
Content-Type: application/json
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

### Delete Invoice

**Request -**

```http
DELETE /invoiceDemo/invoice/30 HTTP/1.1
Host: localhost:8080
Authorization: Basic aW52b2ljZVNlcnZpY2VVc2VyOnBhc3N3b3Jk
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

## Customer Service
### Create Customer

**Request -**

```http
POST /customerDemo/customer HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Basic Y3VzdG9tZXJTZXJ2aWNlVXNlcjpwYXNzd29yZA==

{
        "createdDate": "11-10-2017 05:22:00",
        "name": "Vaibhav",
        "emailId": "test@test.com"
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
        "id": 40,
        "createdDate": "11-10-2017 05:22:00",
        "updatedDate": null,
        "name": "Vaibhav",
        "emailId": "test@test.com"
    },
    "responseType": "CUSTOMER"
}
```

### Update Customer

**Request -**

```http
PUT /customerDemo/customer HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Basic Y3VzdG9tZXJTZXJ2aWNlVXNlcjpwYXNzd29yZA==

{
        "id": 40,
        "createdDate": "11-10-2017 05:22:00",
        "updatedDate": null,
        "name": "Vaibhav_Updated",
        "emailId": "test@test.com"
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
        "id": 40,
        "createdDate": "11-10-2017 05:22:00",
        "updatedDate": null,
        "name": "Vaibhav_Updated",
        "emailId": "test@test.com"
    },
    "responseType": "CUSTOMER"
}
```

### Read Customer

**Request -**

```http
GET /customerDemo/customer/40 HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Basic Y3VzdG9tZXJTZXJ2aWNlVXNlcjpwYXNzd29yZA==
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
        "id": 40,
        "createdDate": "11-10-2017 05:22:00",
        "updatedDate": null,
        "name": "Vaibhav_Updated",
        "emailId": "test@test.com"
    },
    "responseType": "CUSTOMER"
}
```

### Delete Customer

**Request -**

```http
DELETE /customerDemo/customer/40 HTTP/1.1
Host: localhost:8080
Authorization: Basic Y3VzdG9tZXJTZXJ2aWNlVXNlcjpwYXNzd29yZA==
```

**Response -**
```http
{
    "responseCode": "DELETE_SUCCESS",
    "message": "Data sucessfully deleted",
    "causes": [
        "Customer with id=40 is deleted"
    ],
    "object": null,
    "responseType": "STATUS"
}
```