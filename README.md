# Kubus Android releases

This F-Droid repository serves stable, developer-signed APKs from [Kubus Android Releases](https://github.com/SlopCommunistCooperative/Kubus/releases). Kubus requires Android 15 or later.

## Install and update

Open the [repository page](https://slopcommunistcooperative.github.io/Kubus-Android-Release/fdroid/repo/) and scan its QR code with F-Droid, or add this address under **Settings → Repositories**:

```text
https://slopcommunistcooperative.github.io/Kubus-Android-Release/fdroid/repo?fingerprint=41FB7D3828C9BC9BEADC9689FD9736150758FF7A153E2D170F8D7786D41DAE3D
```

Refresh F-Droid, search for **Kubus**, and install it. Future updates appear in F-Droid. If your installed copy uses a different signing key, back up local notes before uninstalling it.

If you already subscribed, replace the old repository address with this one. You do not need to reinstall the app.

## Publish a new version

1. Increment Kubus's `versionCode`, sign the new release APK with the same app key, and upload it as `kubus-vVERSION.apk` to the corresponding stable GitHub release.
2. On the machine holding the F-Droid index key, download that exact asset and verify its SHA-256 against GitHub's asset digest. Run `apksigner verify --print-certs` and check that the certificate SHA-256 matches `AllowedAPKSigningKeys` in the app's metadata file. Never import an unsigned or debug APK.
3. From this repository's checkout, copy the metadata and new APK into the local F-Droid workspace and regenerate the index with the existing index key:

   ```bash
   state="$HOME/.local/share/meowmos-fdroid"
   cp -R metadata/. "$state/index/metadata/"
   cp /path/to/kubus-vVERSION.apk "$state/index/repo/"
   (cd "$state/index" && "$state/tools/bin/fdroid" update --rename-apks)
   rsync -a --exclude=/status/ "$state/index/repo/" docs/fdroid/repo/
   ```

4. Verify the APK and version in `docs/fdroid/repo/index-v2.json`, commit the generated files under `docs/fdroid/repo/`, and push `main`. GitHub Pages serves `/docs`.

Keep a secure backup of the app signing key and, separately, the F-Droid workspace's `index/repo-key.p12` and `index/config.yml`. Never commit the signing workspace, keystore, or config. Only the exported repository files are public.
