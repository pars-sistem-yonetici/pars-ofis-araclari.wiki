# Office deployment

The pages in the **Microsoft Office** category build on the Office Deployment Tool (ODT). The app downloads and installs Office with Microsoft's own `setup.exe`; it does not repackage Office.

## Create a deployment

Choose the product, applications, architecture, update channel and language. The page generates a `configuration.xml` from your choices.

- **Product and applications:** Microsoft 365 Enterprise, Office 2024/2021 and similar editions; Word, Excel, PowerPoint, Outlook, OneNote, Access, Publisher, Teams.
- **Architecture:** 64-bit is recommended. Pick 32-bit only if an old add-in needs it.
- **Update channel:** Current Channel or an enterprise channel.
- **Options:** remove previous Office versions, shared computer activation, turn off automatic updates.

### Importing and exporting XML

- **Export** saves the configuration as an `.xml` file.
- **Import** loads a file you saved earlier and fills in the choices.

### Profiles

Save a configuration you use often as a profile and load it again from the list.

## Downloading and installing

- **Add to download queue:** ODT downloads the installation files. This takes several GB and a while; the download can be paused and resumed.
- **Install:** the downloaded files are installed with `configuration.xml`.

## Creating an ISO

The **ISO download** page downloads the installation files for the chosen Office version and builds an ISO image.

- ISO creation needs `oscdimg` from the Windows ADK (Assessment and Deployment Kit). Without the ADK the app skips the ISO step and leaves the staging folder.
- The **ISO staging folder** button opens the folder with `configuration.xml` and the installation files; you can also build the ISO with any tool you like.

## Installed Office version

The Licences page reads the installed Office components and the ClickToRun update channel from the Windows registry. This information is read-only.

> Microsoft 365 is a subscription product. This app only makes the installation package flow easier; your licence is managed from your Microsoft account.
