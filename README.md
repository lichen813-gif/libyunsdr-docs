# libyunsdr SDK Documentation / 二次开发文档

Build the C library and Python bindings, run I/Q streaming examples and check device compatibility on Windows and Linux.

在 Windows 和 Linux 上构建 C 库与 Python 绑定，运行 I/Q 收发例程并核对设备兼容性。

## 27.01.00.3 · RDMA / RoCEv2 UC

**Current release / 当前正式版** · Windows x64 Classic · Linux x86-64 Classic / RDMA

Linux x86-64 adds RDMA to the existing multiport API. Start with the build guide, check the mlx5 provider, then select TAP1 for digital loopback. The default TAP mode uses the RF path.

Linux x86-64 可通过原有 multiport API 使用 RDMA。先核对构建选项和 mlx5 驱动，再选择 TAP1 数字回环。默认模式连接真实射频。

| 简体中文 | English |
| --- | --- |
| [27.01 版本变化与构建安装](docs/build-27.md) | [27.01 changes, build and installation](docs/en/build-27.md) |
| [RDMA 接口、mlx5 配置与收发示例](docs/rdma.md) | [RDMA API, mlx5 setup and streaming examples](docs/en/rdma.md) |
| [Linux 线程绑核与性能排查](docs/rdma-performance.md) | [Linux CPU affinity and performance tuning](docs/en/rdma-performance.md) |
| [Y750S 数字回环与验证结果](docs/devices/y750s.md) | [Y750S digital loopback and validation](docs/en/devices/y750s.md) |

## 26.00.00.1 · Developer guides / 开发指南

**SDK package / 交付包** `libyunsdr-26-01-00.1.zip`  ·  **SDK version / 包内版本** `26.00.00.1`

| 简体中文 | English |
| --- | --- |
| [通用 C API 使用说明](docs/c-api.md) | [C API Developer Guide](docs/en/c-api.md) |
| [Windows 构建与安装](docs/c-api.md#231-windows-x64) | [Build and install on Windows](docs/en/c-api.md#231-windows-x64) |
| [Linux 构建与安装](docs/c-api.md#232-linux-x86-64-与-aarch64) | [Build and install on Linux](docs/en/c-api.md#232-linux-x86-64-and-aarch64) |
| [基础测试命令](docs/c-api.md#31-从哪里运行) | [Basic test commands](docs/en/c-api.md#basic-test-commands) |
| [Python 开发指南](docs/python-guide.md) | [Python Development Guide](docs/en/python-guide.md) |
| [FM 音频与视频传输实验](docs/c-api.md#34-fm-音频接收与视频传输实验) | [FM audio reception and video transmission](docs/en/c-api.md#fm-video) |
| [C API 函数参考](docs/c-api.md#4-函数参考) | [C API reference](docs/en/c-api.md#4-api-reference) |
| [I/Q 格式与数据流](docs/c-api.md#6-iq-格式与数据流) | [I/Q format and data flow](docs/en/c-api.md#6-iq-format-and-data-flow) |

## Device integration / 设备接入

| 简体中文 | English |
| --- | --- |
| [兼容矩阵](docs/compatibility.md) | [Compatibility matrix](docs/en/compatibility.md) |
| [Y750S · 27.01 RDMA](docs/devices/y750s.md) | [Y750S · 27.01 RDMA](docs/en/devices/y750s.md) |
| [IQX8400 Rev1.1 接入](docs/devices/iqx8400.md) | [IQX8400 Rev1.1 Integration Guide](docs/en/devices/iqx8400.md) |

Use the guide that matches the version declared by your SDK. Check the compatibility matrix for tested configurations and the device guide for connections, channel mapping and clocks.

文档按交付版本维护。新增机型时沿用通用手册，在兼容矩阵增加已验证组合，并通过机型接入页记录连接方式、通道映射和时钟差异。

[YunSDR product manuals / 产品硬件手册](https://github.com/lichen813-gif/YunSDR-specs)
