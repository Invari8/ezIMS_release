# ezIMS — Releases

Downloads of **ezIMS**, standalone software for GC-IMS and GC-IMS-MS analysis.

> [!WARNING]
> **Beta release candidate — not for production or commercial use.**
> The current release (ezIMS 1.0.1, release candidate 1) is a **beta release candidate** for evaluation and testing only.
> It must **not** be used in production environments or for commercial purposes. Results may be incomplete or change in later versions.
> Use it at your own risk; no warranty and no support commitment apply to beta builds.

**➜ [All releases](https://github.com/Invari8/ezIMS_release/releases)** (beta release candidates are marked *Pre-release*)

On a release page, download the file under **Assets**.
The entries *Source code (zip)* and *Source code (tar.gz)* are added by GitHub automatically and only contain this README — you don't need them.

## Licence key required

ezIMS does not run without a licence key. **To take part in the beta, request a key by e-mail to [support@invari8.com](mailto:support@invari8.com)** — please include your name, organisation and the edition you want to test (Essential, Professional or Enterprise). You will receive a trial key by e-mail.

Activate ezIMS with your licence key after installation. Academic, non-commercial research: Community Edition.
Product information and editions: <https://invari8.com/ezims>

## Verify the download

Each release includes `SHA256SUMS`. On Windows (PowerShell):

```powershell
Get-FileHash .\<file> -Algorithm SHA256
```

On macOS / Linux: `shasum -a 256 -c SHA256SUMS`

The hash must match the value in `SHA256SUMS`.
