# libyunsdr 27.01.00.3 构建与安装

**简体中文** · [English](en/build-27.md) | [文档首页](../README.md) · [兼容矩阵](compatibility.md)

## 1. 版本与交付包

27.01 基于 26.02.00.0 合入 RoCEv2 UC，沿用 `yunsdr_api_ss.h` 的多通道 API。保留 `pciex:`、`pcies:` 和 USB3，移除旧 RIFFA `pcie:` 和 `sfp:`。原有 97 项动态符号通过离线检查。旧 [C 手册](c-api.md) 与 [Python 例程](python-guide.md) 的包内版本是 26.00.00.1，升级时请按实际交付包选择说明。

本仓库公开提供文档。请从获授权的 `v27.01.00.3` 交付渠道取得 SDK 及 `SHA256SUMS.txt`。三种安装包请分别解压，避免同名主库互相覆盖。

| 包名 | 平台与功能 | 随包 Python |
| --- | --- | --- |
| `libyunsdr-27-01-00.3-windows-x64-classic.zip` | Windows x64 传统接口 | CPython 3.11 x64 |
| `libyunsdr-27-01-00.3-linux-x86_64-classic.tar.gz` | Linux x86-64 传统接口 | CPython 3.10 |
| `libyunsdr-27-01-00.3-linux-x86_64-rdma.tar.gz` | Linux x86-64 传统接口及 RDMA | CPython 3.10 |
| `libyunsdr-27-01-00.3-src.zip` | 源码、头文件、配套库和 `tools/make_iq.py` | 可选构建 |

27.01.00.3 沿用 IO2c 核心收发路径。`rate` 增加末笔排空，`multiport` 修复正 `-T` 的缓冲区容量和零前缀，安装树补齐静态链接依赖和 Linux 相对库路径。详见[实板验证](devices/y750s.md)。

## 2. 安装预编译包

### 2.1 Windows x64

在下载目录使用 PowerShell。准备匹配的 Visual C++ x64 运行库和总线驱动。保留随包的 `libusb-1.0.dll`。

```powershell
$file = "libyunsdr-27-01-00.3-windows-x64-classic.zip"
$expected = (Get-Content .\SHA256SUMS.txt | Where-Object { $_.EndsWith("  $file") }) -split '  '
if ($expected.Count -ne 2 -or (Get-FileHash $file -Algorithm SHA256).Hash -ne $expected[0]) { throw "SHA256 mismatch" }
Expand-Archive -LiteralPath $file -DestinationPath .\sdk-win
$env:PATH = "$PWD\sdk-win\bin;$env:PATH"
.\sdk-win\tests\yunsdr_ss\yunsdr_ss_rate.exe -h
```

### 2.2 Linux x86-64

以下示例使用 RDMA 包。Classic 用户替换文件名和安装目录。先检查 `lscpu`，预编译版建议使用支持 AVX2 的 CPU。确认 glibc 和 libusb 兼容，`ldd` 无 `not found`，测试程序实际加载本目录的 `libyunsdr_ss.so`。

```bash
set -eu
file=libyunsdr-27-01-00.3-linux-x86_64-rdma.tar.gz
awk -v f="$file" '$2==f' SHA256SUMS.txt | sha256sum -c -
export SDK="$PWD/sdk-27.01-uc"
mkdir "$SDK"
tar -xzf "$file" -C "$SDK"
export PKG_CONFIG_PATH="$SDK/lib/pkgconfig:${PKG_CONFIG_PATH:-}"
pkg-config --modversion libyunsdr_ss
ldd "$SDK/tests/yunsdr_ss/yunsdr_ss_txrx_multiport"
ldd "$SDK/lib/libyunsdr_ss.so"
```

运行 `"$SDK/tests/yunsdr_ss/yunsdr_ss_rate" -h` 可离线检查帮助。旧版测试程序打印帮助后返回非零。RDMA 还须确认 [mlx5 provider 与 GID](rdma.md)，仅检查 `ldd` 不足以验证网卡可用。

## 3. 从源码构建

