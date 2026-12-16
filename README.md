# LabConstrictor catalog for QuPath

An extension catalog for [QuPath](https://qupath.github.io) 0.7. Add it once, and QuPath can install
the [LabConstrictor extension](https://github.com/CellMigrationLab/LabConstrictor-QuPath) and tell you
when a new version comes out. You decide when to update.

## Installing LabConstrictor

1. In QuPath, open **Extensions → Manage extensions**.
2. Click **Manage extension catalogs**.
3. Paste this URL and click **Add**:
   ```
   https://github.com/CellMigrationLab/qupath-catalog-labconstrictor
   ```
4. Close the catalog window. **LabConstrictor** now appears in the extension list. Click the install
   button next to it. The newest version is selected; you can pick an earlier one instead.
5. Restart QuPath if prompted. The extension is under **Extensions → LabConstrictor tools...**.

If you installed the extension before by dragging a `labconstrictor-qupath-*.jar` onto QuPath, remove that
jar first. **Manage extensions** lists it under the manually installed extensions. Otherwise QuPath
loads two copies.

## Updates

When a new version is in this catalog, QuPath tells you: it checks when it starts (at most every 12 hours, unless
automatic update checks are off in its preferences) and when you choose **Help → Check for updates**. Update from
**Extensions → Manage extensions**.
Every earlier version stays in the catalog, so you can go back to the exact version an analysis used.

## For maintainers

The release workflow of LabConstrictor-QuPath adds each release to `catalog.json` automatically. It
runs after the release jar has been built, smoke-tested and attached, and it checks the new catalog with
QuPath's own extension manager first. Do not add or change release entries by hand: a released version
must keep pointing at the same jar. You can edit the catalog's and the extension's description by hand.

- Only GitHub releases that are not marked as prereleases are added, and only with names QuPath can
  handle: `vMAJOR.MINOR.PATCH` or `vMAJOR.MINOR.PATCH-rcN`.
- Each release is listed for the QuPath version it was tested with and that version's patch releases
  (for example `v0.7.0` to `v0.7`).
- `.github/workflows/validate.yml` checks `catalog.json` on every change with the
  [official catalog model](https://github.com/qupath/extension-catalog-model).

How it works: ["QuPath extension catalogue" in the technical reference](https://github.com/CellMigrationLab/LabConstrictor-QuPath/blob/main/docs/REFERENCE.md#qupath-extension-catalogue).
