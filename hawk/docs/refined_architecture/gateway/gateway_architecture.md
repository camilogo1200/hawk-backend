# Gateway Architecture

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20
> **Technology:** Spring Cloud Gateway
> **Pattern:** Layered Gateway with Custom Filters + BFF

---

## Overview

The API Gateway is the **single entry point** for all external traffic. No service is directly exposed to the internet. Every request — from POS, Web, or webhooks — passes through the Gateway.

The Gateway is built on **Spring Cloud Gateway**, leveraging its built-in capabilities for routing, rate limiting, and security. Only three custom filters are written for Hawk-specific concerns.

---

## Architecture Diagram (Mermaid)

```mermaid
graph TB
    subgraph Clients
        POS["POS Android App"]
        WEB["Admin Web App"]
        HOOK["PSP Webhooks"]
    end

    subgraph "Layer 1: Spring Cloud Gateway"
        GW["Spring Cloud Gateway"]
        GW_ROUTE["Route Definitions - YAML Config"]
        GW_RATE["Rate Limiting - Redis-backed"]
        GW_JWT["JWT Validation - Keycloak Adapter"]
        GW_CORS["CORS Configuration"]
        GW_LOG["Request Logging"]
        GW_TRACE["Trace Propagation - OpenTelemetry"]
    end

    subgraph "Layer 2: Custom Filters"
        FILTER_POP["Device PoP/DST Verification"]
        FILTER_NONCE["Nonce Replay Check - Redis"]
        FILTER_TENANT["Tenant Context Injection"]
    end

    subgraph "Layer 3: Services"
        POS_BFF["Commerce - POS BFF Module"]
        ADMIN_BFF["Commerce / Finance / Identity - Admin routes"]
        WH_ADAPTER["Commerce - Webhook Adapters"]
        IDENTITY["Identity and Platform Service"]
        COMMERCE["Commerce Service"]
        FINANCE["Finance Service"]
        FULFILL["Fulfillment Service"]
    end

    subgraph Infrastructure
        KAFKA["Apache Kafka"]
        REDIS["Redis"]
        PG["PostgreSQL"]
        KC["Keycloak"]
    end

    POS --> GW
    WEB --> GW
    HOOK --> GW

    GW --> GW_ROUTE
    GW --> GW_RATE
    GW --> GW_JWT
    GW --> GW_CORS
    GW --> GW_LOG
    GW --> GW_TRACE

    GW_JWT -.->|validates| KC
    GW_RATE -.->|token bucket| REDIS

    GW --> FILTER_POP
    GW --> FILTER_NONCE
    GW --> FILTER_TENANT
    FILTER_NONCE -.->|lookup| REDIS

    FILTER_POP --> POS_BFF
    FILTER_TENANT --> COMMERCE
    FILTER_TENANT --> FINANCE
    FILTER_TENANT --> IDENTITY
    FILTER_TENANT --> FULFILL
    GW --> WH_ADAPTER
    GW --> ADMIN_BFF

    COMMERCE --> KAFKA
    FINANCE --> KAFKA
    COMMERCE --> PG
    FINANCE --> PG
    IDENTITY --> PG
    FULFILL --> PG
```

---

## Layer 1: Spring Cloud Gateway (Built-in)

These capabilities are provided out-of-the-box by Spring Cloud Gateway. No custom code needed.

### 1.1 Route Definitions

