# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.7

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.0.7-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.0.7-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.0.7-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.0.7-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.7-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.7-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
145b514e99790d54c5c7787eaea2a57eed99b64ddabc2746be9bf9beb5daf3ba  Quanta-VPN-1.0.7-arm64-v8a.apk
fa75c823a44c556ebcda10288356177abc601b1b825bb19d637237d17bd73e2a  Quanta-VPN-1.0.7-armeabi-v7a.apk
58e2553e2f0acb2b4bb554271d3e06d5811f9c44b55fdfbbf5d9e21daefd348a  Quanta-VPN-1.0.7-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-box`).
