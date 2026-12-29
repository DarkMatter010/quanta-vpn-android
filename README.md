# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.7

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.7-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.7-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.7-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.7-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.7-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.7-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
3d63a349106bfb46d21b96f7a1b69849196258365591c3cacf51968674b2a55c  Quanta-VPN-1.2.7-arm64-v8a.apk
b79318b17e1c60b04ccfd9b8fe45d5e8ed0e0e9dabda988ed57c6c713b81c2cc  Quanta-VPN-1.2.7-armeabi-v7a.apk
24efd1c79439491ab21bcf5712117cbf5d6c517723dc4e21a0ad05ed69a41d9b  Quanta-VPN-1.2.7-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
