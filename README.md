# StarCloud

[Download the latest release](https://github.com/CeThum/StarCloud-Releases/releases/latest) · [Website](https://starcloud.ondeep.net/) · [White paper](https://starcloud.ondeep.net/white-paper/)

StarCloud uses ONDEEP NETWORK to exchange messages between nearby devices.

## Download and install

Open the latest release and choose the file for your device under **Assets**.

| Platform | File | Installation |
| --- | --- | --- |
| Android 8.0 or later | `.apk` | Download the signed APK, verify its checksum, then install it. |
| iPhone running iOS 17 or later | `.ipa` | Download the unsigned IPA and verify its checksum. Sign it with your own Apple signing identity and a matching provisioning profile before installing it on your iPhone. |
| OpenWrt | `ondeep-openwrt-sdk-*.tar.gz` | Extract the SDK and follow `ondeep/README.md` to build it for your router’s firmware. |

For OpenWrt, choose the archive with `openwrt-sdk` in its name. GitHub’s automatic **Source code** archives contain only the documentation for this release repository.

## Verify your download

Download `SHA256SUMS.txt` from the same release as your file. Calculate the file’s SHA-256 checksum and compare it with the entry for the exact filename. **Verify the IPA before signing it**, since signing changes the checksum.

## App identifiers and updates

The Android application ID and the iOS bundle ID are both `com.ondeep.starcloud`. If your Apple signing team cannot use this bundle ID, choose a unique one available to your team in your signing tool. Keep the same team and bundle ID for future updates.

Older versions may use a different app identifier or signing identity. Check your account and offline backup first. Keep the old app installed until you confirm that you can restore your account in the new app.

**Never share your wallet recovery phrase or private keys with download sites, signing tools, or support staff.**
