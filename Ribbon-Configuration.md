Here is the explanation about Ribbon client.
#Client-Side Load Balancing with Ribbon
Spring Cloud references other services through their spring.application.name value. Knowing this value can be handy in a lot of contexts when building Spring Cloud-based services.

The goal, you’ll recall, is to let the client decide based on contextual information (which could change from client to client) which service instance it will connect to. Netflix has a Eureka-aware client-side load-balancing client called Ribbon that Spring Cloud integrates extensively. Ribbon is a client library with built-in software load balancers. Let’s look at an example that uses Eureka directly and then uses it through the Ribbon and Spring Cloud integration.