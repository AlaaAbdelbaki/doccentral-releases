# DocCentral Desktop

Installers for **DocCentral Desktop**, dental-clinic management for Windows.

## Updating

From version 0.7.0 on, DocCentral updates itself: when a new version is ready, a bar at the top of the app offers it. Click **Download**, then **Restart and update**. Your data is kept. You can also look for a new version in Settings → **Check for updates**.

## Installing by hand

For a new computer, or one with a version older than 0.7.0:

1. Open the [latest release](../../releases/latest) and download `DocCentral-Setup-x.y.z.exe`.
2. Check the file before running it. In PowerShell:
   ```powershell
   Get-FileHash .\DocCentral-Setup-x.y.z.exe -Algorithm SHA256
   ```
   The result must match the SHA-256 in the release notes.
3. Run it. The installer isn't signed, so Windows shows "Windows protected your PC": choose **More info → Run anyway**.

Use the same version on every computer of the clinic.

## Help

Use **Report a problem** inside the app.
