# Security Policy

## Supported Versions

Only the latest published release of **2026 Boone Forest Rally** on [GitHub Releases](https://github.com/Morashi/ACR-Boone-Forest-Rally-2026/releases) is actively supported:

| Version | Supported |
|---|---|
| `1.0.x` | :white_check_mark: Yes |
| `< 1.0.0` | :x: No |

---

## Release Integrity & Safe Mod Boundaries

- **No Executables or Scripts in Release Packages:** Prebuilt release archives (`Boone_Forest_Rally_2026_Part1_of_3.zip` through `Part3_of_3.zip`) contain **only** Unreal Engine 5.6 IoStore asset containers (`.pak`, `.ucas`, `.utoc`) and plain-text Markdown documentation (`README.md`, `*.CREDITS.md`). Never run any `.exe`, `.bat`, `.ps1`, or `.dll` claiming to be bundled with this stage mod.
- **No Base Game File Modifications:** All mod files install strictly under `...\Assetto Corsa Rally\acr\Content\Paks\~mods\Boone Forest Rally\`. Base game files are never modified.
- **SHA-256 Verification:** Before installing downloaded archives, verify their SHA-256 digests against `Boone_Forest_Rally_2026_v1.0.0.SHA256.txt` attached to the official GitHub Release (or against GitHub's server-computed `sha256:` asset digests shown on the release page):
  ```powershell
  Get-FileHash .\Boone_Forest_Rally_2026_Part*_of_3.zip -Algorithm SHA256
  ```

---

## Reporting a Security Issue

If you discover a security issue (for example, corrupted/tampered release mirrors, asset parsing crashes with security impact, or accidental sensitive data exposure):

1. **Do not open a public GitHub issue.**
2. Report it privately through **GitHub Private Vulnerability Reporting**:
   - <https://github.com/Morashi/ACR-Boone-Forest-Rally-2026/security/advisories/new>
3. Include steps to reproduce, affected file names or commit SHAs, and any relevant logs or SHA-256 hashes.

Reports are reviewed promptly, and a coordinated fix or advisory will be published once verified.
