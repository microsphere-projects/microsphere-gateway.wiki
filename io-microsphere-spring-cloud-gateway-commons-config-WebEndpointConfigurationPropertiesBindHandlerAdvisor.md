# WebEndpointConfigurationPropertiesBindHandlerAdvisor

**Type:** `Class` | **Module:** `microsphere-spring-cloud-gateway-commons` | **Package:** `io.microsphere.spring.cloud.gateway.commons.config` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-gateway-commons/src/main/java/io/microsphere/spring/cloud/gateway/commons/config/WebEndpointConfigurationPropertiesBindHandlerAdvisor.java`](https://github.com/microsphere-projects/microsphere-gateway/blob/main/microsphere-spring-cloud-gateway-commons/src/main/java/io/microsphere/spring/cloud/gateway/commons/config/WebEndpointConfigurationPropertiesBindHandlerAdvisor.java)

## Overview

The `ConfigurationPropertiesBindHandlerAdvisor` class for `WebEndpointConfig`

### Declaration

```java
public class WebEndpointConfigurationPropertiesBindHandlerAdvisor implements ConfigurationPropertiesBindHandlerAdvisor,
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.10-SNAPSHOT`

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
    <artifactId>microsphere-spring-cloud-gateway-commons</artifactId>
    <version>${microsphere-gateway.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-gateway-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-gateway#getting-started) guide.

### Import

```java
import io.microsphere.spring.cloud.gateway.commons.config.WebEndpointConfigurationPropertiesBindHandlerAdvisor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `apply` |  |
| `onFinish` |  |
| `setEnvironment` |  |

## See Also

- `ConfigurationPropertiesBindHandlerAdvisor`
- `WebEndpointConfig`

---

*This documentation was auto-generated from the source code of [microsphere-gateway](https://github.com/microsphere-projects/microsphere-gateway).*
