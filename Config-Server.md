Here We are explaining How Config Server works
Here is the link below that describe all the usage of config server

https://dzone.com/articles/microservices-and-spring-cloud-config-server.

Whenever you are creating your config server you need to add following dependencies
1. * spring-cloud-config-server


The config server stores all microservices property files in a version control system so they can be... version controlled. And this version control system can be Git, the most popular, or SVN. Also, you can store it in a filesystem — then your profile should be native.

The config server stores each microservice property based on the Service ID. We can configure the microservice Service iD by giving a unique value of spring.application.name property in the bootstrap.properties file for that microservice.
Say I have an Employee Payroll microservice. I can create a Service ID as follows in my Employee Payroll bootstrap.property file.

Say I have an Employee Payroll microservice. I can create a Service ID as follows in my Employee Payroll bootstrap.property file.

spring.application.name=EmployeePayroll.


Now, in the config server, we have a set of properties files for Employee Payroll based on environment like

EmployeePayroll-dev.properties
EmployeePayroll-stg.properties
EmployeePayroll-prod.properties


And those are based on profile value.

Note that the properties file name should be in the following format.

{ServiceID}-{profile}.properties.
