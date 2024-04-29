# Issue Title
Fix for Incorrect Kubernetes Port Annotation

# Issue Description & Requirements
The issue is related to the incorrect port annotation when deploying Quarkus applications to Kubernetes. The `prometheus.io/port` annotation is not correctly set when management is enabled. The requirement is to correctly set the `prometheus.io/port` annotation based on the `quarkus.management.port` configuration.

# Changes to the Source Code Files
The changes are made in the `KindProcessor.java` file in the `io.quarkus.kind.deployment` package. The `createAnnotations` method is updated to check if management is enabled and if the annotation key is `"prometheus.io/port"`. If both conditions are true, it produces a new `KubernetesAnnotationBuildItem` with the key `k`, the value `managementPort`, and the target `KIND`.

# Design of the Fix
The fix involves checking the `quarkus.management.enabled` configuration and the annotation key. If management is enabled and the annotation key is `"prometheus.io/port"`, the value of the annotation is overridden with the management port. Otherwise, the original value of the annotation is kept.

# UML Use Case Written in PLANTUML
```plantuml
@startuml
actor Developer
participant "KindProcessor.java" as KP
participant "KubernetesConfig" as KC
participant "BuildProducer<KubernetesAnnotationBuildItem>" as BP

Developer -> KP : Calls createAnnotations(config, annotations)
activate KP
KP -> KC : Calls getAnnotations()
activate KC
KC --> KP : Returns map of annotations
deactivate KC
KP -> KP : Checks if management is enabled and if key is "prometheus.io/port"
KP -> BP : Calls produce(new KubernetesAnnotationBuildItem(k, managementPort, KIND)) if conditions are met
KP -> BP : Calls produce(new KubernetesAnnotationBuildItem(k, v, KIND)) if conditions are not met
deactivate KP
@enduml