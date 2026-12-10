---
title: "OpenAPI schema"
weight: 10
---

# OpenAPI schema

Every endpoint of the management API of Aero WAAP, with its parameters, request and response bodies,
generated from the release this documentation belongs to.

Aero WAAP is called with the API clients and tokens of the Aero Platform. Authentication, requests,
responses and status codes are the same, see
[API usage](../../../../../platform/latest/reference/api/) of the Aero Platform. Specific to Aero WAAP:

- Aero WAAP must be [installed](../../../../../platform/latest/operations/components/install-a-component)
  on the appliance.
- The base URL is `https://<appliance>/component/waap/api/`.
- A change is a **draft change** of the component `waap`. It takes effect only after a revision has
  been created and deployed through the API of the Aero Platform, see
  [Apply configuration changes](../../../../../platform/latest/operations/api/access-the-management-api#apply-configuration-changes).

## Try it out {#try-it-out}

[Endpoints](#endpoints) can prepare a request for your appliance:

1. In [Endpoints](#endpoints), enter the address of your appliance as `baseUri`, for example
   `https://aero.example.com`; the path `/component/waap` is added to it.
2. Click "Authorize" and enter a token, see [Get a token](../../../../../platform/latest/operations/api/access-the-management-api#get-a-token).
3. Open an operation, click "Try it out", fill in the parameters and click "Execute".

Swagger UI then shows the request as a `curl` command, ready to run in a shell. Your browser sends the
request directly to the appliance, not through the documentation site. The appliance doesn't accept
requests from pages of other sites, so the browser blocks it and reports "Failed to fetch"; run the
`curl` command instead.

## Endpoints {#endpoints}

{{< api-reference >}}
