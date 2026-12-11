# Licensing and maintenance

The tools on this page **read** Office's state; they do not activate, change or remove licences.

## Licence status

The Licences page runs Office's own `ospp.vbs` read-only and shows:

- Licensed product name and channel (for example RETAIL, VOLUME)
- The last five characters of the product key (the full key is never shown)
- Notification status

If `ospp.vbs` is not found, Office is either not installed or not in the standard folders.

## KMS server connectivity test

Volume-licensed Office activates through a KMS server on port **1688**. The test checks whether that port is reachable.

- "Open" means the network side is fine; activation still depends on the server's settings.
- "Closed" means you should check the firewall or the network path.

## Office repair and update channel

The card on the Licences page repairs the installed Office in place with Microsoft's Office Deployment Tool (ODT). The Microsoft signature of the ODT package and of the `setup.exe` inside it is verified first.

- **Repair Office:** builds a configuration from the installed product id, architecture and language, then runs `setup.exe /configure`. Office files are repaired; your licences are not changed.
- **Change channel:** enabled only for Microsoft 365 subscription products. It applies Microsoft's documented `<Updates Channel="..."/>` configuration. The channel change becomes visible after a build from the new channel is installed.
- The output is shown in a log inside the card and can be stopped with **Cancel**.
- Administrator permission may be requested.

If Office does not open and repair does not help, use Microsoft's SaRA tool: https://aka.ms/SaRA-officeUninstallFromPC

## Document conversion

On the Tools page you can convert Word, Excel and PowerPoint files to PDF.

1. Pick the document with **Choose file**.
2. Pick the destination with **Output folder** (default: the download folder).
3. Press **Convert to PDF**.

This uses the Office installed on your computer. Without Office the conversion fails.

## File verification (SHA-256)

On the Tools page, pick an installer and press **Compute SHA-256**. Compare the result with the checksum published by whoever released the file; if they differ, do not use it.
