# API Gateway Service

The entry point for the microservices architecture, built with **Spring Cloud Gateway**. It handles routing, security, and load balancing.

## 🚦 Routing Configurations
This service demonstrates three routing methods:
1. **Static YAML**: Configured in `application.yml`.
2. **Static Java**: Configured using `RouteLocatorBuilder` beans.
3. **Dynamic Discovery**: Automatically routes to services registered in Eureka.

## ⚙️ Configuration
The gateway is configured to forward requests:
- `/customers/**` -> `customer-service`
- `/products/**` -> `inventory-service`
