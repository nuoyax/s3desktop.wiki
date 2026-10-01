**English** | [简体中文](Home.zh-CN)

# S3 Desktop

S3 Desktop is a fast, native Qt 6 desktop client for S3 and S3-compatible object storage. It is a from-scratch Qt rewrite of an earlier MIT-licensed Go/Fyne client: no line of the original Go code was ported. Signing, transport, configuration, and the UI were reimplemented on top of Qt 6 and a hand-written SigV4 signer.

![S3 Desktop browsing a bucket](https://raw.githubusercontent.com/nuoyax/s3desktop/master/assets/screenshot.png)

## Documentation

| Page | Covers |
|---|---|
| [Installation](Installation) | Prerequisites, CMake build, the static build, and running the test suite |
| [Usage](Usage) | Connecting, browsing, search and sort, pagination, transfers, presigned URLs, bucket management, and the CLI |
| [FAQ](FAQ) | Licensing, supported providers, credential storage, platform, and bug reports |

## Key capabilities

- **Connections** — named profiles saved locally (endpoint, access key, secret key, bucket, region, prefix, TLS, addressing style), with a test-connection button in the dialog.
- **Browse** — bucket list, then a folder-grouped object table with breadcrumb navigation and back/forward/up history (`Alt+Left` / `Alt+Right` / `Alt+Up`).
- **Bucket root** — a connection that names no bucket opens on the account's bucket list, which is its own level with its own breadcrumb. Open a bucket and the path becomes `Buckets › bucket › folder › …`; the crumb and `Alt+Up` go back up to the list.
- **Search & sort** — client-side filter over loaded objects; locale-aware, digit-aware sorting by name, size, or modified time. Folders always sort before files.
- **Pagination** — objects load 500 at a time; **Load more** appends instead of replacing, so a 50 000-object bucket stays responsive.
- **Details** — key, size, modified time, ETag, and storage class for the selected row.
- **Transfers** — upload and download queue with per-item progress and cancel, run through `QNetworkAccessManager` so the UI thread is never blocked.
- **Sharing** — presigned GET URLs, valid for one hour, generated locally without a round trip.
- **Buckets** — create and delete buckets from a separate manager window, with client-side name validation.
- **CLI** — `--endpoint`, `--access-key`, `--secret-key`, `--bucket`, `--prefix`, `--region`, `--target`, `--ssl` / `--no-ssl`, each falling back to the environment variables the original used.

## Supported providers

| Provider | Notes |
|---|---|
| UCloud US3 | Hosts such as `s3-<region>.ufileos.com` |
| AWS S3 | Standard AWS addressing and region handling |
| MinIO | Host and port, e.g. `minio.local:9000` |
| Generic S3 | Any S3-compatible endpoint, including path-style addressing |

Provider differences are described as data (`TargetProfile`) rather than scattered `if provider ==` branches, so the transport layer stays provider-agnostic.

## Tech stack

| | |
|---|---|
| Language | C++17 |
| Framework | Qt 6 (Core, Gui, Widgets, Network; Test for the suite) |
| Build system | CMake 3.21+ |
| Signing | Hand-written SigV4 (`QCryptographicHash` / `QMessageAuthenticationCode`), verified against AWS test vectors |

## Links

- Repository: <https://github.com/nuoyax/s3desktop>
- Issues: <https://github.com/nuoyax/s3desktop/issues>

## License

MIT, as the original project. See [LICENSE](https://github.com/nuoyax/s3desktop/blob/master/LICENSE).
