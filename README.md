# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.1

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.0.1-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.0.1-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.0.1-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.0.1-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.1-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.1-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
1cd0d9bc23d3611801a9719ea8212775b7526a51cad344337c86d88567dfb3aa  Quanta-VPN-1.0.1-arm64-v8a.apk
4b90e994212496be0d8e4f1df9912172bb5efab84c813d16d5ef8a1db5b92ba8  Quanta-VPN-1.0.1-armeabi-v7a.apk
71d6deddc7766e1764c9f6c21e1a5b3438c52f94ad1bf0c1957ff558acb051e8  Quanta-VPN-1.0.1-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-box`).
