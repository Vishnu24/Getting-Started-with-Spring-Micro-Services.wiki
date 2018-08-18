Gateway service that provides dynamic routing, monitoring, resiliency, security, and more.

**Zuul **acts as an API gateway or Edge service. It receives all the requests coming from the UI and then delegates the requests to internal **microservices**. So, we have to create a brand new microservice which is Zuul-enabled, and this service sits on top of all other **microservices**. It acts as an Edge service or client-facing service. Its Service API should be exposed to the client/UI. The client calls this service as a proxy for an internal microservice, then this service delegates the request to the appropriate service.

The advantage of this type of design is that common aspects like CORS, authentication, and security can be put into a centralized service, so all common aspects will be applied on each request, and if any changes occur in the future, we just have to update the business logic of this Edge Service.

Zuul in depth
https://howtodoinjava.com/spring-cloud/spring-cloud-api-gateway-zuul/

Complete Guide
https://sivalabs.in/2018/03/microservices-part-5-spring-cloud-zuul-proxy-as-api-gateway/

### Reference Links
* https://dzone.com/articles/microservices-communication-zuul-api-gateway-1