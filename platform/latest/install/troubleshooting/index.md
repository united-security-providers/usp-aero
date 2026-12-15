> For AI agents: this documentation is indexed at https://docs.united-security-providers.ch/usp-aero/llms.txt, and every page is available as markdown at its own address plus index.md.

# Troubleshooting the Installation

## Bootstrapping does not start or fails {#bootstrap-fails}

The installer could not download the base OS image.

1. Check the addresses with [option `N`](../reference/console#option-n). Configure the interface with
   [option `S`](../reference/console#option-s) if it has no address or no default route.
2. Check the registry with [option `T`](../reference/console#option-t). The error output shows the HTTP status and
   the registry's response.
3. If the internet is only reachable through a proxy, configure it with [option `P`](../reference/console#option-p).
4. Bootstrap again with [option `B`](../reference/console#option-b).

See [Network requirements](requirements#network) for the connections the appliance needs.

## HTTP 404 while the system initializes {#http-404}

After bootstrapping and after "Initialize Aero" in the first-time setup wizard, the appliance downloads and starts its
containers. Until the management UI is up, the browser can show `404`. Depending on the bandwidth to the registry,
this takes several minutes. Reload the page until the wizard or the login page appears.

## "no healthy upstream" {#no-healthy-upstream}

The reverse proxy of the appliance answers with `no healthy upstream` while the management UI is not running yet,
typically for a few minutes after a reboot. Reload the page after a short while.

## The link at the end of the wizard does not open {#wizard-link}

The link uses the hostname entered in the [first-time setup wizard](firsttimewizard#configure-hostname). Your
browser can only open it if your DNS resolves that name to the Management IP address. Use the fully qualified
domain name and register it in your DNS, or open the UI by its IP address: `https://<management-ip>/`.

## Reload inventory fails with HTTP 504 {#reload-inventory-fails-with-http-504}

Clicking [Reload inventory](../reference/gui/components#onFetchInventory) or opening "Add Component" shows an error
like:

```
504 Http failure response for https://<aero-ip>/api/cm/fetch-inventory
```

The appliance could not load the component inventory from its container registry in time. Check:

* The registry is reachable through the interface with the default route, directly and without a proxy - see
  [Network requirements](requirements#proxy-server).
* [Hostname](../reference/gui/configuration/container#hostname), [Port](../reference/gui/configuration/container#port),
  [Username](../reference/gui/configuration/container#username) and
  [Password](../reference/gui/configuration/container#password) under Configuration → Container.
* The registry certificate is trusted: select the issuing CA as
  [Trusted CA Certificate](../reference/gui/configuration/container#trustedCaCertificateId).
* With your own registry: the [Image Namespace prefix](../reference/gui/configuration/container#imageNamespacePrefix)
  is set and the registry provides `usp/aero/aero-deployment-inventory` - see [Use your own registry](own-registry).
