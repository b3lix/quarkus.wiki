# quarkus.otel.traces.suppress-non-application-uris not working with quarkus.management.enabled [#36510](https://github.com/quarkusio/quarkus/issues/36510)

## Issue Description & Requirements

### Describe the bug
The default behaviour of `quarkus.otel.traces.suppress-non-application-uris` is to suppress trace collection of non applicative uris, everything is fine with standard confs, but if I enable the management interface through `quarkus.management.enabled=true` suppresion will fail.

### Expected behavior
With `quarkus.management.enabled` set to true, health check will be redirect to `0.0.0.0:9000/q/health` and trace collection will continue to be suppresed.

### Actual behavior
Otel trace collection is not suppressed and it seems that `quarkus.otel.traces.suppress-non-application-uris` is been ignored.

### How to Reproduce?
```
         io.quarkus.platform:quarkus-bom:pom:3.4.3 ✔

Extensions from io.quarkus.platform:quarkus-bom:
         io.quarkus:quarkus-resteasy-reactive-jackson ✔
         io.quarkus:quarkus-smallrye-health ✔
         io.quarkus:quarkus-config-yaml ✔
         io.quarkus:quarkus-arc ✔
         io.quarkus:quarkus-rest-client-reactive-jackson ✔

 Extensions from unknown origin:
         io.quarkiverse.opentelemetry.exporter:quarkus-opentelemetry-exporter-gcp:2.0.0.Final
```

`application.yaml`
```
quarkus:
  otel:
    traces:
      suppress-non-application-uris: true
  management:
    enabled: true
  opentelemetry:
    tracer:
      exporter:
        gcp:
          enabled: false
        otlp:
          enabled: true
```

1. make call to health api  
`curl localhost:9000/q/health`
2. check on Otel receiver (ex. Jaeger)
3. will see a trace for health call

### Output of `uname -a` or `ver`
Darwin *** 23.0.0 Darwin Kernel Version 23.0.0: Fri Sep 15 14:41:43 PDT 2023; root:xnu-10002.1.13~1/RELEASE_ARM64_T6000 arm64

### Output of `java -version`
openjdk 17.0.6 2023-01-17 OpenJDK Runtime Environment Temurin-17.0.6+10 (build 17.0.6+10) OpenJDK 64-Bit Server VM Temurin-17.0.6+10 (build 17.0.6+10, mixed mode)

### GraalVM version (if different from Java)
No response

### Quarkus version or git rev
3.4.3

### Build tool (ie. output of `mvnw --version` or `gradlew --version`)
Apache Maven 3.9.3

### Additional information
Another case:  
We have set these settings:
```
quarkus.management.enabled=true
quarkus.management.host=localhost
quarkus.management.port=9002
quarkus.management.root-path=/management
```
The requests to /management/health and /management/metrics are being recorded now, which produces a lot of unnecessary traces.

## Design of the fix
This issue is related to `OpenTelemetry` extension. While investigating this issue, we went through files in `quarkus/extensions/opentelemetry/` to search where `suppressNonApplicationUris` and related variables are used.
For reproducing this issue, we created application using quarkus. Application contains following extensions:
```
resteasy
smallrye-health
config-yaml
arc
rest-client-reactive-jackson
opentelemetry-exporter
```

After setting up, application, and tracing tool Jaeger, we enabled the management interface, and observed traces which should be suppressed. But the issue was reproduced successfully. 

## Communication with the community
During work on this issue, we contacted developer working on quarkus project. We asked for help, help was delivered specifically with building the application and providing useful documentation and links. This helped for better understanding of issue, but still we did not manage to fix it.

## Conclusion
This fix was not successfully submitted before deadline, because of complexity, time and lack of knowledge with related part of a project. Main issue we faced was during setting up application, with specific dependencies, which have older versions. We faced inconsistencies and problems during building the app.