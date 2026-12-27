# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.8

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.0.8-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.0.8-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.0.8-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.0.8-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.8-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.8-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
0d684e19ba402b08e04204179b62a6f3c4d94a7eeaa842fea81f59fd61d58f63  Quanta-VPN-1.0.8-arm64-v8a.apk
c7e9d96f356e4f929a2396c19ef5513ce83f79492b3fb69eee75083fc7b0a69d  Quanta-VPN-1.0.8-armeabi-v7a.apk
828be36559120af6d4d0cb9b5395e0b27a5f51a76742252d2b06a2ce13db1380  Quanta-VPN-1.0.8-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
