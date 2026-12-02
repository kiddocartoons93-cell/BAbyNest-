# Baby Nest release signing setup

This project is prepared for a new permanent release signing identity. It is version 1.3.26 (versionCode 58).

## Important migration warning

This is a NEW signing key. It cannot update an already-installed copy signed by a different key. Do not uninstall the existing app until its in-app backup has been exported and verified. Because the original signing key was not found, installing this build over the existing app will likely be rejected. A clean install may be required, followed by restoring the verified backup and confirming Firebase sync.

## Configure GitHub Actions secrets

In GitHub repository: Settings -> Secrets and variables -> Actions -> New repository secret, add:

- `BABYNEST_KEYSTORE_BASE64`: Base64 encoding of the supplied `BabyNest-release.jks` file.
- `BABYNEST_KEYSTORE_PASSWORD`: the keystore password supplied separately.
- `BABYNEST_KEY_PASSWORD`: same as the keystore password for this generated key.
- `BABYNEST_KEY_ALIAS`: `babynest-release`.

On a computer, create the base64 value with:

```bash
base64 -w 0 BabyNest-release.jks
```

On Android, use a trusted file-to-Base64 utility if necessary. Never paste the keystore or passwords into source code, issues, chat, or commit history.

Then run the GitHub Actions workflow. It builds `assembleRelease`, verifies the APK signature, and uploads `BabyNest-signed-release-v1.3.26`.

## Key custody

Keep at least two encrypted offline copies of `BabyNest-release.jks` and its passwords. Anyone with the keystore and password can publish APKs as Baby Nest. Losing this new key will prevent future in-place updates signed with it.
