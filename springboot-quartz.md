**Spring Boot + Quartz** refers to integrating the **Quartz Scheduler** library into a Spring Boot application to handle **scheduled tasks**, **cron jobs**, **recurring jobs**, or **delayed/periodic executions** in a robust, production-ready way.

### What is Quartz Scheduler?

Quartz is a **full-featured, open-source job scheduling library** written in Java.

Main capabilities:

- Execute jobs at specific times, intervals, or according to complex cron expressions
- Support for persistent job storage (JDBC, clustering)
- Job misfire handling (what to do if a job misses its scheduled time)
- Calendar support (exclude holidays, weekends, etc.)
- Clustering (multiple nodes coordinate jobs without duplication)
- Listeners & plugins for monitoring/logging
- Pause/resume, trigger management at runtime

Quartz is **not** part of Spring Boot by default — it's a separate third-party library that Spring Boot integrates very nicely with.

### Why use Quartz in Spring Boot?

| Feature / Need                          | @Scheduled (Spring native) | Quartz + Spring Boot                  |
|----------------------------------------|----------------------------|----------------------------------------|
| Simple fixed-rate / cron jobs          | Excellent                  | Works, but overkill                    |
| Complex cron expressions               | Good                       | Excellent                              |
| Persist jobs across restarts           | No                         | Yes (JDBCJobStore)                     |
| Clustering / high availability         | No                         | Yes (multiple instances coordinate)    |
| Misfire handling strategies            | Basic                      | Very configurable                      |
| Dynamic job/trigger management at runtime | Difficult                  | Easy (via Scheduler API)               |
| Large number of jobs                   | Not ideal                  | Designed for it                        |
| Job dependencies / chaining            | Manual                     | Supported via JobChainingJobListener   |

→ **Use Quartz** when you need reliability, persistence, clustering, or dynamic scheduling.

### Common ways to integrate Quartz in Spring Boot

#### 1. Most popular & recommended way (Spring Boot Starter)

Add this dependency:

```xml
<!-- Maven -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-quartz</artifactId>
</dependency>
```

Spring Boot auto-configures:

- A `SchedulerFactoryBean`
- A `JobFactory` that supports Spring `@Autowired` in job classes
- Properties under `spring.quartz.*`

Example job:

```java
import org.quartz.Job;
import org.quartz.JobExecutionContext;
import org.springframework.stereotype.Component;

@Component
public class HelloJob implements Job {

    @Override
    public void execute(JobExecutionContext context) {
        System.out.println("Hello from Quartz! Time: " + java.time.LocalDateTime.now());
    }
}
```

Configure trigger & schedule (two common styles):

**Style A: Using properties (simple)**

```properties
# application.properties
spring.quartz.job-store-type=jdbc          # or memory (default)
spring.quartz.jdbc.initialize-schema=always

# Define job & trigger via properties (or use code below)
spring.quartz.properties.org.quartz.scheduler.instanceName=MyAppScheduler
```

**Style B: Programmatic configuration (most flexible)**

```java
@Configuration
public class QuartzConfig {

    @Bean
    public JobDetail helloJobDetail() {
        return JobBuilder.newJob(HelloJob.class)
                .withIdentity("helloJob", "group1")
                .storeDurably()
                .build();
    }

    @Bean
    public Trigger helloTrigger() {
        return TriggerBuilder.newTrigger()
                .forJob(helloJobDetail())
                .withIdentity("helloTrigger", "group1")
                .withSchedule(CronScheduleBuilder.cronSchedule("0 */5 * * * ?")) // every 5 minutes
                .build();
    }
}
```

#### 2. Using @Scheduled + Quartz (hybrid approach)

You can still use Spring's `@Scheduled` annotation, but back it with Quartz persistence/clustering:

```properties
spring.task.scheduling.pool.size=10
spring.task.scheduling.thread-name-prefix=scheduled-
# Quartz will be used under the hood if you have starter-quartz
```

But most people use either **pure @Scheduled** (simple cases) or **pure Quartz** (advanced needs).

### Typical Use Cases in Spring Boot + Quartz

- Send daily/weekly reports
- Clean up old database records
- Refresh caches every hour
- Process delayed messages from a queue
- Run batch jobs at night
- Synchronize data between systems on a schedule
- In clustered environments: ensure a job runs only once (not duplicated)

### Quick Comparison: @Scheduled vs Quartz in Spring Boot

| Requirement                        | @Scheduled (Spring)          | Quartz + Spring Boot Starter     |
|------------------------------------|-------------------------------|-----------------------------------|
| Code complexity                    | Very low                      | Medium                            |
| Persistence                        | No                            | Yes                               |
| Clustering                         | No                            | Yes                               |
| Dynamic scheduling at runtime      | Hard                          | Easy                              |
| Misfire policies                   | Limited                       | Very rich                         |
| Suitable for                      | 5–20 simple jobs              | 50+ jobs, enterprise, HA needed   |

### Minimal Getting Started Example (Spring Boot 3.x)

1. Add dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-quartz</artifactId>
</dependency>
```

2. Create a job:

```java
@Component
public class SampleJob implements Job {

    private static final Logger log = LoggerFactory.getLogger(SampleJob.class);

    @Override
    public void execute(JobExecutionContext context) {
        log.info("Sample Quartz job executed at {}", LocalDateTime.now());
    }
}
```

3. Schedule it:

```java
@Configuration
public class QuartzSchedulerConfig {

    @Bean
    public JobDetail jobDetail() {
        return JobBuilder.newJob(SampleJob.class)
                .withIdentity("sampleJob")
                .storeDurably()
                .build();
    }

    @Bean
    public Trigger trigger(JobDetail jobDetail) {
        return TriggerBuilder.newTrigger()
                .forJob(jobDetail)
                .withIdentity("sampleTrigger")
                .withSchedule(SimpleScheduleBuilder.repeatSecondlyForever(30)) // every 30 seconds
                .build();
    }
}
```

4. Run → see logs every 30 seconds.

Let me know if you want:

- JDBC persistent store setup
- Clustering configuration
- Dynamic job creation via REST API
- Comparison with Spring @Scheduled + ShedLock
- Migration from @Scheduled to Quartz

Happy scheduling! ⏰