# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.6

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.6-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.6-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.6-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.6-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.6-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.6-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
2b8f31dc4c6c98075bca81c6d3eef715caf39160589df4213d8367855d40c315  Quanta-VPN-1.2.6-arm64-v8a.apk
74f865f368bb0e3c60483e42d0e62bb23228e361c980670a7d24ec2c152ad7f8  Quanta-VPN-1.2.6-armeabi-v7a.apk
fd9a37713190f2a2033d08b35eb4a12e3562410c2afba43236919465407723f4  Quanta-VPN-1.2.6-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
