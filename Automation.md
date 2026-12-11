# Automation

The `--install-profile` option runs the app without opening the interface. Use it from RMM tools, PowerShell scripts or scheduled tasks:

```powershell
ParsOfisAraclari.exe --install-profile C:\config\install.json
```

Exit code **0** means every step succeeded, **1** means at least one failed. The log is written as UTF-8 to `<profile>.log` by default, so you can debug even without a console.

## Profile format

Use JSON or INI (`key = value`).

```json
{
  "download": ["Notepad++"],
  "winget": ["Microsoft.PowerToys", "7zip.7zip"],
  "office_xml": "C:\\config\\configuration.xml",
  "dry_run": false,
  "continue_on_error": false,
  "log": "C:\\logs\\install.log"
}
```

```ini
download = Notepad++
winget = Microsoft.PowerToys, 7zip.7zip
office_xml = configuration.xml
dry_run = false
continue_on_error = true
```

| Key | Meaning |
|---|---|
| `download` | Catalog program ids or names (comma separated) |
| `winget` | winget package ids; installed silently |
| `office_xml` | Path to an Office `configuration.xml`; downloaded and installed with ODT |
| `dry_run` | When `true`, nothing runs and only the commands are logged |
| `continue_on_error` | When `true`, keep going after a failed step |
| `log` | Log file path |

## Steps

1. `download` entries are resolved in the catalog and those with a direct download link are downloaded. Files are saved to `Downloads\Pars Ofis Araçları`.
2. `winget` entries are installed with `winget install --id <id> -e --silent`.
3. If `office_xml` is given, the Office Deployment Tool is downloaded and the configuration is applied with `/download` and `/configure`.

## Tips

- Start with `dry_run = true`: the log shows the generated commands and the resolved program names.
- Package verification: the app checks the Microsoft signature of the ODT package and `setup.exe`. App updates are verified against the SHA-256 digest published by GitHub.
- Works in the portable build too; settings stay in the Windows user profile.
