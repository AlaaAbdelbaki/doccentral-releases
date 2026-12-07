# DocCentral Desktop — releases

Installers for **DocCentral Desktop**, dental-clinic management for Windows. The app downloads its updates from here.

This repository holds releases only. The source code is private.

## Installing

1. Open the [latest release](../../releases/latest) and download `DocCentral-Setup-x.y.z.exe`.
2. Check the file before running it. In PowerShell:
   ```powershell
   Get-FileHash .\DocCentral-Setup-x.y.z.exe -Algorithm SHA256
   ```
   The result must match the SHA-256 in the release notes.
3. Run it. The installer isn't signed, so Windows shows "Windows protected your PC": choose **More info → Run anyway**.

Install the same version on every PC of the clinic. Each release says which cloud steps come first.

## Support

Use **Report a problem** inside the app.
