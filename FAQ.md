**English** | [简体中文](FAQ.zh-CN)

# FAQ

### Is S3 Desktop free?

Yes. It is released under the MIT license, the same license as the original Go/Fyne client it was rewritten from.

### Which providers are supported?

UCloud US3, AWS S3, MinIO, and any service that speaks the S3 API. Provider differences (hostname layout and region derivation) are described as data in `TargetProfile`, with profiles `generic`, `aws-s3`, `ucloud-us3`, and `minio`.

### Where are my credentials stored?

Connections are saved locally. On Windows, secret keys are encrypted with `CryptProtectData` (the Windows Data Protection API), so they are readable only by the user account that stored them. This differs from the original, which kept them in plaintext JSON.

`CredentialStore` is a single interface, so another platform's keychain could be substituted without changing callers — but only the DPAPI-backed store is documented today.

### Is it Windows-only or cross-platform?

Windows is the documented target. The build is verified on Windows 11 with Qt 6.9.3 (mingw_64), GCC 13.1.0, CMake 4.0.1, and Ninja, and the README's build and static-build steps are Windows/MinGW specific. No macOS or Linux build is documented.

### How do I see what went wrong with a request?

Every run writes `s3desktop.log` beside `settings.json` — on Windows at `%LOCALAPPDATA%\s3desktop\s3desktop\`. The previous run is kept as `s3desktop.log.1`.

Each request records the URL that was built, the host that was signed, the port used, and the credential store's verdict on the secret. A failure adds the HTTP status, the server's `<Code>` and request id, and the response body — for a signature problem the response body is the only place the real reason appears. Secrets are redacted to four characters and two.

Set `S3DESKTOP_LOG` to override the path, or to `off` to disable logging.

### How do I report a bug?

Open an issue at <https://github.com/nuoyax/s3desktop/issues>. Include the log excerpt — the request URL, signed host, port, and, on failure, the HTTP status and server `<Code>`/request id — since those are what distinguish a provider rejection from a signing problem.

### How do updates work?

The **Check for updates** action fetches the `VERSION` file from the repository's default branch and compares it against the version compiled into the binary. If this build is older, it offers to open the project page.

### What is the license?

MIT, as the original. See [LICENSE](https://github.com/nuoyax/s3desktop/blob/master/LICENSE).
