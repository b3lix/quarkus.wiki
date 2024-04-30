**Purpose:** This fix ensures that Prometheus correctly monitors the management port of a Quarkus application deployed within a Kubernetes environment.

# Kubernetes extension uses wrong metrics port when management interface is in use #37904: [https://github.com/quarkusio/quarkus/issues/37904](https://github.com/quarkusio/quarkus/issues/37904)

## Issue Description & Requirements

Quarkus applications deployed to Kubernetes with the management interface enabled were not being correctly monitored by Prometheus. The `prometheus.io/port` annotation was set to the main application server port instead of the designated management port.

This fix will ensure the following:

* **Expected Behavior:** When the management interface is enabled (`quarkus.management.enable=true` and `quarkus.management.port=9000`), the deployment has these annotations:
   ```
   prometheus.io/scrape: "true"
   prometheus.io/path: /q/metrics
   prometheus.io/port: "9000"
   prometheus.io/scheme: http
   ```

## Design of the Fix

The fix modifies the `createAnnotations` method in the `KindProcessor` class. Here's how it works:

1. **Check Management Status:** The method checks if the management interface is enabled and if the current annotation key is `"prometheus.io/port"`.
2. **Conditional Annotation:** If the management interface is enabled, a new `KubernetesAnnotationBuildItem` is created with the key `"prometheus.io/port"` and the value set to the `managementPort` configuration. Otherwise, the original annotation is used.


## Changes to the Source Code Files

* **File:** `KindProcessor.java` (within the `io.quarkus.kind.deployment` package)
* **Modification:** The `createAnnotations` method has been updated (see example below).
![Changes to the code](https://github.com/b3lix/quarkus/assets/44947981/d483eee5-93ce-419d-8a9b-3d52d50e22d9)

```java
// Before
annotations.produce(new KubernetesAnnotationBuildItem(k, v, KIND)); 

// After
if (managementEnabled && "prometheus.io/port".equals(k)) {
  annotations.produce(new KubernetesAnnotationBuildItem(k, managementPort, KIND));
} else {
  annotations.produce(new KubernetesAnnotationBuildItem(k, v, KIND)); 
}
```
## Submit the Fix

The fix is ready for review in [Pull Request #2](https://github.com/b3lix/quarkus/pull/2)