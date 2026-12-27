# Quanta VPN Android — Official Releases

Official APK releases for Android (`space.quantanode.android`, Android 8.0+ / API 26+).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.9

Download from the **Releases** tab:

| File | ABI | Notes |
|---|---|---|
| `Quanta-VPN-1.0.9-arm64-v8a.apk` | `arm64-v8a` | Recommended for most modern Android phones |
| `Quanta-VPN-1.0.9-armeabi-v7a.apk` | `armeabi-v7a` | Legacy 32-bit ARM devices |
| `Quanta-VPN-1.0.9-universal.apk` | `arm64-v8a` + `armeabi-v7a` | Universal APK (both ABIs) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for all APKs |

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\Quanta-VPN-1.0.9-arm64-v8a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.9-armeabi-v7a.apk -Algorithm SHA256
Get-FileHash .\Quanta-VPN-1.0.9-universal.apk -Algorithm SHA256
```

Expected SHA-256:
```
7ec6f8ffdec8551f7249b9cd196b2641d020b3945787a315812b7f3f412dde78  Quanta-VPN-1.0.9-arm64-v8a.apk
3fa9f47764b9463b77efa6a8957cf0eb4056d6ecfadb909109ca72b31755aeb9  Quanta-VPN-1.0.9-armeabi-v7a.apk
d1db6afe5bb7953c8d811dd889123e7699c637f97d90deb6500682a3ae8aa77f  Quanta-VPN-1.0.9-universal.apk
```

Signing certificate SHA-256:
```
4ab2fbe44d4c1d05e027c2ee7d43fb0814f6fadb8dbe1117eab1450bb7d72e27
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-tun` / `gVisor`).
