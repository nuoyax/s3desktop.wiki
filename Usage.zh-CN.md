[English](Usage) | **简体中文**

# 使用

## 连接配置

一份配置就是一个本地保存的命名连接，包含 endpoint、Access Key、Secret Key、桶、区域、前缀、TLS 设置与寻址方式。打开连接对话框填入配置，可用「测试连接」在保存前验证。

连接未填写桶时，根目录直接展示该账号的桶列表。从该列表打开某个桶后，会显示其对象，并将路径改写为 `Buckets › 桶 › 目录 › …`。

## 浏览

- 主视图先显示桶列表，再显示按文件夹归组的对象表。
- 面包屑显示当前所在层级，覆盖每一个层级。
- 后退、前进、上级均有工具栏按钮与快捷键。

| 快捷键 | 动作 |
|---|---|
| `Alt+←` | 后退 |
| `Alt+→` | 前进 |
| `Alt+↑` | 上级（在桶中则退回桶列表） |

## 搜索与排序

- **搜索**是对已加载对象的客户端过滤。
- **排序**可按名称、大小或修改时间。排序遵循区域设置并识别数字，文件夹始终排在文件之前。
- 排序支持升序与降序。

## 分页

每次加载 500 个对象，从上一页结束处继续。「加载更多」追加下一页，而非替换当前内容，因此数万对象的桶依然流畅。

## 传输

上传与下载走同一队列，逐项显示进度，每项均可取消。传输通过 `QNetworkAccessManager` 进行，UI 线程永不阻塞，传输期间窗口保持可交互。

## 预签名链接

**复制链接**会在本地生成一个预签名 GET 链接，无需向服务端发起往返请求。该链接一小时有效。一个预签名链接对应单个对象。

## 桶管理

在独立窗口创建与删除桶。桶名称会在请求发出前于客户端完成校验。

## 命令行

命令行可直接声明一次连接。命令行参数的优先级高于原版使用的环境变量。

| 参数 | 环境变量 | 说明 |
|---|---|---|
| `-e`、`--endpoint` | `ENDPOINT` | Endpoint 主机，例如 `s3-cn-bj.ufileos.com` |
| `-a`、`--access-key` | `ACCESS_KEY` | Access Key |
| `-s`、`--secret-key` | `SECRET_KEY` | Secret Key |
| `-b`、`--bucket` | `BUCKET` | 要打开的桶 |
| `--prefix` | `PREFIX` | 起始浏览的 Key 前缀 |
| `--region` | `REGION` | 区域；留空则从 endpoint 推导 |
| `--target` | `TARGET` | 厂商配置：`generic`、`aws-s3`、`ucloud-us3` 或 `minio` |
| `--ssl` | `USE_SSL` | 使用 https（默认） |
| `--no-ssl` | `USE_SSL` | 使用明文 http |

此外还提供 `--help` 与 `--version`。

### 调用示例

```sh
s3desktop.exe --endpoint s3-cn-bj.ufileos.com \
              --access-key AK... \
              --secret-key SK... \
              --bucket my-bucket \
              --prefix logs/ \
              --target ucloud-us3
```

仅当传入 `--endpoint` 时这些参数才会生效；其余参数在该次运行中覆盖对应的环境变量。

下一步：[安装](Installation.zh-CN) · [常见问题](FAQ.zh-CN)
