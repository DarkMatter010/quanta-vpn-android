# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.11

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.11-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.11-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.11-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.11-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.11-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.11-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
e1d3c738289ee1979a51242502543c2c8518f4489d72573b14fc0adc65997e32  Quanta-VPN-1.2.11-arm64-v8a.apk
795ca395780cf80e01ba31d92daf8e0b239c2388fd1675f55211bce184cd795a  Quanta-VPN-1.2.11-armeabi-v7a.apk
4b246ae5707e6634184946be38ecbd5ddb55c0a5df21c6e5b4b06ec33fa14abb  Quanta-VPN-1.2.11-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
