# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.2.9

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.2.9-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.2.9-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.2.9-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.2.9-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.9-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.2.9-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
0fa38f2d5b2e73c30f7ce4dde5c8bfd89eb32deedc89b4a04abe1dea39c7b151  Quanta-VPN-1.2.9-arm64-v8a.apk
6ed4e8543dd959af36e215efb3a3a4795bc37047e28638b9eba9f88dcc98d2da  Quanta-VPN-1.2.9-armeabi-v7a.apk
77e57413aa303bdfd6ccabc42a65b6b2fe32874d07533e81ec2757e7cf8f6e46  Quanta-VPN-1.2.9-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
