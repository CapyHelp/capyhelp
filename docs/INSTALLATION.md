# Installing CapyHelp

## Requirements

- Windows x64.
- The League of Legends client for champion-select integration.
- Microsoft Edge WebView2 Runtime; the installer can obtain it if needed.
- Internet access for the initial download and public artwork.

The Python engine and precomputed statistics are bundled. You do not need your
own Riot Developer API key or a separate Python installation.

## Install

1. Open this repository's Releases section.
2. Download the latest `CapyHelp-Setup-<version>.exe` asset.
3. Run it and press **Install**. You can change the folder first.
4. Press **Open CapyHelp**, then open the League client.

The version 0.7.0 download is about 26 MB. Installed application files use roughly
60 MB, excluding WebView2 and growing user caches.

The installer is not code-signed, so Windows may show a warning. You can compare
the file's SHA-256 with the one in `checksums/`:

```powershell
Get-FileHash .\CapyHelp-Setup-0.7.0.exe
```

## Update

Run the newer release's setup. It closes CapyHelp if it is open and keeps your
games, LP history and settings. Automatic application updates are not currently implemented.

## Check the connection

When the local engine is ready, the app displays its patch and match count. The
bundled 16.23 snapshot contains 118,607 matches. With League open, the app should
show that the client is connected. Coaching begins in champion select.

## Troubleshooting

If the app says **Coach engine offline**, restart it and ensure you are running
the latest installed version.

If the overlay does not show in a game, set League to Borderless or Windowed mode.

If League is not detected, make sure its client is open. Do not enter your Riot
password or an API key into CapyHelp; neither is needed.

For further help, open an issue using the instructions in [Support](../SUPPORT.md).
Do not post unreviewed logs: League client authentication details must remain private.
