## Unit testing
### 1. Invoice Service
Execute unit test in **project-invoice-service**     
   ```shell
    $cd project-invoice-service
    $mvn clean test
    
    Jacoco report of unit testing generate at /project-invoice-service/target/site/jacoco-ut   
   ```
![Invoice Service - Unit Test](https://github.com/vaibhavkam/project-demo/blob/master/Invoice%20Service%20-%20Unit%20Test%20Results.png)
***
### 2. Customer Service
Execute unit test in **project-customer-service**     
   ```shell
    $cd project-customer-service
    $mvn clean test
    
    Jacoco report of unit testing generate at /project-customer-service/target/site/jacoco-ut   
   ```
![Customer Service - Unit Test](https://github.com/vaibhavkam/project-demo/blob/master/Customer%20Service%20-%20Unit%20Test%20Results.png)

***
## Integration testing
### 1. Invoice Service
Execute integration test in **project-invoice-service**     
   ```shell
    $cd project-invoice-service
    $mvn clean verify -P integration-test     
    
    Jacoco report of integration testing generate at /project-invoice-service/target/site/jacoco-it   
   ```
![Invoice Service - Integration Test](https://github.com/vaibhavkam/project-demo/blob/master/Invoice%20Service%20-%20Integration%20Test%20Results.png)
***
### 2. Customer Service
Execute integration test in **project-customer-service**     
   ```shell
    $cd project-customer-service
    $mvn clean verify -P integration-test    
    
    Jacoco report of integration testing generate at /project-customer-service/target/site/jacoco-it   
   ```
![Customer Service - Integration Test](https://github.com/vaibhavkam/project-demo/blob/master/Customer%20Service%20-%20Integration%20Test%20Results.png)
