# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.12

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.12-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.12-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.12-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.12-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.12-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.12-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
2e0a43f2354d9c222bc38fa3ba21ad7bb87e6b9e556420c472cfe50715a851f8  Quanta-VPN-1.2.12-arm64-v8a.apk
bdfbf26e2754d81408eeeae58924ed5bbec9a3c40a08ef4b8f0052d6d0fb6a56  Quanta-VPN-1.2.12-armeabi-v7a.apk
a10a910e7e5d663b12deee26a51fa8ee737cf30fcb68f60ec4cd42043fb44469  Quanta-VPN-1.2.12-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
