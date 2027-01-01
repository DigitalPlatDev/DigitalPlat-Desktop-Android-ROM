# DigitalPlat Desktop Android ROM

Download the [latest release](https://github.com/DigitalPlatDev/DigitalPlat-Desktop-Android-ROM/releases/latest) to provision a new Android 17 virtual device. The archive includes the browser runtime, kernel, EROFS image, stock snapshot, DigitalPlat factory template and license notices. It is intended for DigitalPlat Desktop, not for flashing a physical phone.

The available profile uses four virtual CPUs, 2 GiB of guest RAM and a 1080 × 1920 display. Existing devices keep their own snapshots.

## Verify and stage a release

Use the [latest Android 17 download](https://github.com/DigitalPlatDev/DigitalPlat-Desktop-Android-ROM/releases/latest/download/DigitalPlat-Android-17-1080p-4core.tar) or run these commands in an empty directory. The archive is about 1.85 GB. Allow additional space for extraction.

```sh
set -eu
base=https://github.com/DigitalPlatDev/DigitalPlat-Desktop-Android-ROM/releases/latest/download
for file in ARCHIVE.sha256 SHA256SUMS DigitalPlat-Android-17-1080p-4core.tar; do
  curl -fL --retry 3 --proto '=https' --proto-redir '=https' -o "$file" "$base/$file"
done
```

Verify both the archive and the extracted files before use. On macOS run the following commands.

```sh
shasum -a 256 -c ARCHIVE.sha256
mkdir android
tar -xf DigitalPlat-Android-17-1080p-4core.tar -C android
(cd android && shasum -a 256 -c ../SHA256SUMS)
```

On Linux use `sha256sum` in place of `shasum -a 256`. Serve the verified directory at `/terminal-runtime/android/` on the isolated Desktop origin. Stage the complete directory before switching the active release. Keep saved user devices separate.

## Distribution

The upstream [WasmDroid release](https://github.com/Aditya1404Sal/wasmdroid/releases/tag/v0.0.1) supplies the base runtime. Review the licenses of the runtime, kernel, Android system and included apps separately before redistributing. Never upload personal device exports.

### Component sources

- [unkernel and Linux kernel build sources](https://github.com/pithings/unkernel)
- [Titanium ARM64 release and source](https://github.com/jqssun/android-titanium-browser/releases/tag/v159.0.8154.112)
- [F-Droid client source](https://gitlab.com/fdroid/fdroidclient)

See `LICENSE.txt` and `licenses.md` in the archive for the runtime and third-party notices.
