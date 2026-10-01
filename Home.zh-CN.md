[English](Home) | **简体中文**

# S3 Desktop

S3 Desktop 是一款快速的原生 Qt 6 桌面客户端，用于访问 S3 及 S3 兼容对象存储。它是早期一个 MIT 许可的 Go/Fyne 版客户端的 Qt 重写版：原版 Go 代码没有一行被移植过来。签名、传输、配置与界面均基于 Qt 6 和自行实现的 SigV4 签名器从零重写。

![S3 Desktop 浏览桶](https://raw.githubusercontent.com/nuoyax/s3desktop/master/assets/screenshot.png)

## 文档

| 页面 | 内容 |
|---|---|
| [安装](Installation.zh-CN) | 依赖要求、CMake 构建、静态编译，以及如何运行测试套件 |
| [使用](Usage.zh-CN) | 连接配置、浏览、搜索与排序、分页、传输、预签名链接、桶管理以及命令行 |
| [常见问题](FAQ.zh-CN) | 许可证、支持的厂商、凭据存储、平台支持与问题反馈 |

## 主要功能

- **连接管理** — 本地保存的命名配置（endpoint、Access Key、Secret Key、桶、区域、前缀、TLS、寻址方式），对话框内置「测试连接」。
- **浏览** — 先列桶，再显示按文件夹归组的对象表；面包屑导航，支持后退/前进/上级（`Alt+←` / `Alt+→` / `Alt+↑`）。
- **桶根目录** — 连接未填写桶时，根目录直接展示该账号的桶列表，它是独立的一层，有自己的面包屑。打开某个桶后路径变为 `Buckets › 桶 › 目录 › …`；点击面包屑或按 `Alt+↑` 可退回桶列表。
- **搜索与排序** — 对已加载对象做客户端过滤；按名称、大小或修改时间排序，遵循区域设置并识别数字。文件夹始终排在文件之前。
- **分页** — 每次加载 500 个对象；「加载更多」为追加而非替换，因此 5 万对象的桶依然流畅。
- **详情** — 显示选中对象的 Key、大小、修改时间、ETag 与存储类型。
- **传输** — 上传/下载队列，逐项显示进度并可取消；走 `QNetworkAccessManager`，UI 线程永不阻塞。
- **分享** — 本地生成一小时有效的预签名 GET 链接，无需往返请求。
- **桶管理** — 在独立窗口创建与删除桶，附带客户端名称校验。
- **命令行** — `--endpoint`、`--access-key`、`--secret-key`、`--bucket`、`--prefix`、`--region`、`--target`、`--ssl` / `--no-ssl`，均回落到原版使用的环境变量。

## 支持的厂商

| 厂商 | 说明 |
|---|---|
| UCloud US3 | 主机名形如 `s3-<region>.ufileos.com` |
| AWS S3 | 标准的 AWS 寻址与区域处理 |
| MinIO | 主机加端口，例如 `minio.local:9000` |
| 通用 S3 | 任何 S3 兼容端点，支持 path-style 寻址 |

厂商差异以数据形式描述（`TargetProfile`），而非在传输层到处散布 `if provider ==` 分支，因此传输层保持厂商无关。

## 技术栈

| | |
|---|---|
| 语言 | C++17 |
| 框架 | Qt 6（Core、Gui、Widgets、Network，测试套件另需 Test） |
| 构建系统 | CMake 3.21+ |
| 签名 | 自行实现的 SigV4（`QCryptographicHash` / `QMessageAuthenticationCode`），以 AWS 官方测试向量验证 |

## 相关链接

- 仓库：<https://github.com/nuoyax/s3desktop>
- 问题反馈：<https://github.com/nuoyax/s3desktop/issues>

## 许可证

MIT，与原版一致。详见 [LICENSE](https://github.com/nuoyax/s3desktop/blob/master/LICENSE)。
