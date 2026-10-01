[English](Installation) | **简体中文**

# 安装

## 依赖要求

| 要求 | 版本 |
|---|---|
| Qt 6 | Core、Gui、Widgets、Network（测试套件另需 Test） |
| CMake | 3.21 或更新（工程的 `cmake_minimum_required` 为 3.21） |
| 编译器 | 支持 C++17 的编译器 |
| 生成器 | Ninja（本文档所用命令均基于 Ninja） |

已在 Windows 11 上以 Qt 6.9.3（mingw_64）、GCC 13.1.0、CMake 4.0.1、Ninja 验证通过。本仓库面向 Windows 构建，文档仅覆盖 Windows。

## 构建

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_PREFIX_PATH=C:/Qt/6.9.3/mingw_64
cmake --build build
```

产物为 `build/s3desktop.exe`。Windows 下按 GUI 子系统编译，不会附带控制台窗口。

## 静态编译

静态编译产出单个自包含的 `.exe`，旁边不需要任何 Qt DLL——无需安装、无需配 `PATH`、也不会因为缺少运行库而启动失败。

Qt 官方 MinGW 包提供的是导入库而非静态库：其 `libQt6Core.a` 中每个成员都叫 `Qt6Core_dll_*.o`，因此 `-static` 只能解析引用，无法消除对 DLL 的依赖。真正静态的 Qt 必须从源码构建：

```sh
# 在 qtbase 源码树中执行 configure.bat
configure.bat -static -static-runtime -release -opensource -confirm-license \
              -nomake examples -nomake tests -no-dbus -no-icu -platform win32-g++
# 然后用 Ninja
cmake --build . --parallel
cmake --install . --prefix C:/Qt/6.9.3/mingw1310_64_static
```

随后让工程指向该前缀并打开开关：

```sh
cmake -S . -B build-static -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_PREFIX_PATH=C:/Qt/6.9.3/mingw1310_64_static \
      -DS3DESKTOP_STATIC=ON
cmake --build build-static
```

`S3DESKTOP_STATIC` 默认为关，且刻意不从 Qt 安装推断：静态 Qt 是另一套前缀，若从 `Qt6Core_LIBRARIES` 猜测，`CMAKE_PREFIX_PATH` 一旦改指别处，构建方式就会在无人察觉的情况下改变。

静态 Qt 默认不链接任何插件。若不导入 Windows 平台插件，程序能正常编译链接，却在启动时报 *「no Qt platform plugin could be initialized」* 而退出。构建中按类型显式导入了 `QWindowsIntegrationPlugin`、`QModernWindowsStylePlugin`、`QSchannelBackendPlugin`（TLS）以及 ICO/JPEG/GIF 图像格式；MinGW 下同时传入 `-static`，使 libgcc、libstdc++ 与 libwinpthread 一并静态绑定，而不是留作 DLL。

结果：`s3desktop.exe` 约 51 MB，仅导入 Windows 系统 DLL——没有 `Qt6*.dll`、没有 `libgcc_s_seh-1.dll`、没有 `libstdc++-6.dll`、没有 `libwinpthread-1.dll`。

## 测试

```sh
ctest --test-dir build --output-on-failure
```

测试程序动态链接 Qt，因此需要把 Qt 的 `bin` 目录加入 `PATH`（`C:/Qt/6.9.3/mingw_64/bin`）；否则会在运行任何用例之前以 `0xc0000135` 退出。以 `-DS3DESKTOP_STATIC=ON` 构建时无此要求——`PATH` 中只有 `C:\Windows\system32` 也能跑完整套件。

六个测试套件，均不需要显示器或网络：

| 套件 | 覆盖内容 |
|---|---|
| `test_sigv4` | 签名器，对照 AWS 官方示例与测试套件向量 |
| `test_list_parser` | XML 列表响应解析，含厂商差异与错误码映射 |
| `test_target_profile` | 各厂商的主机名组织与区域推导 |
| `test_transfer_queue` | 传输状态机 |
| `test_object_model` | 过滤、文件夹归组、排序，以及桶列表模式 |
| `test_object_browser` | 后退/前进/上级、各层级的面包屑，以及对象命令允许看到哪些行 |

测试默认构建（`S3DESKTOP_BUILD_TESTS` 为 `ON`）；传入 `-DS3DESKTOP_BUILD_TESTS=OFF` 可跳过。

下一步：[使用](Usage.zh-CN) · [常见问题](FAQ.zh-CN)
