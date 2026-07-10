# Microsphere Gateway - API Documentation

Welcome to the **Microsphere Gateway** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.15-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-gateway](https://github.com/microsphere-projects/microsphere-gateway)

## Modules

### microsphere-spring-cloud-gateway-commons

**`io.microsphere.spring.cloud.gateway.commons.annotation`**

- 🏷️ [ConditionalOnMicrosphereGatewayEnabled](io-microsphere-spring-cloud-gateway-commons-annotation-ConditionalOnMicrosphereGatewayEnabled) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnMicrosphereWebEndpointMappingEnabled](io-microsphere-spring-cloud-gateway-commons-annotation-ConditionalOnMicrosphereWebEndpointMappingEnabled) - Annotation - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.commons.config`**

- 📦 [ConfigUtils](io-microsphere-spring-cloud-gateway-commons-config-ConfigUtils) - Class - Since 1.0.0
- 📦 [WebEndpointConfig](io-microsphere-spring-cloud-gateway-commons-config-WebEndpointConfig) - Class - Since 1.0.0
- 📦 [WebEndpointConfigurationPropertiesBindListener](io-microsphere-spring-cloud-gateway-commons-config-WebEndpointConfigurationPropertiesBindListener) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.commons.constants`**

- 🔌 [CommonConstants](io-microsphere-spring-cloud-gateway-commons-constants-CommonConstants) - Interface - Since 1.0.0
- 🔌 [CommonsPropertyConstants](io-microsphere-spring-cloud-gateway-commons-constants-CommonsPropertyConstants) - Interface - Since 1.0.0
- 🔌 [RouteConstants](io-microsphere-spring-cloud-gateway-commons-constants-RouteConstants) - Interface - Since 1.0.0

### microsphere-spring-cloud-gateway-server-webflux

**`io.microsphere.spring.cloud.gateway.server.webflux.annotation`**

- 🏷️ [ConditionalOnGatewayAvailable](io-microsphere-spring-cloud-gateway-server-webflux-annotation-ConditionalOnGatewayAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnGatewayEnabled](io-microsphere-spring-cloud-gateway-server-webflux-annotation-ConditionalOnGatewayEnabled) - Annotation - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webflux.autoconfigure`**

- 📦 [GatewayAutoConfiguration](io-microsphere-spring-cloud-gateway-server-webflux-autoconfigure-GatewayAutoConfiguration) - Class - Since 1.0.0
- 📦 [WebEndpointMappingGatewayAutoConfiguration](io-microsphere-spring-cloud-gateway-server-webflux-autoconfigure-WebEndpointMappingGatewayAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webflux.constants`**

- 🔌 [GatewayPropertyConstants](io-microsphere-spring-cloud-gateway-server-webflux-constants-GatewayPropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webflux.context`**

- 📦 [WebEndpointApplicationContextInitializer](io-microsphere-spring-cloud-gateway-server-webflux-context-WebEndpointApplicationContextInitializer) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webflux.event`**

- 📦 [DisabledHeartbeatEventRouteRefreshListenerInterceptor](io-microsphere-spring-cloud-gateway-server-webflux-event-DisabledHeartbeatEventRouteRefreshListenerInterceptor) - Class - Since 1.0.0
- 📦 [PropagatingRefreshRoutesEventApplicationListener](io-microsphere-spring-cloud-gateway-server-webflux-event-PropagatingRefreshRoutesEventApplicationListener) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webflux.filter`**

- 📦 [DefaultGatewayFilterChain](io-microsphere-spring-cloud-gateway-server-webflux-filter-DefaultGatewayFilterChain) - Class - Since 1.0.0
- 📦 [WebEndpointMappingGlobalFilter](io-microsphere-spring-cloud-gateway-server-webflux-filter-WebEndpointMappingGlobalFilter) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webflux.handler`**

- 📦 [CachingFilteringWebHandler](io-microsphere-spring-cloud-gateway-server-webflux-handler-CachingFilteringWebHandler) - Class - Since 1.0.0
- 📦 [FilteringWebHandlerBeanDefinitionRegistryPostProcessor](io-microsphere-spring-cloud-gateway-server-webflux-handler-FilteringWebHandlerBeanDefinitionRegistryPostProcessor) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webflux.util`**

- 📦 [GatewayUtils](io-microsphere-spring-cloud-gateway-server-webflux-util-GatewayUtils) - Class - Since 1.0.0

### microsphere-spring-cloud-gateway-server-webmvc

**`io.microsphere.spring.cloud.gateway.server.webmvc.annotation`**

- 🏷️ [ConditionalOnGatewayServerMvcAvailable](io-microsphere-spring-cloud-gateway-server-webmvc-annotation-ConditionalOnGatewayServerMvcAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnGatewayServerMvcEnabled](io-microsphere-spring-cloud-gateway-server-webmvc-annotation-ConditionalOnGatewayServerMvcEnabled) - Annotation - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webmvc.autoconfigure`**

- 📦 [WebEndpointMappingGatewayServerMvcAutoConfiguration](io-microsphere-spring-cloud-gateway-server-webmvc-autoconfigure-WebEndpointMappingGatewayServerMvcAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webmvc.constants`**

- 🔌 [GatewayPropertyConstants](io-microsphere-spring-cloud-gateway-server-webmvc-constants-GatewayPropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webmvc.context`**

- 📦 [WebEndpointApplicationContextInitializer](io-microsphere-spring-cloud-gateway-server-webmvc-context-WebEndpointApplicationContextInitializer) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.gateway.server.webmvc.filter`**

- 📦 [WebEndpointMappingHandlerFilterFunction](io-microsphere-spring-cloud-gateway-server-webmvc-filter-WebEndpointMappingHandlerFilterFunction) - Class - Since 1.0.0
- 📦 [WebEndpointMappingHandlerSupplier](io-microsphere-spring-cloud-gateway-server-webmvc-filter-WebEndpointMappingHandlerSupplier) - Class - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-gateway#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-gateway#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-gateway#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-gateway](https://github.com/microsphere-projects/microsphere-gateway). To update, trigger the `wiki-publish` workflow.*
