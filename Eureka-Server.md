Here I am talking about Eureka Server. You can create a new Spring Boot Project as I have created with following dependencies.

* spring-cloud-starter-eureka-server.
Create a new Spring Boot application and add for Eureka 
````
**@EnableEurekaServer**
````
**@EnableAdminServer** – This annotation provides Spring Boot Admin configuration.
What Is the Eureka Server?
The Eureka server is nothing but a service discovery pattern implementation, where every microservice is registered and a client microservice looks up the Eureka server to get a dependent microservice to get the job done.

The Eureka Server is a Netflix OSS product, and Spring Cloud offers a declarative way to register and invoke services by Java annotation.

Dependency need to be added is
````
                <dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
		</dependency>
````

### Eureka Service Proeprties
````
spring.application.name=EmployeeEurekaServer
eureka.client.serviceUrl.defaultZone:http://localhost:9091/eureka/
server.port=9091
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
````

*** spring.application.name**	Unique name for a Eureka server service.
* **eureka.client.serviceUrl.defaultZone	**It consults with other Eureka servers to sync the service registry. As it is in standalone mode, I am giving the local server address.
* **server.port**	In which port the server will be bound.
* **eureka.client.register-with-eureka**	This determines if this server registers itself as a client; as I said earlier, the Eureka server is also acting as a client so that it can sync the registry. The value being false means it prevents itself from acting as a client.
* **eureka.client.fetch-registry**	Does not register itself in the service registry.
Reference Links

https://spring.io/guides/gs/service-registration-and-discovery/

https://spring.io/blog/2015/01/20/microservice-registration-and-discovery-with-spring-cloud-and-netflix-s-eureka

https://dzone.com/articles/microservice-spring-cloud-eureka-server-configurat
