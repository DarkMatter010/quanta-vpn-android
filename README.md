# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.0

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.0-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.0-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.0-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.0-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.0-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.0-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
b58a5d816a8f7ae0f74ca0085b409f537bd4e5585a5e68b2722d5b15b43169df  Quanta-VPN-1.2.0-arm64-v8a.apk
cf304ce1da7d7425e549d4292e33aac89161c16c1dbd5e22624a490f1b4a6dd0  Quanta-VPN-1.2.0-armeabi-v7a.apk
9f4258ec3783611bd87eccb3a32b73ec6b1c5b9950087c7e4930099b2df5b234  Quanta-VPN-1.2.0-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
