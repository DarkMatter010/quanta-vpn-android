# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.4

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.4-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.4-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.4-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.4-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.4-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.4-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
c947a89ea93f63019d90bda1a33c47c5026ff48547eb708f52f37bccc9fed0b8  Quanta-VPN-1.2.4-arm64-v8a.apk
15cdfd4ecc14c0598539c6903637a76dc7f7e4a9f4b621a90433165b3771cf50  Quanta-VPN-1.2.4-armeabi-v7a.apk
061d1803284bcbc7d63f398db844daba5082c8be7f57a720d893a45c42ed15d0  Quanta-VPN-1.2.4-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
