# WebEndpointMappingGlobalFilter

**Type:** `Class` | **Module:** `microsphere-spring-cloud-gateway-server-webflux` | **Package:** `io.microsphere.spring.cloud.gateway.server.webflux.filter` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-gateway-server-webflux/src/main/java/io/microsphere/spring/cloud/gateway/server/webflux/filter/WebEndpointMappingGlobalFilter.java`](https://github.com/microsphere-projects/microsphere-gateway/blob/main/microsphere-spring-cloud-gateway-server-webflux/src/main/java/io/microsphere/spring/cloud/gateway/server/webflux/filter/WebEndpointMappingGlobalFilter.java)

## Overview

`WebEndpointMapping`  `GlobalFilter`

### Declaration

```java
public class WebEndpointMappingGlobalFilter implements GlobalFilter, SmartApplicationListener, ApplicationContextAware,
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.17-SNAPSHOT`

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
import io.microsphere.spring.cloud.gateway.server.webflux.filter.WebEndpointMappingGlobalFilter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `filter` |  |
| `supportsAsyncExecution` |  |
| `supportsEventType` |  |
| `onApplicationEvent` |  |
| `setApplicationContext` |  |
| `setEnvironment` |  |
| `destroy` |  |
| `getOrder` |  |
| `compareTo` |  |

## See Also

- `ReactiveLoadBalancerClientFilter`

---

*This documentation was auto-generated from the source code of [microsphere-gateway](https://github.com/microsphere-projects/microsphere-gateway).*
