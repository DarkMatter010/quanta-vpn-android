# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.2

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.0.2-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.0.2-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.0.2-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.0.2-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.2-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.2-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
f0883c6564ec061ee5c99203bdc1d2bb8e2aa88a16657a7c8d6517e6c8df709f  Quanta-VPN-1.0.2-arm64-v8a.apk
2c897873eafef61e37a81942c539ce08fb89b038a790280d23a938f917528160  Quanta-VPN-1.0.2-armeabi-v7a.apk
fe7d8890a1f7c498d6bafaf18bc6fc1a16476c8f709a95dfe1871e76576d3e4f  Quanta-VPN-1.0.2-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-box`).
