# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.0

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.0.0-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.0.0-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.0.0-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

> If upgrading from an older test build with `versionCode > 1`, uninstall it first before installing `v1.0.0` (`versionCode = 1`).

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.0.0-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.0-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.0-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
cc298f66233c189871a74cddd84f423d8f8954576898172a2370636daf989279  Quanta-VPN-1.0.0-arm64-v8a.apk
a079cadfcb74c6d7df5fcb58e6c38e557675e8aee1b218094b23fc3b1afd68bf  Quanta-VPN-1.0.0-armeabi-v7a.apk
3bb22fe84a322939ad3111372e5e12ea20ec671d638b7bace4c5ae5c2a15a4a0  Quanta-VPN-1.0.0-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-box`).
