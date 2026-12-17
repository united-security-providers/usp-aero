---
title: "Backend Resilience"
weight: 80
---

# Backend Resilience

Overrides the service's [Backend Resilience](../backend-resilience) settings for this one route.
Passive health check and retries are overridden separately. A section left on `Inherited` follows the
service. Switching it to `Custom` makes its fields editable, and any field left unchanged keeps
inheriting the service value.

## Passive health check

### Custom {#phcCustom}

Whether this route overrides the service's passive health check. On `Inherited` the route uses the
service settings. On `Custom` the fields below become editable, an overridden field is marked, and a
reset control returns it to the inherited value.

- **Values:** `Inherited`, `Custom`
- **Default:** `Inherited`

The fields below are the service-level [Passive health check](../backend-resilience#phcEnabled) fields
and take the same values. Each one defaults to the value inherited from the service. Passive health
check only has an effect on a route whose backend resolves to more than one endpoint.

### Eject after consecutive connection failures {#consecutiveLocalOriginFailures}

Overrides [the service value](../backend-resilience#consecutiveLocalOriginFailures).

- **Values:** `1`–`10`
- **Default:** inherited

### Eject after consecutive gateway errors {#gatewayErrorsEnabled}

Overrides [the service value](../backend-resilience#gatewayErrorsEnabled).

- **Values:** on, off
- **Default:** inherited

### Number of gateway errors {#consecutiveGatewayErrors}

Overrides [the service value](../backend-resilience#consecutiveGatewayErrors). Shown when
[Eject after consecutive gateway errors](#gatewayErrorsEnabled) is on.

- **Values:** `1`–`20`
- **Default:** inherited

### Eject after consecutive 5xx errors {#fiveXxEnabled}

Overrides [the service value](../backend-resilience#fiveXxEnabled).

- **Values:** on, off
- **Default:** inherited

### Number of 5xx errors {#consecutive5xxErrors}

Overrides [the service value](../backend-resilience#consecutive5xxErrors). Shown when
[Eject after consecutive 5xx errors](#fiveXxEnabled) is on.

- **Values:** `1`–`20`
- **Default:** inherited

### Ejection time {#baseEjectionTime}

Overrides [the service value](../backend-resilience#baseEjectionTime).

- **Values:** [duration](../../../value-types#duration)
- **Default:** inherited

### Advanced settings {#advancedEnabled}

Reveals the advanced passive-health-check fields below. It changes nothing on its own.

- **Values:** on, off
- **Default:** off

### Maximum ejection time {#maxEjectionTime}

Overrides [the service value](../backend-resilience#maxEjectionTime). Must be at least the
[Ejection time](#baseEjectionTime).

- **Values:** [duration](../../../value-types#duration)
- **Default:** inherited

### Maximum ejected endpoints {#maxEjectionPercent}

Overrides [the service value](../backend-resilience#maxEjectionPercent). With exactly two endpoints at
most one is ejected, whatever the percentage.

- **Values:** `1`–`100`, in percent
- **Default:** inherited

### Eject on high failure rate {#failureRateEnabled}

Overrides [the service value](../backend-resilience#failureRateEnabled).

- **Values:** on, off
- **Default:** inherited

### Failure rate threshold {#failurePercentageThreshold}

Overrides [the service value](../backend-resilience#failurePercentageThreshold). Shown when
[Eject on high failure rate](#failureRateEnabled) is on.

- **Values:** `50`–`100`, in percent
- **Default:** inherited

### Panic threshold {#panicThreshold}

Overrides [the service value](../backend-resilience#panicThreshold).

- **Values:** `0`–`100`, in percent
- **Default:** inherited

### Evaluation interval {#interval}

Overrides [the service value](../backend-resilience#interval).

- **Values:** [duration](../../../value-types#duration)
- **Default:** inherited

## Retry

### Custom {#retryCustom}

Whether this route overrides the service's retry policy. On `Inherited` the route uses the service
settings. On `Custom` the fields below become editable, an overridden field is marked, and a reset
control returns it to the inherited value.

- **Values:** `Inherited`, `Custom`
- **Default:** `Inherited`

The fields below are the service-level [Retry](../backend-resilience#numRetries) fields and take the
same values. Each one defaults to the value inherited from the service.

### Retries {#numRetries}

Overrides [the service value](../backend-resilience#numRetries). `0` disables retries on this route.

- **Values:** `0`–`5`
- **Default:** inherited

### Retry on {#retryOn}

Overrides [the service value](../backend-resilience#retryOn).

- **Values:** `Connection failure`, `Connection reset`, `Gateway error (502/503/504)`, `Any 5xx`.
  Several may be selected.
- **Default:** inherited
- **Required:** yes, when [Retries](#numRetries) is greater than `0`

### Also retry non-idempotent requests (POST, PATCH) {#retryNonIdempotent}

Overrides [the service value](../backend-resilience#retryNonIdempotent).

- **Values:** on, off
- **Default:** inherited

### Timeout per attempt {#perTryTimeout}

The time limit for each individual attempt on this route. When empty, an attempt may use the full
route timeout. It must not be longer than the route's
[Route Total Upstream Timeout](timeouts#totalUpstreamTimeout), and the retries should fit within that
timeout so that later attempts are not cut off.

- **Values:** [duration](../../../value-types#duration)
- **Default:** inherited
