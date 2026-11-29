# Release notes

## 0.1.1

- Fix installed-app startup when Windows returns an extended resource path that
  DuckDB previously treated as a wildcard pattern.
- Bundle the player engine, Python runtime, aggregate statistics and dimensions
  so the app runs without the developer's project folder.
- Replace the developer-only offline Python command with desktop recovery guidance.
- Include the patch 16.23 snapshot of 118,607 ranked matches and 173 champions.
- Include whole-team damage and estimated crowd-control context in boot scoring,
  with more cautious evidence requirements for later-item recommendations.

Validation included 66 passing Python tests, the frontend production build, and
isolated bundled-engine checks using the Windows path format that caused the
startup failure. The updated installed app was confirmed to connect to League
and display the expected dataset.

## Known limitations

- A full post-game summary is planned and is not available in this version.
- Application updates and dataset updates are not automatic.
- Results can be less representative for bot games, off-role picks and sparse matchups.
- Item win rates are observational and may reflect players already being ahead.
