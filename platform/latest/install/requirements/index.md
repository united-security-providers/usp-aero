> For AI agents: this documentation is indexed at https://docs.united-security-providers.ch/usp-aero/llms.txt, and every page is available as markdown at its own address plus index.md.

# Requirements

## System {#system}

The recommended minimum system requirements for running the USP Aero platform are:

* CPU: 4 cores
* Memory: 8 GB
* Disk space: 40 GB

The Aero platform supports current `x64` hardware as well as virtual machines (VMWare, VirtualBox, Hyper-V).

## Network {#network}

The installer ISO contains only a minimal system. The USP Aero base OS image and all containers of the
platform and its components are pulled from a container registry during and after the installation.
Plan the network before you boot the installer.

### Outbound connections {#outbound-connections}

| Purpose | Destination | Port | When |
|---|---|---|---|
| Base OS image, platform and component containers, component inventory | USP container registry `uspregistry.azurecr.io`, or your [own registry mirror](own-registry) | 443/tcp | Installation, first-time setup, installing and updating components, OS updates |
| Image layers of the USP container registry | `*.blob.core.windows.net` | 443/tcp | Same as above. Not needed with your own mirror. |
| Name resolution | DNS servers | 53/udp, 53/tcp | Always, unless every name is resolved through [static host entries](../reference/console#option-a) |

> [!IMPORTANT]
> The appliance has to reach the registry through the whole life cycle, not only during the installation: the list of
> installable components and every component installation or update come from it.

Further connections depend on what you configure, for example log forwarding to a remote system, backup targets,
identity providers or ACME certificate authorities.

### Which interface needs access {#which-interface-needs-access}

Outbound connections leave through the interface that holds the **default route**.

- **During installation and bootstrapping**, every connected interface tries to get an address via DHCP.
  To configure an interface manually, use [option `S`](../reference/console#option-s) of the console menu.
- **After the [first-time setup](firsttimewizard)**, only the Management interface is configured. The registry has
  to be reachable through it, directly or via a mirror.
- **Once more interfaces are assigned**, the default route is on the interface whose gateway is configured. Set a
  gateway on one interface only, or mark the others with
  [Don't use as default route](../reference/gui/configuration/network#dontUseGatewayAsDefaultRoute). Reach other
  networks with [routes](../reference/gui/configuration/network#routes).

### Interfaces shown as "disconnected" {#interfaces-shown-as-disconnected}

The first-time setup configures the Management interface only. All other network interfaces of the appliance have no
configuration and are shown as disconnected, even if the virtual or physical link is up.

Assign them a role - Internal or External - under
[Configuration → Network](../reference/gui/configuration/network). The External interface is required by the WAAP
component.

### Proxy server {#proxy-server}

The proxy configured with [option `P`](../reference/console#option-p) of the console menu is used to download the
base OS image (bootstrapping and OS updates) only.

Containers and the component inventory are pulled directly from the configured registry, without the proxy. Where
the appliance has no direct access to the internet, use your [own registry mirror](own-registry) inside your
network.
