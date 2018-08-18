Actually the challenge is that **microservices **are isolated among themselves and they does not share common database and log files. As the number of **microservice **increases and we enable cloud deployment with automated continuous integration tools, it is very much necessary to have some provision of debugging the components when we have any problem.

One such popular set of tools are** Elastic Search**, **Logstash **and **Kibana **– together referred as ELK stack

ELK Stack
Elasticsearch is a distributed, JSON-based search and analytics engine designed for horizontal scalability, maximum reliability, and easy management.
Logstash is a dynamic data collection pipeline with an extensible plugin ecosystem and strong Elasticsearch synergy.
Kibana gives the visualization of data through a UI.

## ELK Configuration
All these three tools are based on JVM and before start installing them, please verify that JDK has been properly configured. Check that standard JDK 1.8 installation, JAVA_HOME and PATH set up is already done.

### Elasticsearch
* [Download](https://www.elastic.co/downloads/elasticsearch)latest version of Elasticsearch from this download page and unzip it any folder.
* Run bin\elasticsearch.bat from command prompt.
* By default, it would start at http://localhost:9200

## Kibana
* Download the latest distribution from [Download Page](https://artifacts.elastic.co/downloads/kibana/)and unzip into any folder.
* Open config/kibana.yml in an editor and set elasticsearch.url to point at your Elasticsearch instance. In our case as we will use the local instance just uncomment elasticsearch.url: "http://localhost:9200"
* Run bin\kibana.bat from command prompt.
* Once started successfully, Kibana will start on default port 5601 and Kibana UI will be available at http://localhost:5601

### Logstash
* Download the latest distribution from [Download Page](https://www.elastic.co/downloads/logstash) and unzip into any folder.
* Create one file logstash.conf as per [Configuration Instruction](https://www.elastic.co/guide/en/logstash/current/configuration.html). We will again come to this point during actual demo time for exact configuration.
* Now run bin/logstash -f logstash.conf to start logstash

ELK stack is not up and running. Now we need to create few microservices and point logstash to the API log path.

Refrences
https://howtodoinjava.com/microservices/elk-stack-tutorial-example/

Complete Guide
https://dzone.com/articles/monitoring-microservices-with-spring-cloud-sleuth