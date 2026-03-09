**Spring Boot Actuator** is a sub-project / module of Spring Boot that provides **production-ready features** to help you monitor and manage your application when you push it to production (or even during development).

It exposes a set of **HTTP endpoints** (and sometimes JMX beans) that give you deep insights into the internal state of your running Spring Boot application.

### Main Purposes of Actuator

- Health checking (is my app alive? healthy?)
- Metrics (CPU, memory, HTTP requests per second, JVM threads, database connection pool, etc.)
- Application info (build version, git commit, Java version, Spring Boot version…)
- Environment properties inspection
- Logging level management at runtime
- Thread dump, heap dump
- Cache statistics
- Integration with monitoring systems (Prometheus, Micrometer, Grafana, Datadog, New Relic…)

In short:  
**Actuator turns your simple Spring Boot app into something you can actually operate, observe, and debug in production.**

### Most Commonly Used Endpoints (2026 – Spring Boot 3.x)

| Endpoint                        | Path example                     | What it shows                                                                 | Enabled by default? | Most useful for |
|-------------------------------|----------------------------------|-------------------------------------------------------------------------------|----------------------|-----------------|
| `/actuator/health`            | http://localhost:8080/actuator/health | Simple status: UP / DOWN + components (db, disk, etc.)                        | Yes                  | Liveness/readiness probes (Kubernetes) |
| `/actuator/info`              | http://localhost:8080/actuator/info | Build info, git commit, Java version, Spring Boot version…                    | No (needs config)    | Version checking, CI/CD validation |
| `/actuator/metrics`           | http://localhost:8080/actuator/metrics | List of all available metrics                                                 | No                   | Overview |
| `/actuator/metrics/jvm.memory.used` | …/metrics/jvm.memory.used   | Current JVM memory usage                                                      | No                   | Memory leaks |
| `/actuator/env`               | http://localhost:8080/actuator/env | All environment properties & config                                           | No (dangerous)       | Debugging config issues |
| `/actuator/loggers`           | http://localhost:8080/actuator/loggers | Current log levels + change them at runtime                                   | No                   | Dynamic logging |
| `/actuator/threaddump`        | http://localhost:8080/actuator/threaddump | Full Java thread dump (like jstack)                                           | No                   | Deadlocks, high CPU |
| `/actuator/heapdump`          | http://localhost:8080/actuator/heapdump | Triggers heap dump download (for Eclipse MAT / VisualVM)                      | No                   | Memory analysis |
| `/actuator/prometheus`        | http://localhost:8080/actuator/prometheus | Prometheus exposition format (if Micrometer + Prometheus enabled)             | No                   | Grafana dashboards |

### How to Enable Actuator (Quick Setup)

1. Add the dependency in `pom.xml` (Maven):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

2. Expose the endpoints you want (in `application.properties` or `application.yml`):

```properties
# Recommended safe defaults for development / simple apps
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.show-details=always
management.endpoint.info.enabled=true
```

```yaml
# application.yml equivalent
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always
    info:
      enabled: true
```

3. (Optional but very useful) – Automatically include build/git info in `/info`:

   Add to `pom.xml` (inside `<build><plugins>`):

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <executions>
        <execution>
            <goals>
                <goal>build-info</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

   Then `/actuator/info` will show:

```json
{
  "build": {
    "artifact": "hello-java25",
    "name": "hello-java25",
    "time": "2026-03-09T09:42:00Z",
    "version": "0.0.1",
    "group": "com.example"
  },
  "spring-boot": {
    "version": "3.4.5"
  },
  "java": {
    "version": "25.0.2"
  }
}
```

### Security Note (Important!)

By default in Spring Boot 3.x, Actuator endpoints are **only exposed over HTTP** but **not secured**.  
In production you **must** protect them:

```properties
# Basic options
management.endpoints.web.base-path=/manage   # change from /actuator
spring.security.user.name=admin
spring.security.user.password=verysecret
```

Or better: use Spring Security, OAuth2, or put behind API gateway / reverse proxy.

### Quick Test (after running your app)

```bash
# Health check
curl http://localhost:8080/actuator/health
# → {"status":"UP"}

# All info
curl http://localhost:8080/actuator/info

# All metrics (very long)
curl http://localhost:8080/actuator/metrics

# One specific metric
curl http://localhost:8080/actuator/metrics/jvm.memory.used
```

In summary:  
**Actuator = your window into a running Spring Boot application.**  
It's one of the main reasons companies choose Spring Boot over plain Spring — it gives ops/DevOps what they need without writing custom monitoring code.

Let me know if you want to add Prometheus + Grafana setup, custom health indicators, or how to secure Actuator properly!