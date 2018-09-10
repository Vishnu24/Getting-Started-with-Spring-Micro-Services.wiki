# About Spring Cloud

#Introduction
Spring Cloud is a framework for building robust cloud applications. The framework facilitates the development of applications by providing solutions to many of the common problems faced when moving to a distributed environment.

Applications that run with microservices architecture aim to simplify development, deployment, and maintenance. The decomposed nature of the application allows developers to focus on one problem at a time. Improvements can be introduced without impacting other parts of a system.

On the other hand, different challenges arise when we take on a microservice approach:

Externalizing configuration so that is flexible and does not require rebuild of the service on change
Service discovery
Hiding complexity of services deployed on different hosts
In this article, we will build five microservices: a configuration server, a discovery server, a gateway server, a book service, and finally a rating service. These five microservices form a solid base application to begin cloud development and address the aforementioned challenges.


### What is Spring Boot Starter Parent?
Parent Poms allow you to manage the following things for multiple child projects and modules:

Configuration - Java Version and Other Properties
Depedency Management - Version of dependencies
Default Plugin Configuration

Refrence 
http://www.springboottutorial.com/spring-boot-starter-parent