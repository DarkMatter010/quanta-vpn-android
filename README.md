# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.3

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.3-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.3-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.3-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.3-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.3-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.3-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
12a4a0dcc2087b5b6a053ad2942d61bf8573f164af07ff05fe11f634c41a569d  Quanta-VPN-1.2.3-arm64-v8a.apk
9421a55063d800a5880e9ca762ca49b416c770cf8a8150de836c5a49cc090449  Quanta-VPN-1.2.3-armeabi-v7a.apk
2b55cedc166cbff743d6c5ea220043c6c283f87858377741e95d76f1fcfb4cf6  Quanta-VPN-1.2.3-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
