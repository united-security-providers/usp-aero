---
title: "Backends"
weight: 10
---

# Backends

This screen offers management of WAF target backend servers. A backend server is a web server
providing a web application over HTTP(s) or WebSocket. Backend servers can be assigned to
[routes](../vhosts/routes/routes).

A backend server consists of a name, a list of endpoints and SSL/TLS settings for encryption of data
which is transported between the Aero WAAP and the backend server. Having multiple endpoints defined
will activate load-balancing between them.

## List of backends

### Name {#name-column}

The backend's name.

- **Values:** text

### Address {#address-column}

The backend's endpoint address(es).

- **Values:** text

### TLS {#tls}

Whether a TLS connection to the backend is configured on the backend's [TLS tab](tls).

### Actions {#actions}

Open a backend's details ("Edit" or, in read-only mode, "Details"), or delete it. Deleting a backend
is not possible while it is still referenced by a route.

### Add Backend {#addBackendButton}

Creates a new backend.

## Tab "Settings"

### Name {#name}

The name is a label for the backend, just visible in the configuration.

- **Values:** text of at most 253 characters, written as one or more dot-separated labels of letters,
  digits, spaces and hyphens
- **Required:** yes

### Backend Endpoints {#backendEndpoints}

A backend endpoint consists of an IP address and port, as well as an optional host header value.
IPv4 and IPv6 are supported (given matching network interface configuration). More than one endpoint
can be added by clicking the "+" icon, up to 256, and at least one is required.
The endpoints of one backend are either all IP addresses or all hostnames.
If multiple endpoints are configured for the backend, various types of load-balancing can be enabled for them (see below).
can be added by clicking the "+" icon, up to 256. The [Load Balancer](#loadBalancer) and
[Backend Stickiness](#stickinessEnabled) settings are only shown when the backend has more than one
endpoint.

A backend with a single endpoint has no load balancer and no stickiness settings. When endpoints are
removed until one is left, saving removes these settings. If a Load Balancer other than
`Least Request` was chosen or Backend Stickiness was on, the dialog "Remove Load Balancing Settings"
asks for confirmation first.

### Address {#address}

The backend endpoint's IP address or hostname. IPv6 addresses are only accepted when IPv6 support
is enabled.

- **Values:** [IP address](../../value-types#ip-address) or [hostname](../../value-types#hostname)
- **Required:** yes

### Port {#port}

The backend endpoint's port.

- **Values:** [port](../../value-types#port)
- **Required:** yes

### Host Header {#hostHeader}

The value sent as the `Host` header to this backend endpoint with every request.

- **Values:** a lowercase hostname of at most 253 characters, optionally starting with `*.` for a
  wildcard
- **Default:** none

### Load Balancer {#loadBalancer}

How requests are distributed across the backend's endpoints. The field is only shown when the
backend has more than one [endpoint](#backendEndpoints). There are several different types of
load-balancing available.

- **Least Request** - Two healthy endpoints are picked at random. The request goes to the one with
  fewer active requests.
- **Random** - Requests are distributed to the endpoints in a random fashion.
- **Round Robin** - Each new request is forwarded to another endpoint until each endpoint was used,
  then it starts again with the first one.
- **Consistent Hash**

- **Values:** `Least Request`, `Random`, `Round Robin` or `Consistent Hash`
- **Default:** `Least Request`

### Backend Stickiness {#stickinessEnabled}

The switch is only shown when the backend has more than one [endpoint](#backendEndpoints).

If enabled, requests from one client keep going to the same backend endpoint. Aero WAAP adds a
cookie to the response holding the endpoint that served the client, with the path `/`. While a
request carries that cookie, it goes to that endpoint instead of the one the
[Load Balancer](#loadBalancer) would pick. If that endpoint is no longer configured or not healthy, the
Load Balancer picks another one and the cookie is replaced.

Stickiness is set up separately for every route that uses the backend. See
[Keep a client on one backend endpoint](../../../application-integration/backend-stickiness) for when
to use it.

- **Values:** `on` or `off`
- **Default:** `off`

### Cookie Name {#cookieName}

The name of the stickiness cookie. If left empty, a name is generated for each route that uses the
backend, so each route keeps its own stickiness. If set, every route that uses the backend uses the
same cookie.

- **Values:** letters, digits and the characters `` !#$%&'*+.^_`|~- ``, at most 128 characters
- **Default:** none, a name is generated

### Session Timeout {#absoluteTimeout}

How long the cookie is kept by the browser when the lifetime is `Permanent`. With `Session`, this
value has no effect.

- **Values:** [duration](../../value-types#duration)
- **Default:** none
- **Required:** yes, when the lifetime is `Permanent`

### Session / Permanent {#lifetimeType}

The lifetime of the cookie.

- **Session** - the cookie has no expiry and is discarded when the browser is closed.
- **Permanent** - the cookie expires after the [Session Timeout](#absoluteTimeout),
  also survives browser restarts.

- **Values:** `Session` or `Permanent`
- **Default:** `Session`

### Used in {#used-in}

Shows the virtual hosts and routes that reference this backend.

## Comments {#comments}

Free text about the backend's settings. It is only shown in the configuration.

- **Values:** text
- **Default:** none
