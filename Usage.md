**English** | [简体中文](Usage.zh-CN)

# Usage

## Connecting a profile

A profile is a named connection saved locally. It holds the endpoint, access key, secret key, bucket, region, prefix, TLS setting, and addressing style. Open the connect dialog and fill in a profile, then use the test-connection button to verify it before saving.

A connection that names no bucket opens on the account's bucket list. Opening a bucket from that list shows its objects and rewrites the path to `Buckets › bucket › folder › …`.

## Browsing

- The main view shows the bucket list, then a folder-grouped object table.
- A breadcrumb trail shows the current location at every level.
- Back, forward, and up are available as toolbar buttons and shortcuts.

| Shortcut | Action |
|---|---|
| `Alt+Left` | Back |
| `Alt+Right` | Forward |
| `Alt+Up` | Up one level (from a bucket, back to the bucket list) |

## Search and sort

- **Search** is a client-side filter over the objects already loaded.
- **Sort** by name, size, or modified time. Sorting is locale-aware and digit-aware, and folders always sort before files.
- Sorting is available in ascending or descending order.

## Pagination

Objects load 500 at a time, continuing from where the last page ended. **Load more** appends the next page instead of replacing what is shown, so a bucket with tens of thousands of objects stays responsive.

## Transfers

Uploads and downloads run through a queue with per-item progress and a cancel action for each item. Transfers go through `QNetworkAccessManager`, so the UI thread is never blocked and the window stays interactive during a transfer.

## Presigned URLs

**Copy link** generates a presigned GET URL locally, without a round trip to the server. The URL is valid for one hour. A presigned link covers a single object.

## Bucket management

Create and delete buckets from a separate manager window. Bucket names are validated on the client before the request is sent.

## Command line

The CLI can state a connection outright. Flags win over the environment variables the original app used.

| Flag | Environment | Description |
|---|---|---|
| `-e`, `--endpoint` | `ENDPOINT` | Endpoint host, e.g. `s3-cn-bj.ufileos.com` |
| `-a`, `--access-key` | `ACCESS_KEY` | Access key |
| `-s`, `--secret-key` | `SECRET_KEY` | Secret key |
| `-b`, `--bucket` | `BUCKET` | Bucket to open |
| `--prefix` | `PREFIX` | Key prefix to browse from |
| `--region` | `REGION` | Region; empty derives it from the endpoint |
| `--target` | `TARGET` | Provider profile: `generic`, `aws-s3`, `ucloud-us3`, or `minio` |
| `--ssl` | `USE_SSL` | Use https (default) |
| `--no-ssl` | `USE_SSL` | Use plain http |

`--help` and `--version` are also available.

### Worked example

```sh
s3desktop.exe --endpoint s3-cn-bj.ufileos.com \
              --access-key AK... \
              --secret-key SK... \
              --bucket my-bucket \
              --prefix logs/ \
              --target ucloud-us3
```

The flags are applied only when `--endpoint` is present; the other flags then override their environment counterparts for that run.

Next: [Installation](Installation) · [FAQ](FAQ)
