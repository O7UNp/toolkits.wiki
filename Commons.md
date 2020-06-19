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
package dev.xethh.libs.toolkits.commons.demo;

import dev.xethh.libs.toolkits.commons.logging.WithLogger;

/**
 * Demo WithLogger
 */
public class WithLoggerDemo implements WithLogger {
    public void demo(){
        //Logging here
        logger().info("Start");
    }
}
```

***
## OSDetecting
```java
package dev.xethh.libs.toolkits.commons.demo;

import dev.xethh.libs.toolkits.commons.OSDetecting.OS;
import dev.xethh.libs.toolkits.commons.OSDetecting.OSDetector;

/**
 * Demo how to user OSDector
 */
public class OSDetectingDemo {
    public static void main(String[] args){
        //Occurring OS object
        OS os = OSDetector.detect();
        switch (os){
            case Linux:
                System.out.println("Running on linux");
                break;
            case Mac:
                System.out.println("Running on Mac");
                break;
            case Windows:
                System.out.println("Running on Windows");
                break;
            case Solaris:
                System.out.println("Running on Solaris");
                break;
            default:
                System.out.println("Running on Unknown System");
        }
    }
}
```
