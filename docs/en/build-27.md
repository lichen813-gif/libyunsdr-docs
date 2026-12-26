# Building and installing libyunsdr 27.01.00.3

[简体中文](../build-27.md) · **English** | [Documentation home](../../README.md) · [Compatibility matrix](compatibility.md)

## 1. Version and packages

27.01 adds RoCEv2 UC to the 26.02.00.0 codebase through the existing multiport API in `yunsdr_api_ss.h`. It retains `pciex:`, `pcies:` and USB3 and removes legacy RIFFA `pcie:` and `sfp:`. Offline checks covered all 97 original dynamic symbols. The earlier [C guide](c-api.md) and [Python examples](python-guide.md) cover SDK 26.00.00.1. Match the guide to the version in your package.

This repository publishes documentation. Obtain the SDK and `SHA256SUMS.txt` through your authorized `v27.01.00.3` distribution channel. Extract each build into a separate directory to prevent library name collisions.

| Package | Platform and transports | Bundled Python |
| --- | --- | --- |
| `libyunsdr-27-01-00.3-windows-x64-classic.zip` | Windows x64, classic transports | CPython 3.11 x64 |
| `libyunsdr-27-01-00.3-linux-x86_64-classic.tar.gz` | Linux x86-64, classic transports | CPython 3.10 |
| `libyunsdr-27-01-00.3-linux-x86_64-rdma.tar.gz` | Linux x86-64, classic transports and RDMA | CPython 3.10 |
| `libyunsdr-27-01-00.3-src.zip` | Source, headers, matching libraries and `tools/make_iq.py` | Optional build |

27.01.00.3 retains the IO2c data path. `rate` drains TX after the last write. `multiport` allocates the full buffer and zero prefix for positive `-T`. Installation includes static dependencies and relative library paths on Linux. See [hardware validation](devices/y750s.md).

## 2. Install a prebuilt package

### 2.1 Windows x64

Run PowerShell in the download directory. Install the matching Visual C++ x64 runtime and device drivers. Keep the bundled `libusb-1.0.dll`.

```powershell
$file = "libyunsdr-27-01-00.3-windows-x64-classic.zip"
$expected = (Get-Content .\SHA256SUMS.txt | Where-Object { $_.EndsWith("  $file") }) -split '  '
if ($expected.Count -ne 2 -or (Get-FileHash $file -Algorithm SHA256).Hash -ne $expected[0]) { throw "SHA256 mismatch" }
Expand-Archive -LiteralPath $file -DestinationPath .\sdk-win
$env:PATH = "$PWD\sdk-win\bin;$env:PATH"
.\sdk-win\tests\yunsdr_ss\yunsdr_ss_rate.exe -h
```

### 2.2 Linux x86-64

This example uses the RDMA build. Change the filename and install directory for Classic. Check `lscpu` first. An AVX2-capable CPU is recommended for prebuilt packages. Check glibc and libusb compatibility. Verify that `ldd` reports no `not found` entries and resolves `libyunsdr_ss.so` from this SDK.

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

Run `"$SDK/tests/yunsdr_ss/yunsdr_ss_rate" -h` for offline help. The tools retain a nonzero exit status after printing help. Check the [mlx5 provider and GID](rdma.md) separately. Library resolution alone does not establish that verbs can enumerate the NIC.

## 3. Build from source

Use CMake 3.16 or later in the source root. `ENABLE_PCIEX`, `ENABLE_PCIES`, `ENABLE_USB3` and `ENABLE_FIRMWARE` default to ON. `ENABLE_RDMA_UC` and `YUNSDR_ENABLE_IOVA_RING` default to OFF. IOVA requires a compatible PCIES library and driver. Verify actual mappings. The classic firmware update API does not support RDMA.

### 3.1 Windows x64

The validated toolchain was VS2019 v142. Set `LIBUSB_ROOT` to the libusb 1.0.29 Windows development package. Leave RDMA disabled on Windows.

```powershell
cmake -S . -B build-win -G "Visual Studio 16 2019" -A x64 -T v142 -DENABLE_RDMA_UC=OFF -DBUILD_TESTING=ON -DENABLE_EXAMPLE=ON "-DLIBUSB_HEADER_FILE=$env:LIBUSB_ROOT/include/libusb.h" "-Dusb_LIBRARY=$env:LIBUSB_ROOT/VS2019/MS64/dll/libusb-1.0.lib" "-DCMAKE_INSTALL_PREFIX=$PWD/sdk-build-win"
cmake --build build-win --config Release --parallel
Push-Location build-win
try { ctest -C Release --output-on-failure } finally { Pop-Location }
cmake --install build-win --config Release
```

### 3.2 Linux x86-64

Ubuntu 22.04 build dependencies include `build-essential cmake pkg-config libusb-1.0-0-dev`. RDMA also requires `infiniband/verbs.h` and linkable `libibverbs.so` and `libmlx5.so` libraries. Check `libibverbs-dev` and the matching development packages. Verify that `UC_VERBS_INCLUDE`, `UC_VERBS_LIB` and `UC_MLX5_LIB` in the CMake cache come from the same stack.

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

For Classic, set `ENABLE_RDMA_UC` to `OFF` and use fresh build and installation directories. CTest runs offline without opening the device.

## 4. Linking and Python bindings

- Windows dynamic clients use `lib/yunsdr_ss.lib` and `bin/libyunsdr_ss.dll`. Static clients define `YUNSDR_STATIC` and link `libyunsdr_ss_static.lib`, the enabled dependencies `libpcies.lib`, `libfirmware.lib` and `libusb-1.0.lib`, then `setupapi.lib` and `ws2_32.lib`.
- Linux dynamic clients use `pkg-config --cflags --libs libyunsdr_ss`. For static linking, define `YUNSDR_STATIC` and replace `-lyunsdr_ss` in the output of `pkg-config --static --libs libyunsdr_ss` with the full path to `libyunsdr_ss.a`. Preserve dependency order, with `pcies` before `firmware`. System dependencies can remain dynamic.
- For Python builds, install the matching Python development files and SWIG and add `-DENABLE_PYTHON=ON -DBUILD_PYTHON=ON` at configure time. On Windows add `bin` to `PATH` and `PYTHONPATH`. On Linux add `lib` to `PYTHONPATH`. Check `python -c "import yunsdr_ss_api as y; print(y.__file__)"`. The bindings passed offline import tests. Hardware RDMA tests used C programs.

Continue with [RDMA API and examples](rdma.md) · [Performance tuning](rdma-performance.md)
