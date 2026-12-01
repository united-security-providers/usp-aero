---
title: "Backend Resilience"
weight: 60
---

# Backend Resilience

How the service reacts when a backend endpoint misbehaves. Two independent mechanisms share this tab.

- Passive health check watches live traffic and temporarily ejects an endpoint that returns too many errors, then re-checks it later.
- Retry re-sends a failed request, to a different endpoint when one is available.

These are the service-wide settings. A single route can override them on its own
[Backend Resilience](routes/backend-resilience) tab.

## Preset

### Preset {#preset}

A named set of passive-health-check values. Selecting a preset fills every passive-health-check field
below. Changing any of those fields switches the preset to `Custom`.

- **Values:** `Default`, `HSP compatible`, `Strict`, `Custom`. `Custom` appears on its own when the
  values match no preset and cannot be selected directly.
- **Default:** `Default`

A service left on the `Default` preset keeps no backend-resilience settings of its own and follows
the built-in defaults.

## Passive health check

### Passive health check {#phcEnabled}

Turns passive health checking on or off for this service. When off, endpoints are never ejected and
the fields below have no effect.

- **Values:** on, off
- **Default:** on

### Eject after consecutive connection failures {#consecutiveLocalOriginFailures}

How many connection failures in a row eject an endpoint. A connection failure is a refused connection,
a connection timeout or a TLS handshake failure.

- **Values:** `1`–`10`
- **Default:** `2`

### Eject after consecutive gateway errors {#gatewayErrorsEnabled}

Whether a run of gateway errors (`502`, `503`, `504`) also ejects an endpoint.

- **Values:** on, off
- **Default:** on

### Number of gateway errors {#consecutiveGatewayErrors}

How many consecutive gateway errors eject an endpoint. Shown when
[Eject after consecutive gateway errors](#gatewayErrorsEnabled) is on.

- **Values:** `1`–`20`
- **Default:** `3`

### Eject after consecutive 5xx errors {#fiveXxEnabled}

Whether a run of any `5xx` responses also ejects an endpoint. A single failing URL can take healthy
endpoints out of service, so this is off by default.

- **Values:** on, off
- **Default:** off

### Number of 5xx errors {#consecutive5xxErrors}

How many consecutive `5xx` responses eject an endpoint. Shown when
[Eject after consecutive 5xx errors](#fiveXxEnabled) is on.

- **Values:** `1`–`20`
- **Default:** `5`

### Ejection time {#baseEjectionTime}

How long an endpoint stays ejected the first time. The time doubles on each further ejection, up to
the [Maximum ejection time](#maxEjectionTime).

- **Values:** [duration](../../value-types#duration)
- **Default:** `30s`

### Advanced settings {#advancedEnabled}

Reveals the advanced passive-health-check fields below. It changes nothing on its own.

- **Values:** on, off
- **Default:** off

### Maximum ejection time {#maxEjectionTime}

The upper limit for the ejection time once it has been doubled on repeated ejections. Must be at least
the [Ejection time](#baseEjectionTime).

- **Values:** [duration](../../value-types#duration)
- **Default:** `300s`

### Maximum ejected endpoints {#maxEjectionPercent}

The largest share of a backend's endpoints that may be ejected at the same time. At least one endpoint
can always be ejected, even when the percentage would allow none.

- **Values:** `1`–`100`, in percent
- **Default:** `50`

### Eject on high failure rate {#failureRateEnabled}

Whether endpoints are also ejected by their failure rate, rather than only by consecutive failures.

- **Values:** on, off
- **Default:** off

### Failure rate threshold {#failurePercentageThreshold}

The share of failed requests at or above which an endpoint is ejected. Needs at least two endpoints
and 50 requests per [Evaluation interval](#interval). Shown when
[Eject on high failure rate](#failureRateEnabled) is on.

- **Values:** `50`–`100`, in percent
- **Default:** `85`

### Panic threshold {#panicThreshold}

When fewer than this share of endpoints are healthy, the service stops ejecting and sends traffic to
all endpoints.

- **Values:** `0`–`100`, in percent
- **Default:** `50`

### Evaluation interval {#interval}

How often ejected endpoints are re-evaluated.

- **Values:** [duration](../../value-types#duration)
- **Default:** `5s`

## Retry

### Retries {#numRetries}

How many times a failed request is retried. `0` disables retries. A retry goes to a different endpoint
when one is available.

- **Values:** `0`–`5`
- **Default:** `2`

### Retry on {#retryOn}

The conditions under which a request is retried.

- **Values:** `Connection failure`, `Connection reset`, `Gateway error (502/503/504)`, `Any 5xx`.
  Several may be selected.
- **Default:** `Connection failure`, `Connection reset`, `Gateway error (502/503/504)`
- **Required:** yes, when [Retries](#numRetries) is greater than `0`

### Also retry non-idempotent requests (POST, PATCH) {#retryNonIdempotent}

Whether `POST` and `PATCH` requests are retried as well. They may then be executed twice.

- **Values:** on, off
- **Default:** off

### Timeout per attempt {#perTryTimeout}

The time limit for each individual attempt. When empty, an attempt may use the full route timeout.

- **Values:** [duration](../../value-types#duration)
- **Default:** none
