---
title: "OpenAPI schema"
weight: 10
---

# OpenAPI schema

Every endpoint of the management API of the Aero Platform, with its parameters, request and response
bodies, generated from the release this documentation belongs to. For the base URL, authentication,
status codes and how changes take effect, see [API usage](../).

## Try it out {#try-it-out}

[Endpoints](#endpoints) can prepare a request for your appliance:

1. In [Endpoints](#endpoints), enter the address of your appliance as `baseUri`.
2. Click "Authorize" and enter a token, see [Get a token](../../../operations/api/access-the-management-api#get-a-token).
3. Open an operation, click "Try it out", fill in the parameters and click "Execute".

Swagger UI then shows the request as a `curl` command, ready to run in a shell. Your browser sends the
request directly to the appliance, not through the documentation site. The appliance doesn't accept
requests from pages of other sites, so the browser blocks it and reports "Failed to fetch". Run the
`curl` command instead.

## Endpoints {#endpoints}

{{< api-reference >}}
