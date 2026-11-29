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
2. Download the latest `CapyHelp_<version>_x64-setup.exe` asset.
3. Run the installer and follow its prompts.
4. Open CapyHelp from the Start menu, then open the League client.

The version 0.1.1 download is about 30 MB (28.63 MiB). Installed application files
use roughly 86 MB, excluding WebView2 and growing user caches.

## Update

Close CapyHelp, run the newer release's installer, and reopen it from the Start
menu. Automatic application updates are not currently implemented.

## Check the connection

When the local engine is ready, the app displays its patch and match count. The
bundled 16.23 snapshot contains 118,607 matches. With League open, the app should
show that the client is connected. Coaching begins in champion select.

## Troubleshooting

If the app says **Coach engine offline**, restart it and ensure you are running
the latest installed version. Version 0.1.1 fixes the startup problem present in
the initial 0.1.0 installer.

If League is not detected, make sure its client is open. Do not enter your Riot
password or an API key into CapyHelp; neither is needed.

For further help, open an issue using the instructions in [Support](../SUPPORT.md).
Do not post unreviewed logs: League client authentication details must remain private.