在源码根目录使用 CMake 3.16 或更高版本。默认启用 `ENABLE_PCIEX`、`ENABLE_PCIES`、`ENABLE_USB3`、`ENABLE_FIRMWARE`。`ENABLE_RDMA_UC`、`YUNSDR_ENABLE_IOVA_RING` 默认关闭。启用 IOVA 仍要核实 PCIES 库、驱动与实际映射。RDMA 不通过传统固件更新接口升级。

### 3.1 Windows x64

已验证 VS2019 v142，设置 `LIBUSB_ROOT` 指向 libusb 1.0.29 Windows 开发包。Windows 保持 RDMA 关闭。

```powershell
cmake -S . -B build-win -G "Visual Studio 16 2019" -A x64 -T v142 -DENABLE_RDMA_UC=OFF -DBUILD_TESTING=ON -DENABLE_EXAMPLE=ON "-DLIBUSB_HEADER_FILE=$env:LIBUSB_ROOT/include/libusb.h" "-Dusb_LIBRARY=$env:LIBUSB_ROOT/VS2019/MS64/dll/libusb-1.0.lib" "-DCMAKE_INSTALL_PREFIX=$PWD/sdk-build-win"
cmake --build build-win --config Release --parallel
Push-Location build-win
try { ctest -C Release --output-on-failure } finally { Pop-Location }
cmake --install build-win --config Release
```

### 3.2 Linux x86-64

Ubuntu 22.04 构建依赖包括 `build-essential cmake pkg-config libusb-1.0-0-dev`。RDMA 还需 `infiniband/verbs.h` 及可链接的 `libibverbs.so`、`libmlx5.so`，检查 `libibverbs-dev` 及配套开发包。核实 CMake 缓存的 `UC_VERBS_INCLUDE`、`UC_VERBS_LIB`、`UC_MLX5_LIB` 来源一致。

```bash
cmake -S . -B build-uc -DCMAKE_BUILD_TYPE=Release \
  -DENABLE_RDMA_UC=ON -DBUILD_TESTING=ON -DENABLE_EXAMPLE=ON \
  -DCMAKE_INSTALL_PREFIX="$PWD/sdk-build-uc"
cmake --build build-uc --parallel
(cd build-uc && ctest --output-on-failure)
cmake --install build-uc
export SDK="$PWD/sdk-build-uc"
ldd "$SDK/tests/yunsdr_ss/yunsdr_ss_rate"
```

只用传统接口时将 `ENABLE_RDMA_UC` 设为 `OFF`，换用新的构建与安装目录。CTest 为离线检查，不需要打开板卡。

## 4. 链接和 Python 绑定

- Windows 动态链接使用 `lib/yunsdr_ss.lib` 与 `bin/libyunsdr_ss.dll`。静态链接定义 `YUNSDR_STATIC`，使用 `libyunsdr_ss_static.lib` 和启用的 `libpcies.lib`、`libfirmware.lib`、`libusb-1.0.lib`，再链接 `setupapi.lib`、`ws2_32.lib`。
- Linux 动态客户端使用 `pkg-config --cflags --libs libyunsdr_ss`。静态客户端定义 `YUNSDR_STATIC`，在 `pkg-config --static --libs libyunsdr_ss` 的输出中以主库 `libyunsdr_ss.a` 的绝对路径替换 `-lyunsdr_ss`。保留依赖顺序，`pcies` 在 `firmware` 前。系统库仍可动态加载。
- 自行构建 Python 时安装匹配的 Python 开发文件和 SWIG，在配置阶段加 `-DENABLE_PYTHON=ON -DBUILD_PYTHON=ON`。Windows 将 `bin` 加入 `PATH` 和 `PYTHONPATH`，Linux 将 `lib` 加入 `PYTHONPATH`。用 `python -c "import yunsdr_ss_api as y; print(y.__file__)"` 检查导入位置。绑定离线导入已验证，RDMA 实板结果来自 C 程序。

下一步：[RDMA 接口与示例](rdma.md) · [性能调优](rdma-performance.md)
