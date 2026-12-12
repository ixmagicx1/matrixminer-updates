# Matrix Miner — OTA Updates

Official public update-distribution repository for **Matrix Miner**, created by David Kovacik.

**Status: OTA hosting setup in progress. No downloadable firmware release has been published yet.**

This repository is **public only so Matrix Miner devices can download firmware updates without accounts or passwords**. It is not the private application source-code repository.

## How updates will work

Once the OTA-enabled firmware is installed on the ESP32 and a tested release is published:

1. Each Matrix Miner checks the update manifest when Wi-Fi is ready and about every **6 hours**.
2. If a newer compatible version exists, **UPDATE AVAILABLE** appears in yellow for **4 seconds on / 1 second off**.
3. Open `http://matrixminer.local`, choose **Check for Updates**, then **Install Update**.
4. The miner shows an installation progress screen, verifies the download, and automatically reboots.
5. The phone page reconnects and refreshes.

Wi-Fi, public Bitcoin wallet address, and display preferences should remain stored in separate NVS storage through standard OTA updates.

## Release files (not yet published)

A validated release will contain:

- `latest.json` — compatible board, release version, HTTPS firmware URL, firmware byte count, SHA-256 checksum.
- `MatrixMiner-vX.Y.Z-firmware.bin` — compiled OTA firmware for the **ESP32-2432S028 / ILI9341** model.

**Do not create a fake `latest.json` or publish a test image as a real update.** The device must not flash unverified firmware. A new update must first be tested on one physical unit.

## Hosting

Target GitHub Pages feed URL (after Pages is enabled and a firmware release is published):

`https://ixmagicx1.github.io/matrixminer-updates/latest.json`

The repository owner must enable GitHub Pages in **Settings → Pages → Deploy from a branch → main → /(root)**.

## Privacy

Compiled firmware can be downloaded and reverse-engineered. Do not publish private source code, Wi-Fi passwords, seed phrases, wallet private keys, API credentials, or personal configuration backups here.

---

Matrix Miner — *WHY NOT ME?*
