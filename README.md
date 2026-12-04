# GoogleTVScummVM

A lightweight ScummVM build for 32-bit Android TV / Google TV boxes (for example the Walmart onn box),
limited to the classic DOS-era LucasArts SCUMM adventures at 320x200. Sideload only.

This repo does not contain ScummVM's source. Each build downloads a pinned ScummVM release,
applies the patches in `patches/`, and builds the APK on GitHub's servers.

## Get an APK

1. Open the **Actions** tab, choose **Build APK**, and click **Run workflow**.
   (Pushing changes to `build/`, `patches/` or the workflow also starts a build.)
2. When it finishes, the APK appears under **Releases** as `gtvscumm-YYMMDDHHMM.apk`.
   Release files download without a GitHub login, so a TV app such as Downloader can fetch the link directly.
3. Sideload it on the TV, for example with `adb install -r gtvscumm-YYMMDDHHMM.apk`.

## What gets built

- ScummVM tag: `v2026.4.0` by default; change it in the run dialog.
- Target: `armeabi-v7a` (32-bit ARM).
- Engine: SCUMM only. See `build/configure-flags.txt` to add or remove features.

## Build logs

After every run the workflow force-pushes a short summary to the `build-logs` branch
(`status.txt`, `errors.txt`, `head.txt`, `tail.txt`), which makes failures easy to read without opening the Actions UI.

## Signing key

Builds are signed with a private key kept in the repository's Actions secrets (**Settings > Secrets and variables > Actions**):

| Secret | Value |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | the keystore file, base64 encoded |
| `KEYSTORE_PASSWORD` | the keystore password |
| `KEY_ALIAS` | the alias of the key in the keystore |
| `KEY_PASSWORD` | the key password |

The build stops at its first step if one is missing. Keep a backup of the keystore: an APK signed with a different key
cannot install over the previous one.

Builds made before this change used a public throwaway key. To move from one of those to a newer build, uninstall the old
app once first. Uninstalling erases its settings and any saves kept in the app's private storage, so copy those out before.

## Known limitations of the first builds

- Ogg Vorbis, MP3 and FLAC audio are built in.
- Stock ScummVM behaviour on TVs (4K rendering, mouse handling, game finding) is not fixed yet; see `patches/README.md` for the plan.
