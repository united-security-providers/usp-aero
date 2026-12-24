---
title: "Health Check"
weight: 20
---

# Health Check

Settings that keep this backend's traffic on endpoints that are working: active health checking,
passive health checking (outlier detection) and request retries. All are optional and off by default.

## Active Health Check

### Active Health Check {#hcEnabled}

When enabled, backend endpoints are periodically checked for availability.

- **Values:** `on` or `off`
- **Default:** `off`

### Check Interval {#checkIntervalSec}

How often the check is performed.

- **Values:** a whole number of seconds, `0`–`99999`
- **Default:** none

### Request Timeout {#requestTimeoutSec}

How long to wait for a check to complete.

- **Values:** a whole number of seconds, `0`–`99999`
- **Default:** none

### Unhealthy Threshold {#unhealthyThreshold}

How many failed checks in a row mark an endpoint unhealthy.

- **Values:** a whole number of 1 or more
- **Default:** none

### Healthy Threshold {#healthyThreshold}

How many successful checks in a row mark an endpoint healthy again.

- **Values:** a whole number of 1 or more
- **Default:** none

### Select Health Check type {#type}

Chooses how availability is checked. With "TCP", availability is tested with just a simple TCP
connection check. With "HTTP", a URL and HTTP request method can be defined for a health check
request that will be sent to the backend, together with the HTTP status code expected to signal that
the backend is available (see below).

- **Values:** `TCP` or `HTTP`
- **Default:** `TCP`
- **Required:** yes

## HTTP settings

Shown when the health check type above is set to "HTTP".

### Hostname {#hostname}

The HTTP host requested during health checking. Uses the endpoint's address if not specified.

- **Values:** [IP address](../../value-types#ip-address) or [hostname](../../value-types#hostname)
- **Default:** none

### Path {#path}

The HTTP path requested during health checking.

- **Values:** text of at most 1024 characters
- **Default:** `/`
- **Required:** yes

### Method {#method}

The HTTP method used for the health check request.

- **Values:** `GET`, `HEAD` or `OPTIONS`
- **Default:** `GET`

### Expected Status code {#expectedStatusCode}

The HTTP response status considered healthy.

- **Values:** a whole number, `100`–`599`
- **Default:** `200`

## Passive Health Check

Watches the real traffic to each endpoint and temporarily removes ("ejects") an endpoint that keeps
failing, so new requests avoid it until it has had time to recover. Also known as outlier detection.
It only makes a difference for a backend with more than one endpoint.

### Passive Health Check {#phcEnabled}

When enabled, failing endpoints are ejected based on the settings below.

- **Values:** `on` or `off`
- **Default:** `off`

### Preset {#preset}

A starting point for the settings below. Choosing a preset fills in its values; changing any value
afterwards sets the preset to "Custom".

- **Values:**
  - **Default** — connection failures `2`, gateway errors `3`, ejection time `30s`, maximum ejected `50%`, panic threshold `50%`, evaluation interval `5s`
  - **HSP compatible** — connection failures `1`, ejection time `60s`, maximum ejected `100%`, panic threshold `50%`, evaluation interval `5s`
  - **Strict** — connection failures `1`, gateway errors `2`, 5xx errors `5`, ejection time `30s`, maximum ejected `50%`, panic threshold `50%`, evaluation interval `5s`
  - **Custom** — any combination of the settings below
- **Default:** `Default`

### Eject after consecutive connection failures {#consecutiveLocalOriginFailures}

How many connection failures to an endpoint in a row cause it to be ejected. A connection failure is
a connection refused, a connection timeout or a TLS handshake failure.

- **Values:** a whole number, `1`–`10`
- **Default:** `2`
- **Required:** yes

### Eject after consecutive gateway errors {#gatewayErrorsEnabled}

When enabled, an endpoint is also ejected after a number of gateway errors (the backend answers with
`502`, `503` or `504`) in a row.

- **Values:** `on` or `off`
- **Default:** `on`

### Consecutive gateway errors {#consecutiveGatewayErrors}

How many gateway errors in a row cause an ejection. Shown when the setting above is enabled.

- **Values:** a whole number, `1`–`20`
- **Default:** `3`

### Eject after consecutive 5xx errors {#fiveXxEnabled}

When enabled, an endpoint is also ejected after a number of `5xx` answers in a row. Because this
counts every server error, application errors can take otherwise healthy endpoints out of service.

- **Values:** `on` or `off`
- **Default:** `off`

### Consecutive 5xx errors {#consecutive5xxErrors}

How many `5xx` answers in a row cause an ejection. Shown when the setting above is enabled.

- **Values:** a whole number, `1`–`20`
- **Default:** `5`

### Ejection time {#baseEjectionTime}

How long an endpoint stays ejected the first time. Each further ejection of the same endpoint
multiplies this by the number of times it has been ejected, so a repeatedly failing endpoint stays
out for longer.

- **Values:** [duration](../../value-types#duration)
- **Default:** `30s`
- **Required:** yes

### Advanced settings

The settings below are in a section that is closed at first. They always apply, whether the section is
open or closed, and have sensible defaults that rarely need changing. The section cannot be closed
while one of its fields has an invalid value.

### Maximum ejected endpoints {#maxEjectionPercent}

The largest share of the backend's endpoints that may be ejected at the same time. At least one
endpoint can always be ejected, even when that exceeds this share.

- **Values:** a whole number, `1`–`100` (percent)
- **Default:** `50`
- **Required:** yes

### Eject on high failure rate {#failureRateEnabled}

When enabled, an endpoint is also ejected once its share of failed requests over an interval reaches
the threshold below. This needs at least five endpoints that each receive at least 50 requests in
the interval; with fewer, this setting has no effect.

- **Values:** `on` or `off`
- **Default:** `off`

### Failure rate threshold {#failurePercentageThreshold}

The percentage of failed requests at or above which an endpoint is ejected. Shown when the setting
above is enabled.

- **Values:** a whole number, `50`–`100` (percent)
- **Default:** `85`

### Panic threshold {#panicThreshold}

When fewer than this share of the backend's endpoints are healthy, Aero WAAP stops ejecting and sends
traffic to all endpoints, healthy or not, rather than overload the few that remain. Set to `0` to
turn this off.

- **Values:** a whole number, `0`–`100` (percent)
- **Default:** `50`
- **Required:** yes

### Evaluation interval {#interval}

How often ejected endpoints are re-evaluated and the failure rate is measured.

- **Values:** [duration](../../value-types#duration)
- **Default:** `5s`
- **Required:** yes

## Retries

Retries a failed request on another endpoint of the same backend, so a single failing endpoint does
not surface as an error to the client. A retry always goes to a different endpoint than the one that
just failed, when one is available.

### Retries {#numRetries}

How many times a request may be retried. `0` turns retries off.

- **Values:** a whole number, `0`–`5`
- **Default:** `0`
- **Required:** yes

### Retry on {#retryOn}

Which failures trigger a retry. At least one condition must be chosen while retries are enabled.

- **Values:** one or more of: **Connection failure** (connection refused, connection timeout or TLS
  handshake failure)
- **Default:** none
- **Required:** yes, while retries are enabled

### Timeout per attempt {#perTryTimeout}

The time limit for each individual attempt. An attempt that takes longer ends with a `504` and is not
retried, so choose a value above the backend's slowest normal response time. When empty, each attempt
may use the full route timeout.

- **Values:** [duration](../../value-types#duration)
- **Default:** none

## Comments {#comments}

Free-text notes about this backend's health check and resilience settings. Not used by Aero WAAP; it
is there for your own documentation.

- **Values:** text
- **Default:** none
