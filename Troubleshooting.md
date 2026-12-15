# Troubleshooting

## The app does not open twice

The app runs as a single instance. A second start brings the running window to the front.

## A download stopped halfway

After closing and reopening the app, unfinished downloads resume where they left off. If the server does not support Range requests, the download starts over.

Cancelling a download deletes the partial file.

## The downloaded file looks corrupt

On the Tools page use **Compute SHA-256** and compare it with the checksum published by the vendor. If they differ, download the file again.

## The ISO could not be created

ISO creation needs `oscdimg` from the Windows ADK. Install the ADK; `oscdimg` must be in the standard ADK folder or on `PATH`. Without the ADK you can take the staging folder and build the ISO with another tool.

## Office does not appear as installed

- Press **Refresh** on the Licences page.
- If Office is not in the standard installation folders, `ospp.vbs` cannot be found. In that case the install information cannot be read; check Office in Settings > Apps.

## winget installation fails

- Check that `winget` works in PowerShell.
- The winget id in the program list may be out of date; add your own entry with **Add program**.

## The remote catalog does not update

The address on the Settings page must point to a JSON file. Check in a browser that it is reachable.

## Update check fails

- Check the internet connection and access to GitHub.
- If you use a proxy, enter it under **Settings > Download settings > Proxy**; an empty field follows the system proxy.
- To check by hand, use **Settings > Updates > Check for updates**.

## Downloads are slow

- Check the **Speed limit** under **Settings > Download settings**; set it to Unlimited if needed.
- When downloading several files, try raising **Concurrent downloads**.

## Reporting a problem

If the problem persists, open an issue on the [GitHub issue page](https://github.com/pars-sistem-yonetici/pars-ofis-araclari/issues). Mention the page, the step that failed and the version number (bottom of the sidebar).
