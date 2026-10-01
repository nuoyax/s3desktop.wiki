**English** | [简体中文](Installation.zh-CN)

# Installation

## Prerequisites

| Requirement | Version |
|---|---|
| Qt 6 | Core, Gui, Widgets, Network (and Test for the suite) |
| CMake | 3.21 or newer (the project's `cmake_minimum_required` is 3.21) |
| Compiler | A C++17 compiler |
| Generator | Ninja (as used by the documented commands) |

The build is verified with Qt 6.9.3 (mingw_64), GCC 13.1.0, CMake 4.0.1, and Ninja on Windows 11. The repository is built for Windows; only Windows is documented.

## Build

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_PREFIX_PATH=C:/Qt/6.9.3/mingw_64
cmake --build build
```

The binary lands at `build/s3desktop.exe`. On Windows it is built as a GUI subsystem executable, so it will not attach a console window.

## Static build

A static build produces a single self-contained `.exe` with no Qt DLLs beside it — nothing to install, nothing to put on `PATH`, nothing to break when a redistributable is missing.

Qt's own MinGW packages ship import libraries, not static ones: every member of their `libQt6Core.a` is named `Qt6Core_dll_*.o`, so `-static` can only resolve references, never remove the DLL dependency. A genuinely static Qt has to be built from source:

```sh
# configure.bat in a qtbase source tree
configure.bat -static -static-runtime -release -opensource -confirm-license \
              -nomake examples -nomake tests -no-dbus -no-icu -platform win32-g++
# then, with Ninja
cmake --build . --parallel
cmake --install . --prefix C:/Qt/6.9.3/mingw1310_64_static
```

Then point the project at that prefix and turn the option on:

```sh
cmake -S . -B build-static -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_PREFIX_PATH=C:/Qt/6.9.3/mingw1310_64_static \
      -DS3DESKTOP_STATIC=ON
cmake --build build-static
```

`S3DESKTOP_STATIC` is off by default and deliberately not inferred from the Qt install: a static Qt is a separate prefix, and guessing from `Qt6Core_LIBRARIES` would make the build silently change character when `CMAKE_PREFIX_PATH` moves.

A static Qt links no plugins by default. Without importing the Windows platform plugin the executable compiles and links cleanly, then dies at startup with *"no Qt platform plugin could be initialized"*. The build imports `QWindowsIntegrationPlugin`, `QModernWindowsStylePlugin`, `QSchannelBackendPlugin` (TLS), and the ICO/JPEG/GIF image formats by type; under MinGW it also passes `-static` so libgcc, libstdc++ and libwinpthread are bound in rather than left as DLLs.

Result: `s3desktop.exe` at roughly 51 MB, importing only Windows system DLLs — no `Qt6*.dll`, no `libgcc_s_seh-1.dll`, no `libstdc++-6.dll`, no `libwinpthread-1.dll`.

## Tests

```sh
ctest --test-dir build --output-on-failure
```

The test binaries link Qt dynamically, so Qt's `bin` directory has to be on `PATH` (`C:/Qt/6.9.3/mingw_64/bin`); without it they exit with `0xc0000135` before running a single case. A `-DS3DESKTOP_STATIC=ON` build has no such requirement — the suite runs with nothing but `C:\Windows\system32` on `PATH`.

Six suites, none of which need a display or a network:

| Suite | Covers |
|---|---|
| `test_sigv4` | The signer, against AWS's worked examples and test-suite vectors |
| `test_list_parser` | XML listing responses, including provider quirks and error-code mapping |
| `test_target_profile` | Hostname layout and region derivation per provider |
| `test_transfer_queue` | The transfer state machine |
| `test_object_model` | Filtering, folder grouping, sorting, and bucket mode |
| `test_object_browser` | Back/forward/up, the breadcrumb at every level, and which rows the object commands are allowed to see |

Tests are built by default (`S3DESKTOP_BUILD_TESTS` is `ON`); pass `-DS3DESKTOP_BUILD_TESTS=OFF` to skip them.

Next: [Usage](Usage) · [FAQ](FAQ)