```yaml
spring:
  cloud:
    gateway:
      routes:
        # === POS BFF Routes (composition/orchestration) ===
        - id: checkout
          uri: lb://hawk-commerce
          predicates:
            - Path=/api/v1/sales/*/checkout
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50
                redis-rate-limiter.burstCapacity: 100
                key-resolver: "#{@branchKeyResolver}"

        - id: sync-push
          uri: lb://hawk-commerce
          predicates:
            - Path=/api/v1/sync/push
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 10
                redis-rate-limiter.burstCapacity: 20
                key-resolver: "#{@branchKeyResolver}"

        - id: sync-pull
          uri: lb://hawk-commerce
          predicates:
            - Path=/api/v1/sync/pull,/api/v1/sync/status
          
        - id: pos-websocket
          uri: lb:ws://hawk-commerce
          predicates:
            - Path=/ws/pos

        # === Direct Routes (pass-through) ===
        - id: commerce
          uri: lb://hawk-commerce
          predicates:
            - Path=/api/v1/sales/**,/api/v1/products/**,/api/v1/payments/**

        - id: finance
          uri: lb://hawk-finance
          predicates:
            - Path=/api/v1/bfd/**,/api/v1/money/**,/api/v1/approvals/**,/api/v1/snapshots/**,/api/v1/ledger/**

        - id: identity
          uri: lb://hawk-identity
          predicates:
            - Path=/api/v1/organizations/**,/api/v1/staff/**,/api/v1/devices/**

        - id: fulfillment
          uri: lb://hawk-fulfillment
          predicates:
            - Path=/api/v1/orders/**,/api/v1/manufacturing/**,/api/v1/deliveries/**

        - id: analytics
          uri: lb://hawk-analytics
          predicates:
            - Path=/api/v1/reports/**

        # === Webhook Routes (no JWT, PSP signature verification) ===
        - id: webhooks
          uri: lb://hawk-commerce
          predicates:
            - Path=/api/v1/webhooks/**
          filters:
            - RemoveRequestHeader=Authorization
          metadata:
            skip-jwt-validation: true
            skip-pop-verification: true
```

### 1.2 Rate Limiting (Built-in)

Uses Spring Cloud Gateway's `RequestRateLimiter` filter with Redis backend:

```java
@Bean
public KeyResolver branchKeyResolver() {
    return exchange -> Mono.just(
        exchange.getRequest().getHeaders().getFirst("X-Branch-Id")
    );
}

@Bean
public KeyResolver clientIpKeyResolver() {
    return exchange -> Mono.just(
        Objects.requireNonNull(exchange.getRequest().getRemoteAddress())
            .getAddress().getHostAddress()
    );
}
```

### 1.3 JWT Validation (Spring Security + Keycloak)

```java
@Configuration
@EnableWebFluxSecurity
public class GatewaySecurityConfig {

    @Bean
    public SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
        return http
            .authorizeExchange(exchanges -> exchanges
                // Public endpoints (no JWT)
                .pathMatchers("/api/v1/webhooks/**").permitAll()
                .pathMatchers("/actuator/health/**").permitAll()
                // POS routes require "pos" scope
                .pathMatchers("/api/v1/sync/**", "/ws/pos").hasAuthority("SCOPE_pos")
                // Management routes require "management" scope
                .pathMatchers("/api/v1/organizations/**").hasAuthority("SCOPE_management")
                // Shared routes (any authenticated user with valid audience)
                .anyExchange().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtDecoder(keycloakJwtDecoder())
                    .jwtAuthenticationConverter(jwtAuthConverter())
                )
            )
            .csrf(ServerHttpSecurity.CsrfSpec::disable)
            .build();
    }

    @Bean
    public ReactiveJwtDecoder keycloakJwtDecoder() {
        // Validates JWT against Keycloak's JWKS endpoint
        // Caches JWKS keys for offline validation
        NimbusReactiveJwtDecoder decoder = NimbusReactiveJwtDecoder
            .withJwkSetUri("${keycloak.jwk-set-uri}")
            .build();
        
        // Audience validation — reject tokens not intended for Hawk
        OAuth2TokenValidator<Jwt> audienceValidator = new JwtClaimValidator<List<String>>(
            "aud", 
            aud -> aud != null && (
                aud.contains("hawk-pos-android") || 
                aud.contains("hawk-management-web") || 
                aud.contains("hawk-backoffice-web")
            )
        );
        
        OAuth2TokenValidator<Jwt> withAudience = new DelegatingOAuth2TokenValidator<>(
            JwtValidators.createDefaultWithIssuer("${keycloak.issuer-uri}"),
            audienceValidator
        );
        
        decoder.setJwtValidator(withAudience);
        return decoder;
    }

    @Bean
    public ReactiveJwtAuthenticationConverterAdapter jwtAuthConverter() {
        // Extract Keycloak realm roles + scopes as Spring Security authorities
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(jwt -> {
            Collection<GrantedAuthority> authorities = new ArrayList<>();
            
            // Extract realm_access.roles as ROLE_ authorities
            Map<String, Object> realmAccess = jwt.getClaimAsMap("realm_access");
            if (realmAccess != null) {
                List<String> roles = (List<String>) realmAccess.get("roles");
                if (roles != null) {
                    roles.forEach(role -> authorities.add(
                        new SimpleGrantedAuthority("ROLE_" + role)
                    ));
                }
            }
            
            // Extract scope as SCOPE_ authorities (for route-level checks)
            String scope = jwt.getClaimAsString("scope");
            if (scope != null) {
                Arrays.stream(scope.split(" ")).forEach(s -> 
                    authorities.add(new SimpleGrantedAuthority("SCOPE_" + s))
                );
            }
            
            return authorities;
        });
        return new ReactiveJwtAuthenticationConverterAdapter(converter);
    }
}
```

