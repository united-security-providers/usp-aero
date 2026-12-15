---
title: "OpenAPI schema"
weight: 10
---

# OpenAPI schema

Every endpoint of the management API of the Aero Platform, with its parameters, request and response
bodies, generated from the release this documentation belongs to. For the base URL, authentication,
status codes and how changes take effect, see [API usage](../).

## Generate a curl command {#curl-command}

[Endpoints](#endpoints) can prepare a request for your appliance as a `curl` command.

> [!IMPORTANT]
> The reference can't send the request to your appliance. Your browser would send it from the
> documentation site, and the appliance doesn't accept requests from other sites: the browser blocks
> it and reports "Failed to fetch". Run the `curl` command in a shell instead.

1. In [Endpoints](#endpoints), enter the address of your appliance as `baseUri`.
2. Click "Authorize" and enter a token, see [Get a token](../../../operations/api/access-the-management-api#get-a-token).
3. Open an operation, click "Try it out", fill in the parameters and click "Execute".
4. Copy the `curl` command shown under "Responses" and run it in a shell.

## Endpoints {#endpoints}

{{< api-reference >}}
