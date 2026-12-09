# Release and catalog submission

Source version: **0.1.0**. FAP/catalog version: **0.1** (major.minor).

## Initial submission

- Catalog PR: [Add I2C Screens 0.1 (GPIO) #1472](https://github.com/flipperdevices/flipper-application-catalog/pull/1472).
- Status at documentation review: open, pending moderation; not yet published.
- Submitted source: [276b579](https://github.com/rox4H/flipperzero-i2c/commit/276b5796157775bd74c294f2b376a4a23670dbc9).
- [Build and official bundler validation](https://github.com/rox4H/flipperzero-i2c/actions/runs/48332024536): successful.
- Manifest: [applications/GPIO/i2c_screens/manifest.yml](https://github.com/rox4H/flipper-application-catalog/blob/rox4H/i2c_screens_0.1.0/applications/GPIO/i2c_screens/manifest.yml).

The catalog manifest pins an immutable source commit. Documentation changes on other branches do not change the submitted bundle.

## Verification

- [x] Official SDK build and mock driver tests.
- [x] Official catalog bundler validation with --nolint.
- [x] On-device installation and testing on PCF8574 16x2 at 0x27, including 100/100 successful ACK attempts.
- [x] Six supplied PNG captures (512x256; identical decoded pixels).
- [x] Public source repository and catalog PR submitted.
- [ ] Catalog reviewer approval and publication.
- [ ] Complete remaining hardware acceptance tests, including disconnect/recovery and idle restoration.
- [ ] Hardware validation of MCP23008, ST7032, SSD1306 and SH1106 profiles (experimental).

The author's checklist and fully AI-generated disclosure are recorded in the catalog PR. Reviewer checklist items belong to the catalog maintainers.

## Future updates

1. Review the source changes, run host tests and test the actual supported hardware.
2. Increment the FAP version for a new catalog release; keep the source version and changelog consistent with it.
3. Capture real screenshots with qFlipper when the interface changes. Preserve their resolution and PNG format.
4. Commit the source, then generate a manifest pinned to the intended commit:

   ```powershell
   py -m pip install Pillow
   py tools/prepare_catalog.py
   ```

   On Linux/macOS, substitute python3 for py. The script reads committed files from HEAD and writes dist/catalog/manifest.yml.

5. Confirm the build and catalog validation jobs pass. Follow the [official validation instructions](https://github.com/flipperdevices/flipper-application-catalog/blob/main/documentation/Manifest.md#validating-manifest). From the catalog checkout, with dependencies and SDK installed:

   ```powershell
   python tools/bundle.py --nolint applications/GPIO/i2c_screens/manifest.yml bundle.zip
   ```

6. Update the manifest in a dedicated catalog fork branch, and open a PR following the [contribution guide](https://github.com/flipperdevices/flipper-application-catalog/blob/main/documentation/Contributing.md). Include accurate testing and AI usage disclosures.
7. Monitor the PR for moderation feedback. Do not claim publication until the catalog confirms it.

GitHub Releases are optional. Attach binaries and checksums from a passing build of the exact source commit if creating a release.