### 1.4 CORS

```yaml
spring:
  cloud:
    gateway:
      globalcors:
        corsConfigurations:
          '[/**]':
            allowedOrigins:
              - "https://admin.hawk-pos.com"
              - "https://backoffice.hawk-pos.com"
            allowedMethods:
              - GET
              - POST
              - PUT
              - DELETE
              - OPTIONS
            allowedHeaders: "*"
            allowCredentials: true
            maxAge: 3600
```

### 1.5 Trace Propagation

```yaml
management:
  tracing:
    sampling:
      probability: 1.0  # 100% in dev, reduce in production
  otlp:
    tracing:
      endpoint: "http://otel-collector:4318/v1/traces"
```

Spring Cloud Gateway automatically propagates `traceparent` and `tracestate` headers (W3C Trace Context).

---

## Layer 2: Custom Filters (~350 Lines of Code)

### 2.1 Device PoP/DST Verification Filter

```java
@Component
@Order(1)
public class DevicePopVerificationFilter implements GlobalFilter {

    private final DeviceRegistryClient deviceRegistry;

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        // Skip for non-POS routes (webhooks, admin web)
        if (shouldSkip(exchange)) {
            return chain.filter(exchange);
        }

        String deviceId = exchange.getRequest().getHeaders().getFirst("X-Device-Id");
        String dstHeader = exchange.getRequest().getHeaders().getFirst("X-Device-Session-Token");
        String popSignature = exchange.getRequest().getHeaders().getFirst("X-Pop-Signature");

        if (deviceId == null || dstHeader == null || popSignature == null) {
            return unauthorized(exchange, "Missing device authentication headers");
        }

        // Verify DST is valid and not expired
        // Verify PoP signature matches the request
        return deviceRegistry.verifyDevice(deviceId, dstHeader, popSignature)
            .flatMap(deviceContext -> {
                // Inject verified device context as headers for downstream
                exchange.getRequest().mutate()
                    .header("X-Verified-Device-Id", deviceContext.deviceId())
                    .header("X-Verified-Branch-Id", deviceContext.branchId())
                    .build();
                return chain.filter(exchange);
            })
            .onErrorResume(e -> unauthorized(exchange, "Device verification failed"));
    }
}
```

### 2.2 Nonce Replay Defense Filter

```java
@Component
@Order(2)
public class NonceReplayFilter implements GlobalFilter {

    private final ReactiveRedisTemplate<String, String> redis;
    private static final Duration NONCE_TTL = Duration.ofMinutes(5);

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        if (shouldSkip(exchange)) {
            return chain.filter(exchange);
        }

        String nonce = exchange.getRequest().getHeaders().getFirst("X-Nonce");
        String deviceId = exchange.getRequest().getHeaders().getFirst("X-Device-Id");

        if (nonce == null) {
            return unauthorized(exchange, "Missing nonce");
        }

        String nonceKey = "nonce:" + deviceId + ":" + nonce;

        // SETNX: returns true if key was set (nonce is new), false if exists (replay)
        return redis.opsForValue().setIfAbsent(nonceKey, "1", NONCE_TTL)
            .flatMap(wasSet -> {
                if (Boolean.TRUE.equals(wasSet)) {
                    return chain.filter(exchange);  // New nonce, proceed
                } else {
                    return forbidden(exchange, "Nonce replay detected");
                }
            });
    }
}
```

### 2.3 Tenant Context Injection Filter

