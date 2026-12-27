# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.1.0

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.1.0-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.1.0-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.1.0-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.1.0-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.1.0-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.1.0-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
57f252b66dbe34598d55054c142fc0a356ad5d4e4ca560f28685e941caa2232b  Quanta-VPN-1.1.0-arm64-v8a.apk
9260e634a2121fcc38adac55b146da92db8fd04558a64bbe0a8dd53f697853b1  Quanta-VPN-1.1.0-armeabi-v7a.apk
99317039daa8620e76e958c8d6ee305237537237f7fafa6834c262e38218a30d  Quanta-VPN-1.1.0-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
