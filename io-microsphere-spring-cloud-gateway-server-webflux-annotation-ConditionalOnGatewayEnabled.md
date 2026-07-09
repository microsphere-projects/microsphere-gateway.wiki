# ConditionalOnGatewayEnabled

**Type:** `Annotation` | **Module:** `microsphere-spring-cloud-gateway-server-webflux` | **Package:** `io.microsphere.spring.cloud.gateway.server.webflux.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-gateway-server-webflux/src/main/java/io/microsphere/spring/cloud/gateway/server/webflux/annotation/ConditionalOnGatewayEnabled.java`](https://github.com/microsphere-projects/microsphere-gateway/blob/main/microsphere-spring-cloud-gateway-server-webflux/src/main/java/io/microsphere/spring/cloud/gateway/server/webflux/annotation/ConditionalOnGatewayEnabled.java)

## Overview

The conditional annotation meta-annotates `ConditionalOnProperty @ConditionalOnProperty` for
Spring Cloud Gateway (Reactive) enabled.

### Declaration

```java
public @interface ConditionalOnGatewayEnabled
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.14-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-cloud-gateway-server-webflux</artifactId>
    <version>${microsphere-gateway.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-gateway-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-gateway#getting-started) guide.

### Import

```java
import io.microsphere.spring.cloud.gateway.server.webflux.annotation.ConditionalOnGatewayEnabled;
```

## See Also

- `Conditional`
- `GatewayProperties#PREFIX`
- `ConditionalOnProperty`

---

*This documentation was auto-generated from the source code of [microsphere-gateway](https://github.com/microsphere-projects/microsphere-gateway).*
