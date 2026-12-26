# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.5

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.0.5-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.0.5-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.0.5-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.0.5-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.5-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.5-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
e714e3233f05f8f88c5a1930357f0649f5b1d5f2e7f0d003cd47ec65ed208ba4  Quanta-VPN-1.0.5-arm64-v8a.apk
9eb30a783ab0cf4df7ca14e7b6e13d546105dfdcf82469b1c8def9b987ee4a60  Quanta-VPN-1.0.5-armeabi-v7a.apk
7ca9310108468fd480964c8360b1821116caa97c1f048ef7429d3794f3d0c940  Quanta-VPN-1.0.5-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-box`).
