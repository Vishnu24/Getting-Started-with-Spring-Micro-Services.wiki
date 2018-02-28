Here I am talking about Eureka Server. You can create a new Spring Boot Project as I have created with following dependencies.

* spring-cloud-starter-eureka-server.
Tutorial Links

https://spring.io/guides/gs/service-registration-and-discovery/
https://spring.io/blog/2015/01/20/microservice-registration-and-discovery-with-spring-cloud-and-netflix-s-eureka
https://dzone.com/articles/microservice-spring-cloud-eureka-server-configurat
Create a new Spring Boot application and add for Eureka 
@EnableEurekaServer

What Is the Eureka Server?
The Eureka server is nothing but a service discovery pattern implementation, where every microservice is registered and a client microservice looks up the Eureka server to get a dependent microservice to get the job done.

The Eureka Server is a Netflix OSS product, and Spring Cloud offers a declarative way to register and invoke services by Java annotation.