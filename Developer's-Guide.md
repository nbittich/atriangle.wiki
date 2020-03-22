## Before running anything
 `sh install-local.sh`

## Logger Action
In order to log an action to elasticsearch, follow these steps:
- run the `tech.artcoded.atriangle.logsink.LogSinkApplication` (or run the docker image)
- run the `tech.artcoded.atriangle.rest.RestProxyGatewayApplication` (or run the docker image)
- add atriangle-kafka-core to your module:
```
        <dependency>
            <groupId>tech.artcoded</groupId>
            <artifactId>atriangle-core-kafka</artifactId>
        </dependency>
```
- import kafka config to your application:
```
@SpringBootApplication
@Import({KafkaConfig.class})
public class MyApplicaton {
  public static void main(String[] args) {
    SpringApplication.run(MyApplicaton.class, args);
  }
}

```
- Inject & Usage of LoggerAction
```
@Service
public class MyService {
  private final LoggerAction loggerAction;

  @Inject
  public MyService(LoggerAction loggerAction) {
    this.loggerAction = loggerAction;
  }
  
  public void doStuff(){
    // the first argument is the correlation id supplier, 
    // it is mainly used when you want to correlate logs
    // the following arguments are the same as if you were
    // using String.format("do stuff %s", "one thing");
    loggerAction.info(IdGenerators::get,"do stuff %s", "one thing");
  }
}
```
- Verify the result at http://localhost:8088/proxy/elasticsearch/logsink/_search
## Create a "kafka" microservice
_todo_
## Create a "web" microservice
_todo_