This library is target provide common used tools for coding.

### Maven Dependency
```
<dependency>
  <groupId>dev.xethh.libs.toolkits</groupId>
  <artifactId>commons</artifactId>
  <version>1.0.1</version>
</dependency>
```

***
## WithLogger

WithLogger interface provide predefined method for occurring SLF4J logger object by injecting to existing class.
```java
import dev.xethh.libs.toolkits.commons.logging.WithLogger;

public class A implements WithLogger{
    public method(){
        logger().info("hihihi");
    }
}
```
