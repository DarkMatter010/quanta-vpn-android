# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.6

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.0.6-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.0.6-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.0.6-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.0.6-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.6-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.6-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
4f43c4f2ff0b75b9b558b8cd056dab4f023cb8a4b893faccb3a3ff9510442e8e  Quanta-VPN-1.0.6-arm64-v8a.apk
751d86fb5ffbbf540335409f1611468c16b073bd2ba104f3705ad61674936429  Quanta-VPN-1.0.6-armeabi-v7a.apk
44c45a5197f32689bdc61257920a21157985aef7d8451d047aa7da9b11187998  Quanta-VPN-1.0.6-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-box`).
