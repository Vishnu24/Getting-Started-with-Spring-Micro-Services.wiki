# Zipkin and Sleuth

### Introduction
[Zipkin](https://zipkin.io/)is very efficient tool for distributed tracing in microservices ecosystem. Distributed tracing, in general, is latency measurement of each component in a distributed transaction where multiple microservices are invoked to serve a single business usecase. Let’s say from our application, we have to call 4 different services/components for a transaction. Here with distributed tracing enabled, we can measure which component took how much time.

Internally it has 4 modules –

**Collector **– Once any component sends the trace data arrives to Zipkin collector daemon, it is validated, stored, and indexed for lookups by the Zipkin collector.

**Storage **– This module store and index the lookup data in backend. Cassandra, ElasticSearch and MySQL are supported.

**Search **– This module provides a simple JSON API for finding and retrieving traces stored in backend. The primary consumer of this API is the Web UI.

**Web UI** – A very nice UI interface for viewing traces.

### Sleuth
Sleuth is a tool from Spring cloud family. It is used to generate the trace id, span id and add these information to the service calls in the headers and MDC, so that It can be used by tools like Zipkin and ELK etc. to store, index and process log files. As it is from spring cloud family, once added to the CLASSPATH, it automatically integrated to the common communication channels like –

* requests made with the RestTemplate etc.
* requests that pass through a Netflix Zuul microproxy
* HTTP headers received at Spring MVC controllers
* requests over messaging technologies like Apache Kafka or RabbitMQ etc.

Using Sleuth is very easy. We just need to add it’s started pom in the spring boot project. It will add the Sleuth to project and so in its runtime.

Complete Refrence
https://howtodoinjava.com/spring-cloud/spring-cloud-zipkin-sleuth-tutorial/