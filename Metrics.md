# Metrics for Spring Batch

In this Starter there are a lot of metrics that will be written during jobruns (see below).

## Configuration

### Enable Metrics in the Starter
```
batch.metrics.enabled=true
```
### Add Codahale to your pom.xml
```
<dependency>
	<groupId>io.dropwizard.metrics</groupId>
	<artifactId>metrics-core</artifactId>
	<version>3.1.0</version>
</dependency>	
<dependency>
	<groupId>net.alchim31</groupId>
	<artifactId>metrics-influxdb</artifactId>
	<version>0.5.0</version>
</dependency>
```
### Enable e.g. InfluxDB Reporter
```
batch.metrics.export.influxdb.enabled=true
batch.metrics.export.influxdb.server=localhost
batch.metrics.export.influxdb.port=8086
batch.metrics.export.influxdb.db=db1
batch.metrics.export.influxdb.username=user
batch.metrics.export.influxdb.password=password
```
### Setup InfluxDB with Grafana

* Run it with Docker
```
docker run -d -p 8083:8083 -p 8086:8086 -e PRE_CREATE_DB="db1" tutum/influxdb:latest
docker run -d -name grafana -p 8080:80 -e INFLUXDB_HOST=192.168.59.103 -e INFLUXDB_PORT=8086 -e INFLUXDB_NAME=db1 -e INFLUXDB_USER=root -e INFLUXDB_PASS=root tutum/grafana
```
* Retrieve some metrics per HTTP
```
curl -G 'http://localhost:8086/db/db1/series?u=root&p=root' --data-urlencode "q=select * from denschu.counter.batch.simpleBatchMetricsJob.count"
```

* References 
https://coderwall.com/p/fg18jq/getting-started-influxdb-grafana-docker
https://github.com/tutumcloud/tutum-docker-influxdb

## Counter

### Job
counter.batch.simpleJob (Listener: beforeJob)

### Step
counter.batch.simpleJob.step.simpleStep (Listener: beforeStep)

## Gauges

### Job
gauge.batch.simpleJob.duration (Listener: afterJob)

### Step
gauge.batch.simpleJob.step.simpleStep.duration (Listener: afterStep)

### Chunk
gauge.batch.simpleJob.step.simpleStep.chunk.duration (Listener: afterChunk)
gauge.batch.simpleJob.step.simpleStep.chunk.count (Listener: afterChunk)

### Item
gauge.batch.simpleJob.step.simpleStep.item.duration (Listener: afterChunk)
gauge.batch.simpleJob.step.simpleStep.item.count (Listener: afterChunk)

### Read/Process/Write methods
gauge.batch.simpleJob.step.simpleStep.DummyItemReader.read.duration (Aspect: read)

### Custom
gauge.batch.simpleJob.step.simpleStep.ExampleService.callExternalRemoteService.duration (Aspect: callExternalRemoteService)
gauge.batch.simpleJob.step.simpleStep.businesscounter (BatchMetrics)

## Functions

### Show count of job executions for a specific interval
summarize(hostname.counter.batch.example-job.count, '10m', 'sum', false)

### Show item duration/count for a specific job name
hostname.gauge.batch.example-job.step.item.duration
hostname.gauge.batch.example-job.step.item.count

### Show item count for all job executions

<hostname>.gauge.batch.example-job.step.item.duration
<hostname>.gauge.batch.example-job.step.item.count

denschu.counter.batch.example-job.example-step.count
denschu.gauge.batch.example-job.example-step.item.duration
denschu.gauge.batch.example-job.example-step.item.count

## Notes

".count" is added automatically when using a Counter with GraphiteReporter
".value"  is added automatically when using a Gauge with InfluxDBReporter

All metrics will be prefixed with the Hostname or an Environment identifier (dev, test, qa, prod)