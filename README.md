# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.8

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.8-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.8-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.8-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.8-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.8-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.8-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
1a7ba429cac0a33a4763923273b58521239e585930e414e7d535f2fdf05d0f16  Quanta-VPN-1.2.8-arm64-v8a.apk
e04c70a290da962d202540716f25eae1099ab15c3313ed2769e5455e1ebd8a5e  Quanta-VPN-1.2.8-armeabi-v7a.apk
9138002da9abac8f6cd24fa9bfec4c2b45eb75664d29858381042cd5081bb863  Quanta-VPN-1.2.8-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
