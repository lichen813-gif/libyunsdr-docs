# libyunsdr SDK Documentation / 二次开发文档

Build the C library and Python bindings, run I/Q streaming examples and check device compatibility on Windows and Linux.

在 Windows 和 Linux 上构建 C 库与 Python 绑定，运行 I/Q 收发例程并核对设备兼容性。

**SDK package / 交付包** `libyunsdr-26-01-00.1.zip`  ·  **SDK version / 包内版本** `26.00.00.1`

## Developer guides / 开发指南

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
| [IQX8400 Rev1.1 接入](docs/devices/iqx8400.md) | [IQX8400 Rev1.1 Integration Guide](docs/en/devices/iqx8400.md) |

Each guide covers the SDK package listed above. Check the compatibility matrix for tested configurations and the device guide for connections, channel mapping and clocks.

文档按交付版本维护。新增机型时沿用通用手册，在兼容矩阵增加已验证组合，并通过机型接入页记录连接方式、通道映射和时钟差异。

[YunSDR product manuals / 产品硬件手册](https://github.com/lichen813-gif/YunSDR-specs)
