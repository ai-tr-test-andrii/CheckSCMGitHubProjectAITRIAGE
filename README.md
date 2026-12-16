# SCA npm test sample

This is a minimal npm project intended for SCA engine validation.

## Expected vulnerable dependencies

- `lodash@4.17.20` — affected by CVE-2021-23337; fixed in 4.17.21.
- `minimist@1.2.5` — affected by CVE-2021-44906; fixed in 1.2.6.

The project includes both `package.json` and `package-lock.json` so the scanner can identify exact dependency versions.

## Scan

Upload this ZIP as the source project, or scan the folder containing both npm files.
No `npm install` is required for dependency identification.

Note: actual findings depend on the SCA engine's supported file formats, configuration, and vulnerability database version.
