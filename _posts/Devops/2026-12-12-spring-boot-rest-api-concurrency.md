---
layout: post
title: "Building a Spring Boot REST API: From Maven to Atomic Updates"
date: 2026-12-12 14:00:00 +1000
categories: Devops
description: "A hands-on Java 21 temperature monitoring API, covering Maven, Spring Boot request processing, Jackson debugging, REST semantics, race conditions and distributed consistency."
---

**A thread-safe data structure does not automatically make a business operation atomic.** That was one of the most useful lessons I rediscovered while building a small temperature monitoring API in Java and Spring Boot.

Coming from a C++, Linux and networking background, I wanted to understand the mechanics of the framework rather than simply follow a tutorial. I started with a Celsius-to-Fahrenheit endpoint, then progressively added resource-oriented APIs, validation, concurrency control and deletion. The result is a small but useful platform for exploring larger system-design decisions.

[Explore the API Playground source code on GitHub](https://github.com/joshis1/Networking/tree/master/resources/api-design/api-playground).

<img src="{{ '/assets/img/spring-boot-temperature-api.svg' | relative_url }}" alt="Spring Boot request lifecycle from HTTP client through Tomcat, DispatcherServlet, Jackson, controller and service to an atomic map update; future shared PostgreSQL and Redis architecture" loading="lazy">

## 1. Define the problem before choosing technology

The application maintains the latest temperature reading for each sensor. A reading contains a sensor ID, temperature and timestamp (epoch milliseconds in the examples). A newer reading replaces an older one; delayed or duplicate timestamps must not overwrite the latest value. Clients can retrieve or delete a reading.

For an illustrative scale of 1,000 sensors reporting every ten seconds, the average ingestion rate is 100 requests per second (6,000 per minute), assuming one request per report. Bursts and retries could increase that rate. This is a design assumption, not a measured benchmark.

The first implementation is deliberately in memory, with no database or authentication. It lets me focus on the API contract and correctness before introducing infrastructure.

## 2. Maven, Java and the Spring Boot mental model

My environment was Windows, VS Code, Java 21, Spring Boot 4.2.0, Maven Wrapper and embedded Tomcat on port 8080. I used a Linux terminal and Postman as HTTP clients. A separate global Maven installation was unnecessary because the project includes the wrapper.

The `pom.xml` is Maven's Project Object Model: it declares project coordinates, Java version, dependencies and build plugins. The Spring Boot parent manages compatible dependency versions; the Boot Maven plugin supports packaging and running the application. Maven resolves dependencies and compiles source into bytecode; it is not the HTTP server.

| Familiar concept | Java / Spring equivalent |
| --- | --- |
| Makefile or CMake configuration | `pom.xml` (also manages dependencies and lifecycle) |
| C++ source / compiled object | `.java` / `.class` bytecode |
| Runtime process | JVM |
| Linked or packaged libraries | JAR dependencies on the classpath |
| Service initialization | Spring application context |
| HTTP listener and worker threads | Embedded Tomcat |
| Explicit object construction / wiring | Constructor-based dependency injection |

Earlier Maven experiments exposed a compiler configuration error, `release version 5 not supported`, when using a newer JDK. That reinforced the distinction between the installed JDK and the compiler release configured by Maven. In this project, the target is Java 21. I can inspect the actual Java and Maven versions rather than guessing:

```powershell
java -version
.\mvnw.cmd -v
.\mvnw.cmd clean spring-boot:run
```

The wrapper launches Maven using the project's configured distribution. `clean` removes build output, and `spring-boot:run` compiles and runs the application. `package` produces the application artifact (an executable JAR when the Boot packaging plugin is configured):

```powershell
.\mvnw.cmd clean package
java -jar target/api-playground-0.0.1-SNAPSHOT.jar
```

## 3. What actually happens when Spring Boot starts?

A typical entry point calls `SpringApplication.run(...)` from a class annotated with `@SpringBootApplication`. This combines configuration, auto-configuration and component scanning. Spring builds its application context, discovers components such as `@Service` and `@RestController`, and wires their dependencies. With the web stack present, embedded Tomcat starts listening for HTTP traffic.

A controller receives HTTP requests and translates them into service calls and HTTP responses. A service implements business rules. Constructor injection makes the dependency explicit:

```java
private final TemperatureService tempService;

public TemperatureController(TemperatureService temp) {
    this.tempService = temp;
}
```

Spring supplies the managed service instance. A singleton service is shared across requests in the same application context; it is not automatically thread-safe. That distinction becomes important later.

For a PUT request, the conceptual flow is:

1. Tomcat accepts the HTTP request.
2. Spring MVC's `DispatcherServlet` selects the mapped controller method.
3. Argument resolvers extract the path variable; a message converter uses Jackson to deserialize the JSON body into a Java object.
4. The controller validates request identity and invokes the service.
5. The service atomically updates the in-memory state.
6. `ResponseEntity` describes the response status, headers and optional body; Spring serializes a response body when necessary.

`@RequestParam` reads query parameters, `@PathVariable` identifies a resource from the URL, and `@RequestBody` binds the request payload. The first Celsius conversion endpoint uses a query parameter; the sensor endpoint uses a path variable and JSON body.

## 4. Debugging Jackson: follow the evidence

My first PUT reached the application but returned HTTP 500. The log reported:

```text
HttpMessageConversionException
Failed to find the canonical Record constructor of type
com.shri.api_playground.model.TemperatureModel
```

Because argument deserialization occurs before controller invocation, debugging only the service would have missed the failing boundary. The record itself was valid Java syntax. A clean Maven rebuild then revealed a missing package declaration and cascading compilation errors. The corrected model was:

```java
package com.shri.api_playground.model;

public record TemperatureModel(String sensorId, double temperature,
                               long timestamp) {
}
```

A Java record provides a canonical constructor and component accessors such as `sensorId()` and `timestamp()`. It is a concise data carrier; it does not need handwritten getters for this use case. After restoring the package and rebuilding, PUT and GET worked. The package error was confirmed; the precise causal mechanism behind the earlier Jackson runtime exception was not independently isolated.

## 5. Improve the development feedback loop

Saving a Java file does not necessarily update a running JVM. I explored Spring Boot DevTools to reduce manual stop/start cycles:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

With compatible Spring Boot dependency management, no explicit dependency version is required. VS Code's Java tooling can incrementally compile saved source when automatic building is enabled (`java.autobuild.enabled`). DevTools monitors changes to the runtime classpath and restarts the application context. It does not compile Java source or perform a complete Maven build on its own. If the IDE output is not on the running classpath, `mvnw.cmd compile` in a separate terminal is a useful fallback. A restart clears the in-memory readings.

I also enabled formatting on save; on Windows, `Shift + Alt + F` formats the document. DevTools restart behavior itself remains an item to verify in the local environment.

## 6. Resource-oriented REST API

The latest reading is a single resource identified by the sensor ID:

```text
/api/v1/sensors/{sensorId}/readings/latest
```

| Method | Behavior | Response |
| --- | --- | --- |
| GET | Retrieve latest reading | 200 with JSON; 404 if absent |
| PUT | Insert or conditionally replace | 204; 400 for inconsistent sensor ID |
| DELETE | Remove latest reading | 200 with removed object; 404 if absent |

PUT serves both create and update because the client knows the resource identity. In this implementation a stale or equal-timestamp PUT is a successful no-op (204). A different API could expose that distinction explicitly. DELETE returning 200 with the deleted representation is a deliberate alternative to 204 with no body.

A request initially accepted mismatched URL and body sensor IDs. The service uses the body ID as its map key, so the API could silently write a different sensor's resource. I added this check before the service call:

```java
if (!sensorId.equals(reading.sensorId())) {
    return ResponseEntity.badRequest().build();
}
```

In Java, `==` and `!=` on object references compare identity, not string content. Calling `.equals()` on the non-null path ID also handles a null body ID safely. Additional input validation (including missing timestamp and temperature, range and authorization) is still needed for production.

## 7. From thread safety to atomicity

My first approach used `ConcurrentHashMap<String, TemperatureModel>`. A plain `put()` overwrote readings regardless of timestamp. I improved it with a sequential check:

```java
var existing = readings.get(temp.sensorId());
if (existing == null || temp.timestamp() > existing.timestamp()) {
    readings.put(temp.sensorId(), temp);
}
```

The null check handles the first reading. Short-circuit evaluation prevents accessing `existing.timestamp()` when no entry exists. But the logic has a check-then-act race: `get()` and `put()` are individually thread-safe, while the compound operation is not atomic.

| Step | Thread A | Thread B | Stored timestamp |
| --- | --- | --- | --- |
| 1 | Reads 2000 | | 2000 |
| 2 | | Reads 2000 | 2000 |
| 3 | Incoming 3000 passes | Incoming 4000 passes | 2000 |
| 4 | | Writes 4000 | 4000 |
| 5 | Writes 3000 | | 3000 (incorrect) |

My C++ instinct was to introduce a mutex. That would work if the entire read–compare–write critical section were protected, but a global lock could unnecessarily serialize independent sensor updates. Java's map offers a better abstraction for this case: `compute()`.

```java
@Service
public class TemperatureService {
    private final ConcurrentHashMap<String, TemperatureModel> readings =
            new ConcurrentHashMap<>();

    public void saveTemperature(TemperatureModel temp) {
        readings.compute(temp.sensorId(), (k, existing) -> {
            if (existing == null || existing.timestamp() < temp.timestamp()) {
                return temp;
            }
            return existing;
        });
    }

    public TemperatureModel getTemperature(String sensorId) {
        return readings.get(sensorId);
    }

    public TemperatureModel deleteTemperature(String sensorId) {
        return readings.remove(sensorId);
    }
}
```

The computation is atomic for the relevant mapping. Different keys can generally progress concurrently, although implementation-level contention is possible. The lambda receives the current value; another `get()` is unnecessary. Returning `null` from `compute()` removes the mapping, a subtle mistake I corrected by returning the existing value when the incoming event is stale.

The resulting invariant is that stored timestamps do not decrease during updates for a given sensor, until its reading is deleted. A deletion followed by a delayed PUT can recreate the resource; preventing that would require an additional deletion/version policy. Clock accuracy and timestamp semantics also matter in a real sensor system.

Average map lookup/update complexity is O(1) for typical hash distribution, with O(n) space for n sensors. This is not a latency guarantee under contention.

## 8. Apply the same principle to DELETE

I initially performed a GET followed by a remove. Two concurrent requests could both see an existing reading before either deleted it. The map's `remove()` already returns the removed object, or null if absent, so a separate lookup is unnecessary.

```java
@DeleteMapping("/api/v1/sensors/{sensorId}/readings/latest")
public ResponseEntity<TemperatureModel> deleteTemperature(
        @PathVariable String sensorId) {
    var val = tempService.deleteTemperature(sensorId);
    if (val == null) {
        return ResponseEntity.notFound().build();
    }
    return ResponseEntity.ok(val);
}
```

A missing resource is 404, not 400. Repeated DELETE requests can return different status codes and still be idempotent: in the absence of intervening writes, the intended resulting state is the same (the resource is absent). Idempotency is about effect, not identical responses.

## 9. Test through HTTP, not only through code inspection

With the application on port 8080, a client can exercise the contract using curl or Postman. For example, from a shell with access to the server:

```bash
url=http://localhost:8080/api/v1/sensors/S010/readings/latest
curl -i -X PUT "$url" -H 'Content-Type: application/json' \
  -d '{"sensorId":"S010","temperature":25,"timestamp":1000}'
curl -i "$url"
curl -i -X DELETE "$url"
```

In Postman, select the method, enter the URL, choose Body → raw → JSON for PUT, and inspect the response status and body. When testing changed Java code, ensure the running application has actually reloaded.

| Test case | Expected result |
| --- | --- |
| GET missing sensor | 404 |
| Initial PUT, timestamp 1000, 25°C | 204; GET returns 25°C |
| Newer PUT, timestamp 2000, 30°C | 204; GET returns 30°C |
| Stale PUT, timestamp 1500, 20°C | 204; GET remains 30°C |
| Equal timestamp, different value | 204; GET retains existing value |
| Latest PUT, timestamp 3000, 40°C | 204; GET returns 40°C |
| URL/body sensor mismatch or null body ID | 400 |
| DELETE existing / repeat DELETE | 200 with removed value / 404 |
| GET after DELETE | 404 |

GET/PUT were exercised with curl and Postman, and the five timestamp acceptance tests were completed in the practical session. Final negative validation and DELETE response captures, automated tests and concurrent stress tests remain to be verified. Code inspection is not a substitute for those tests.

## 10. Where local concurrency stops: horizontal scaling

If I deploy two Spring Boot applications behind an AWS Application Load Balancer, each JVM owns its own heap and map. A PUT routed to instance A may not be visible to a GET routed to instance B. Local atomicity is not distributed consistency.

The next architecture externalizes state. For this learning project I plan to use PostgreSQL (eventually Amazon RDS) as the durable source of truth and Redis (eventually ElastiCache) as a shared cache. A database-side conditional upsert must preserve the timestamp invariant; merely moving the original read–compare–write code to a repository would recreate the race across processes.

For reads, cache-aside checks Redis first and queries PostgreSQL on a miss. Writes and deletes require a deliberate invalidation strategy after database commit, with attention to concurrent cache fills and bounded staleness. A simple TTL alone is not a strong consistency guarantee. If strict latest-value semantics are required, reading from the authoritative database may be preferable.

DynamoDB is also a credible alternative for this key-based access pattern, using conditional writes and an appropriate read consistency mode. Redis alone might suffice if the business explicitly accepts data loss and a recovery gap. A ten-second reporting interval does not imply a ten-second recovery guarantee: service restoration, the next report and delivery delay all contribute. For safety-critical monitoring, missing or stale telemetry must be visible rather than interpreted as normal operation.

At the illustrative 100 writes/second, the extra cache and Kubernetes layers are learning choices, not proven production necessities. Measure workload and business requirements before adding them.

## 11. The next finite implementation milestones

| Milestone | Planned outcome |
| --- | --- |
| API refinement | Error response record, validation, DTO boundaries, exception handling, API documentation |
| Automated tests | JUnit, integration tests and concurrent update/delete tests |
| PostgreSQL | Schema, repository, atomic conditional upsert, transactions |
| Redis | Cache-aside, invalidation, TTL, shared-state tests |
| Security | Spring Security, trusted JWT issuer, token validation and authorization; 401/403 tests |
| Docker | Executable JAR, image, environment configuration and Compose |
| CI/CD | GitHub Actions build/test/image pipeline |
| Kubernetes | Local deployment, service, configuration, probes, scaling, rollback |
| Observability | Actuator, metrics, logs, health and failure testing |
| AWS | ECR, RDS, ElastiCache and evaluation of ECS versus EKS; cleanup after labs |

These are planned capabilities, not claims of an existing production deployment. The current checkpoint is the in-memory CRUD application. The next coding task is a structured `ErrorResponse`, followed by automated tests.

## Closing thought

The biggest benefit of this exercise was connecting familiar systems concepts to a different technology stack. Maven is a build tool, Spring manages application components, Tomcat handles HTTP, Jackson converts representations, and the service owns business invariants. Each abstraction has a boundary. Engineering judgement means knowing where that boundary ends and choosing the simplest mechanism that preserves correctness beyond it.

[Source code: API Playground](https://github.com/joshis1/Networking/tree/master/resources/api-design/api-playground) · [More articles](https://joshis1.github.io/)
