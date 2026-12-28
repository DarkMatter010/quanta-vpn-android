# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.2

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.2-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.2-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.2-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.2-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.2-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.2-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
4d40ecd52f6298fc4fce5dfb37945663e5e18a3406f7cbc1d988e3445ef6e14f  Quanta-VPN-1.2.2-arm64-v8a.apk
b88b18d5eefa47111d7efb29417bb9b4ccbcf4f67a8b25bff9eedda888ee3d33  Quanta-VPN-1.2.2-armeabi-v7a.apk
8350f8716add536dbcc099a7029555aed5fccb99915ffe447308954acfbfb111  Quanta-VPN-1.2.2-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
