[English](FAQ) | **简体中文**

# 常见问题

### S3 Desktop 免费吗？

免费。采用 MIT 许可证发布，与原版 Go/Fyne 客户端一致。

### 支持哪些厂商？

UCloud US3、AWS S3、MinIO，以及任何实现了 S3 API 的服务。厂商差异（主机名组织与区域推导）以数据形式描述在 `TargetProfile` 中，配置项包括 `generic`、`aws-s3`、`ucloud-us3` 与 `minio`。

### 我的凭据存在哪里？

连接配置保存在本地。在 Windows 上，Secret Key 使用 `CryptProtectData`（Windows 数据保护 API）加密，只有保存它的用户账户能读取。这一点与原版不同——原版是明文 JSON。

`CredentialStore` 是一个单一接口，接入其它平台的密钥环无需改动调用方——但目前文档化的只有基于 DPAPI 的实现。

### 只支持 Windows 还是跨平台？

文档化的目标平台是 Windows。构建已在 Windows 11 上以 Qt 6.9.3（mingw_64）、GCC 13.1.0、CMake 4.0.1、Ninja 验证通过，README 中的构建与静态编译步骤均为 Windows/MinGW 专用。未记录 macOS 或 Linux 构建。

### 请求出错时如何排查？

每次运行都会在 `settings.json` 同目录写入 `s3desktop.log`——Windows 下为 `%LOCALAPPDATA%\s3desktop\s3desktop\`。上一次的日志保留为 `s3desktop.log.1`。

日志记录每次请求真实拼出的 URL、真实参与签名的主机、使用的端口，以及凭据存储对密钥的判断结果。失败时追加 HTTP 状态码、服务端 `<Code>` 与请求 ID，以及响应体——签名类问题只有响应体会写明真正的原因。密钥会脱敏为前四后二。

`S3DESKTOP_LOG` 可指定路径，设为 `off` 则关闭日志。

### 如何反馈问题？

在 <https://github.com/nuoyax/s3desktop/issues> 提交 issue，并附上日志摘录——请求 URL、签名主机、端口，失败时再加上 HTTP 状态码与服务端 `<Code>`/请求 ID——这些信息正是区分「服务端拒绝」与「签名出错」的关键。

### 更新是如何工作的？

**检查更新**动作会从本仓库默认分支抓取 `VERSION` 文件，与编译进程序的版本比对；若当前构建更旧，则询问是否打开项目页。

### 许可证是什么？

MIT，与原版一致。详见 [LICENSE](https://github.com/nuoyax/s3desktop/blob/master/LICENSE)。
