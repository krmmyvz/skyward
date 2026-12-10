# Skyward Recovery for Xiaomi 15 Ultra (xuanyuan), OS4.0.0.10 EEA

This is a fork of [kirklin/skyward](https://github.com/kirklin/skyward) (v0.5.2).
**The image here was built for HyperOS OS4.0.0.10.XOAEUXM (EEA, Android 17).**
It is an unofficial build. All credit for Skyward goes to its author.

> **Warning: not verified on hardware.** Touch, data decryption and Wi-Fi are
> unconfirmed. Flash it at your own risk.

## Download

Get the image and `SHA256SUMS` from the
[releases page](https://github.com/krmmyvz/skyward/releases).

## Requirements

- Xiaomi 15 Ultra (`xuanyuan`) only
- Unlocked bootloader
- OS4.0.0.10 EEA firmware base
- A copy of your current `recovery.img`, so that you can go back

## Install

Reboot the phone to fastboot, then:

```bash
fastboot flash recovery skyward-v0.5.2-xuanyuan-OS4.0.0.10.XOAEUXM.img
```

```bash
fastboot reboot recovery
```

To go back, flash the recovery you had before:

```bash
fastboot flash recovery recovery.img
```

## Before you use it

- If data decryption fails, **do not format data**.
- **Do not use the in-app Skyward update.** It downloads the upstream release,
  whose xuanyuan image is built on the China OS3.0.314 base.
- ADB in this recovery gives root without asking for authorization.

## What changed from upstream

Only the `[stock]` section of [`devices/xuanyuan.toml`](devices/xuanyuan.toml):
the version, package URL and recovery checksum now point to OS4.0.0.10.XOAEUXM.
The image is Xiaomi's stock recovery from that package with Skyward added;
the Xiaomi parts remain the property of Xiaomi.

The upstream documentation is in [README.upstream.md](README.upstream.md).
Skyward is licensed under [GPL-3.0](LICENSE).
