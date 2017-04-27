Welcome to the microservice-frameworks-comparision wiki!

|Framework|Base Container|Dependencies|API Gateway|Discovery|Circuit Breaker|Orchestration|Opensource|Major Contributor|Language Support|
|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
|[Lagom](https://www.lagomframework.com/)|Lagom|"Guice, Cassandra, Play, Akka"|Lagom|"Lagom, consul, zookeeper"|Lagom|Lightbend|Yes|Lightbend|"Java, Scala, JS"||
|[Spring Cloud Netflix](https://cloud.spring.io/spring-cloud-netflix/)|tomcat (default)|"Spring, Netflix OSS"|Netflix Zuul|Netflix Eureka|Netflix Hystrix|"Hystrix, External"|Yes|Pivotal|Java|
|[Netflix OSS](https://netflix.github.io/)|tomcat (default)|"Spring, Netflix OSS"|Zuul|Eureka|Hystrix|Kubernetes|Yes|Netflix|Java|
|[Finatra](https://twitter.github.io/finagle/)|TwitterServer|"Twitter Server, Finagle"|Finagle|---|Finagle Client|External|Yes|Twitter|"Java, Scala"|
|[Dropwizard](http://www.dropwizard.io/)|Jetty|---|---|dropwizard-discovery|external through dropwizard-matrics|External|Yes|Various|Java|||||||
|[Openshift](https://www.openshift.com/)||---|Openshift Routes|Kubernetes|Wildfly Sward|Kubernetes|Yes|Redhat|Java|
|AWS||"EC2, Lambda"|AWS|Amazon API Gateway|||StepFunctions|No|Amazon|"Java, JS, Python"|
|Independent|||Guice||Linkerd||Prometheus|Yes||"Java, JS, )Python"|