# DigitalPlat Desktop Android ROM

Download the [latest release](https://github.com/DigitalPlatDev/DigitalPlat-Desktop-Android-ROM/releases/latest) to provision a new Android 17 virtual device. The archive includes the browser runtime, kernel, EROFS image, stock snapshot, DigitalPlat factory template and license notices. It is intended for DigitalPlat Desktop, not for flashing a physical phone.

The available profile uses four virtual CPUs, 2 GiB of guest RAM and a 1080 × 1920 display. Existing devices keep their own snapshots.

## Verify and stage a release

Download all three assets from the same release to an empty directory. On macOS run the following commands.

```sh
shasum -a 256 -c ARCHIVE.sha256
mkdir android
tar -xf DigitalPlat-Android-17-1080p-4core.tar -C android
(cd android && shasum -a 256 -c ../SHA256SUMS)
```

On Linux use `sha256sum` in place of `shasum -a 256`. Serve the verified directory at `/terminal-runtime/android/` on the isolated Desktop origin. Stage the complete directory before switching the active release. Keep saved user devices separate.

## Distribution

The upstream [WasmDroid release](https://github.com/Aditya1404Sal/wasmdroid/releases/tag/v0.0.1) supplies the base runtime. Review the licenses of the runtime, kernel, Android system and included apps separately before redistributing. Keep this repository private. Never upload personal device exports.
