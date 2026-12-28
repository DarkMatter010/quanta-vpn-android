# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.1

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.1-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.1-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.1-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.1-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.1-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.1-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
f2de8faf530b189f360f761a4de827613022fb3af942634a7c2277c1aa76339c  Quanta-VPN-1.2.1-arm64-v8a.apk
71e092223a2f4d0a50573bcab9aee1e18da77a122f76aa3e788ea73200e28c75  Quanta-VPN-1.2.1-armeabi-v7a.apk
9715fe3887af55492f4f1a360f08985c628eb0e1681da7b01a3295c99c9ab048  Quanta-VPN-1.2.1-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