```java
@Component
@Order(3)
public class TenantContextFilter implements GlobalFilter {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        // Extract tenant info from validated JWT claims
        return ReactiveSecurityContextHolder.getContext()
            .map(ctx -> (Jwt) ctx.getAuthentication().getPrincipal())
            .flatMap(jwt -> {
                String tenantId = jwt.getClaimAsString("tenant_id");
                String staffId = jwt.getSubject();
                String branchId = jwt.getClaimAsString("branch_id");

                // Inject as trusted headers (services trust these because Gateway validated)
                exchange.getRequest().mutate()
                    .header("X-Tenant-Id", tenantId)
                    .header("X-Staff-Id", staffId)
                    .header("X-Staff-Branch-Id", branchId)
                    .header("X-Correlation-Id", 
                        Optional.ofNullable(exchange.getRequest().getHeaders().getFirst("X-Correlation-Id"))
                            .orElse(UUID.randomUUID().toString()))
                    .build();

                return chain.filter(exchange);
            });
    }
}
```

---

## Layer 3: Routing Summary

### What Goes Through BFF (Composition/Orchestration)

| Route | Target | Why BFF |
|-------|--------|---------|
| `POST /api/v1/sales/{id}/checkout` | Commerce POS BFF → Checkout Orchestrator | Multi-step saga coordination |
| `POST /api/v1/sync/push` | Commerce POS BFF → Sync Gateway | Offline operation batch processing |
| `GET /api/v1/sync/pull` | Commerce POS BFF → Sync Gateway | Delta updates for POS |
| `GET /api/v1/sync/status` | Commerce POS BFF → Sync Gateway | Sync batch results |
| `WS /ws/pos` | Commerce POS BFF → WebSocket handler | Real-time push to POS |

### What Routes Directly (Pass-Through)

| Route | Target | Why Direct |
|-------|--------|-----------|
| `GET /api/v1/products/**` | Commerce | Simple CRUD, no composition |
| `GET/POST /api/v1/bfd/**` | Finance | Single-service command |
| `GET/POST /api/v1/money/**` | Finance | Single-service command |
| `GET /api/v1/staff/**` | Identity | Simple CRUD |
| `GET /api/v1/snapshots/**` | Finance | Single-service query |
| `GET /api/v1/reports/**` | Analytics | Single-service query |

### Webhook Routes (No JWT)

| Route | Target | Auth |
|-------|--------|------|
| `POST /api/v1/webhooks/stripe` | Commerce Webhook Adapter | Stripe signature verification |
| `POST /api/v1/webhooks/adyen` | Commerce Webhook Adapter | Adyen HMAC verification |

---

## What Was Removed (vs. Original Gateway Design)

| Feature | Original Approach | Refined Approach |
|---------|------------------|-------------------|
| Custom routing engine | Hand-built routing | Spring Cloud Gateway YAML config |
| Custom rate limiting | Hand-built token bucket | Built-in `RequestRateLimiter` (Redis) |
| Custom circuit breaking | Hand-built | Resilience4j in each service (not gateway) |
| Custom health aggregation | Gateway aggregates all service health | Spring Boot Actuator per service |
| Custom hot reload | Hand-built config refresh | Spring Cloud Config or YAML reload |
| Custom caching | Hand-built cache layer | Redis + Spring Cache in services |
| Custom JWT validation | Hand-built token parsing | Spring Security + Keycloak adapter |
| Custom trace propagation | Hand-built header forwarding | OpenTelemetry auto-instrumentation |

**Net result:** Gateway scope reduced from 3-6 months of custom development to **2-3 weeks of configuration** plus ~350 lines of custom filter code for Hawk-specific concerns (PoP, nonce, tenant injection).

---

## Deployment

```yaml
# docker-compose.yml (excerpt)
hawk-gateway:
  image: hawk-gateway:latest
  ports:
    - "8080:8080"
  environment:
    - SPRING_PROFILES_ACTIVE=docker
    - SPRING_CLOUD_GATEWAY_ROUTES_[0]_URI=http://hawk-commerce:8081
    - SPRING_REDIS_HOST=redis
    - KEYCLOAK_JWK_SET_URI=http://keycloak:8180/realms/hawk/protocol/openid-connect/certs
  depends_on:
    - redis
    - keycloak
    - hawk-commerce
    - hawk-finance
    - hawk-identity
    - hawk-fulfillment
```
