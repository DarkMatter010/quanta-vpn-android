# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.3

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.0.3-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.0.3-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.0.3-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.0.3-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.3-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.3-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
e7018cb5115978337590e08aeedfcc0d8d7814f2ece47e03f354d6cf65e98e73  Quanta-VPN-1.0.3-arm64-v8a.apk
7ca5d3b24020d3de2c06ea2d629b10aab77e0073964520a485fd6b81c1a1454b  Quanta-VPN-1.0.3-armeabi-v7a.apk
7362eb1975ad85ba6d4a2d9a0044da1fc54f6b971eb9f85f677deb6260452395  Quanta-VPN-1.0.3-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-box`).
