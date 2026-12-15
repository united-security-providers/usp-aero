> For AI agents: this documentation is indexed at https://docs.united-security-providers.ch/usp-aero/llms.txt, and every page is available as markdown at its own address plus index.md.

# Use Your Own Registry

Instead of pulling from the USP container registry[^1] directly, the appliance can pull from an OCI-compliant registry inside your
network. This is the way to go when the appliance can't access the internet directly.

The simplest setup is a **remote (pull-through) repository** that proxies the USP registry with the credentials
you received from USP. It fetches every image on first use and needs no maintenance when new releases come out.
You can use an option prefix where the pull-through repository are stored.

## Configure the appliance

The registry can be configured in two places: 

1. **Bootstrapping** - in the [console menu](../reference/console), before the base OS image is downloaded:
   * [Option `E`](../reference/console#option-e): enter the registry (e.g. `artifactory.example.com`), TLS settings
     and credentials. As image name, enter the prefix and the image, e.g. `my-prefix/usp/aero/base-image`.
   * If the registry uses a certificate signed by your own CA, answer "insecure" with `y` for bootstrapping. It's not possible to upload a custom CA during bootstrapping.
   * [Option `T`](../reference/console#option-t): check that the tags are listed.
   * [Option `B`](../reference/console#option-b): bootstrap.
   * In the [first-time setup wizard](firsttimewizard) the settings are shown again and can be adjusted if needed.
     The values from the bootstrapping are reused.
2. **Operation** - under [Configuration → Container](../reference/gui/configuration/container):
   * [Hostname](../reference/gui/configuration/container#hostname) and
     [Port](../reference/gui/configuration/container#port) of your registry
   * [Image Namespace prefix](../reference/gui/configuration/container#imageNamespacePrefix)
   * [Username](../reference/gui/configuration/container#username) and
     [Password](../reference/gui/configuration/container#password) of the read-only user
   * For TLS with your own CA, upload the CA certificate under
     [Certificates](../reference/gui/configuration/certificates) and select it as
     [Trusted CA Certificate](../reference/gui/configuration/container#trustedCaCertificateId).

To check the setup, open [Components](../reference/gui/components) and click
[Reload inventory](../reference/gui/components#onFetchInventory). If it fails, see
[Troubleshooting](troubleshooting#reload-inventory-fails-with-http-504).

[^1]: USP Container registry is available at `uspregistry.azurecr.io` using https.
