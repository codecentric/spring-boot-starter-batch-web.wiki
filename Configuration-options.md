There are two ways to influence spring-boot-starter-batch-web's behaviour. The first way is to set certain properties, the second way is to add certain components to the ApplicationContext. Let's take a look at the available properties first. Note that these are only the properties of spring-boot-starter-batch-web, there are more properties from Spring Boot described in the Spring Boot reference documentation.

| Property name | Description | Default value |
| ------------- |-------------| -----|
| batch.config.path.xml | Location in the classpath where Spring Batch job definitions in XML are picked up. | /META-INF/spring/batch/jobs |
| batch.config. package.javaconfig | Package where Spring Batch job definitions in JavaConfig are picked up. | spring.batch.jobs |
| batch.defaultprotocol. enabled | Whether the default job protocol printed into the log is activated. | true |
| batch.logfileseparation. enabled | Whether writing one log file for each job execution is activated. | true |
| batch.metrics.enabled | Whether the transaction safe batch metrics framework is activated so that BatchMetrics may be injected and used. | false |
| batch.metrics. deletemetricsonstepfinish | Metrics are exported to the step’s execution context and then deleted from Spring Boot’s metrics by default, this can be turned off here. | true |
| batch.metrics.profiling. readprocesswrite.enabled | Readers, Processors and Writers are profiled with RichGauges when set to true. | false |
| batch.core.pool.size | Core pool size of the thread pool. | 5 |
| batch.queue.capacity | Queue capacity of the task executor. | Integer.MAX_VALUE |
| batch.max.pool.size | Max pool size of the thread pool. | Integer.MAX_VALUE |
| batch.repository. isolationlevelforcreate | Database isolation level for creating job executions. | Spring Batch’s default |
| batch.repository. tableprefix | Prefix for Spring Batch meta data tables. | Not set |
| batch.web.operations. base | Base URL for the operations endpoint. | /batch/operations |
| batch.web.monitoring. base | Base URL for the monitoring endpoint. | /batch/monitoring |

Now let’s take a look at the interfaces / abstract classes you may implement to add those implemented components to the ApplicationContext:

[ListenerProvider](https://github.com/codecentric/spring-boot-starter-batch-web/blob/master/src/main/java/de/codecentric/batch/configuration/ListenerProvider.java)

[MetricsOutputFormatter](https://github.com/codecentric/spring-boot-starter-batch-web/blob/master/src/main/java/de/codecentric/batch/metrics/MetricsOutputFormatter.java)

[AbstractBatchMetricsAspect](https://github.com/codecentric/spring-boot-starter-batch-web/blob/master/src/main/java/de/codecentric/batch/metrics/AbstractBatchMetricsAspect.java)

[JobLogFileNameCreator](https://github.com/codecentric/spring-boot-starter-batch-web/blob/master/src/main/java/de/codecentric/batch/logging/JobLogFileNameCreator.java)