> For AI agents: this documentation is indexed at https://docs.united-security-providers.ch/usp-aero/llms.txt, and every page is available as markdown at its own address plus index.md.

# First-time setup wizard

Once the network configuration and bootstrapping have been successfully completed, the first-time setup wizard GUI
becomes available on the configured IP address. The wizard finalizes the initial network and container registry
configuration and sets the password for the `admin` user.

Open a web browser with the given IP address in a https URL:

----
    https://<aero-ip>/
----

This will open the first-time setup wizard UI:

![First Time Setup Wizard Welcome](../assets/images-wizard/1_fts_welcome.png)

## Configure hostname

Enter the fully qualified domain name (FQDN) of this system, e.g. `aero-1.example.com`. Besides the configured IP
address in the next step, this name can be used to access the UI, and the link at the end of the wizard points to it.
Register the name in your DNS so that it resolves to the Management IP address:

![First Time Setup Wizard Hostname](../assets/images-wizard/2_fts_hostname.png)

## Configure Management Network Interface

Configure the management network interface used to access the Aero Management GUI .
Typically it is the one in the drop-down list with the same IP address as used to access the wizard and the values
should already be prefilled:

![First Time Setup Wizard Network Interface](../assets/images-wizard/3_fts_network.png)

> [!NOTICE]
> The management network interface will be the only interface where the Aero Management GUI is available from after First Time Setup.

## Configure Container Settings

Specify the container registry used to pull the container images from. It's possible to use
[your own registry](own-registry), if you have one. If you use the official USP container registry[^1] ensure that you
use your username and password provided to you.

![First Time Setup Wizard Container Registry](../assets/images-wizard/4_fts_registry.png)

## Configure Password

In this step, you have to set a password for the `admin` user.

> [!CAUTION]
> There is no default password and if you lose this password, it's not possible to recover!

You will need this password to log in to the Aero Management GUI with the user `admin` once the first-time setup has been completed.

![First Time Setup Wizard Admin Password](../assets/images-wizard/5_fts_adminpw.png)

## Review

As the final step for the first-time wizard, you are asked to review the configuration, and confirm it if everything seems correct.

![First Time Setup Wizard Review](../assets/images-wizard/6_fts_review.png)

If so, confirm the settings by clicking the "Initialize Aero" button.

The system will apply the configuration and download and start its containers. Depending on the bandwidth to the
registry this can take several minutes. In the meantime, the browser may show `404` or `no healthy upstream` - see
[Troubleshooting](troubleshooting#http-404)

Afterward, you can click the link shown, and you will see the USP Aero login page. If the link does not open, use
`https://<management-ip>/` instead. The Aero Platform is initialized and ready to be configured further.

## Next steps

1. Log in as `admin`.
2. Assign the other network interfaces - Internal and External - under
   [Configuration → Network](../reference/gui/configuration/network). Until then they are shown as disconnected.
3. Check the container registry access: open [Components](../reference/gui/components) and click
   [Reload inventory](../reference/gui/components#onFetchInventory).
4. [Install a component](../operations/components/install-a-component), e.g. WAAP.

[^1]: USP Container registry is available at `uspregistry.azurecr.io` using https.
