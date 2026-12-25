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
328f4169237421bdb0c64755c17c6ebbd62e896b85cbfe41a8392a12d481f343  Quanta-VPN-1.0.2-arm64-v8a.apk
ec60463f44a129691d9974f3b03f9955cd2813f629c9491f61a25c3f9a4742c9  Quanta-VPN-1.0.2-armeabi-v7a.apk
2c6db4769c98475cc0a651793cd450a087f87dcd9b825037a16e945315c9e5a2  Quanta-VPN-1.0.2-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-box`).
