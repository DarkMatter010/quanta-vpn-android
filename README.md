# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.10

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.10-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.10-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.10-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.10-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.10-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.10-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
c827daf57d0fa50e4e72df7ae66d243f00464b8dd1e22ecb15c3de226cacd6ba  Quanta-VPN-1.2.10-arm64-v8a.apk
c29728ca7b1552da93b402bb5acc1c04006a41906589f63cc0e4e02478ce8b6a  Quanta-VPN-1.2.10-armeabi-v7a.apk
383dcd677d53c87c41b026d6269e15617b6cb513ccbca3d3fc893b88f2b684fc  Quanta-VPN-1.2.10-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
