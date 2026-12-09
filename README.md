# ezIMS — Releases

Downloads of **ezIMS**, standalone software for GC-IMS and GC-IMS-MS analysis.

**➜ [Latest release](https://github.com/Invari8/ezIMS_release/releases/latest)**

On a release page, download the file under **Assets**.
The entries *Source code (zip)* and *Source code (tar.gz)* are added by GitHub automatically and only contain this README — you don't need them.

Activate ezIMS with your licence key after installation. Academic, non-commercial research: Community Edition.
Product information and editions: <https://invari8.com/ezims>

## Verify the download

Each release includes `SHA256SUMS`. On Windows (PowerShell):

```powershell
Get-FileHash .\<file> -Algorithm SHA256
```

On macOS / Linux: `shasum -a 256 -c SHA256SUMS`

The hash must match the value in `SHA256SUMS`.
