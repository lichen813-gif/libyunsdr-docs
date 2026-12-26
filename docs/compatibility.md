# 兼容矩阵

**简体中文** · [English](en/compatibility.md) | [文档首页](../README.md)

## 27.01.00.3

[构建安装](build-27.md) · [RDMA 配置](rdma.md) · [线程绑核](rdma-performance.md)

| 平台 | 接口 | 已验证范围 |
| --- | --- | --- |
| Windows x64，VS2019 v142 | PCIEX、PCIES、USB3 | 三种配置构建、安装、ABI 与 Python 导入通过。该平台不提供 RDMA。 |
| Linux x86-64，Ubuntu 22.04 | Classic 及可选 RDMA UC | 六种构建组合，含仅 RDMA 和开启 IOVA。传统总线实物、IOVA 映射及固件升级尚未复测。 |
| [Y750S](devices/y750s.md)，R5h FULL SR128 | Linux x86-64，100 GbE，TAP1 | 4T4R，30.72 MS/s 的 multiport 和 491.52、245.76 MS/s 的 rate，均为数字回环。 |

## 26.00.00.1

SDK 基线为 `libyunsdr-26-01-00.1.zip`（包内 `26.00.00.1`）。一行对应一组机型、镜像、驱动、主机与传输配置。联机记录见下表及机型接入页。[C 库与 Python 绑定构建](c-api.md#23-windows-和-linux-统一构建) · [运行 Python 例程](python-guide.md#2-准备-python-运行环境)

| 机型 | 硬件修订 | SDK | 固件或 FPGA 镜像 | 主机与驱动 | 传输 | 功能与验证状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 无板卡构建 | — | `26.00.00.1` | — | Windows x64，VS2019 16.11 / MSVC 19.29，libusb 1.0.29 | PCIEX、PCIES、USB3，RFIC 配置库开启 | Release 构建与安装通过，速率例程帮助可运行。RFIC 配置待联机验证。[MSVC 默认构建](c-api.md#232-配置编译和安装) |
| 无板卡构建 | — | `26.00.00.1` | — | Windows x64，VS2019，libusb 1.0.29 | 仅 USB3，RFIC 配置库关闭 | Release 构建与安装通过 |
| 无板卡通信实验构建 | — | `26.00.00.1` | — | Windows x64，VS2019，PortAudio 19.7.0、FFTW 3.3.5、libusb 1.0.29 | PCIEX、PCIES；另验证三种后端同时开启 | FM 音频、视频和相位校正目标的 Release 构建、安装及帮助输出通过 |
| 无板卡联合构建 | — | `26.00.00.1` | — | Windows x64，VS2019、CPython 3.11.9、SWIG 4.2.1、libusb 1.0.29 | PCIEX、PCIES、USB3，RFIC 配置库开启 | Release 一次生成 C 库、Python 绑定、基础测试和扩展示例。库复制到例程目录后可导入，离线 tick 换算通过。[Windows 统一构建](c-api.md#231-windows-x64) |
| 无板卡 Python 绑定 | — | `26.00.00.1` | — | Windows x64，独立 VS2022 Build Tools，MSVC `v143` 或可选 `v142`，CPython 3.11.9、SWIG 4.2.1 | PCIEX、PCIES、USB3，RFIC 配置库开启 | 独立 Build Tools 构建及无开发工具主机的预编译包导入待实测。[Windows 统一构建](c-api.md#231-windows-x64) |
| C 库及 Python 绑定 | — | `26.00.00.1` | — | Linux x86-64 / AArch64，配套架构的 `libpcies.a`、`libfirmware.a` 与系统 libusb | PCIEX、PCIES、USB3，RFIC 配置库开启 | 已核对交付包的配置和依赖。原生构建、预编译库导入、Spyder 和联机待验证。[Linux 统一构建](c-api.md#232-linux-x86-64-与-aarch64) |
| [IQX8400](devices/iqx8400.md) | Rev1.1 | `26.00.00.1` 待联机 | 待记录 | Windows x64，配套 PCIe 驱动版本待记录 | `pciex:` / `pcies:` 取决于交付组合 | 设备打开、版本查询、采集、发射、双工及同步待验证 |
| [IQX8400](devices/iqx8400.md) | Rev1.1 | `26.00.00.1` 待联机 | 待记录 | Linux x86-64，发行版、内核和驱动版本待记录 | `pciex:` / `pcies:` 取决于交付组合 | 待构建、安装及联机验证 |
| 待确认 | 待记录 | `26.00.00.1` | 待记录 | Linux AArch64，发行版、内核和驱动版本待记录 | 由产品交付配置决定 | 已检查包内 AArch64 静态依赖的架构，待构建及联机验证 |
| USB3 产品按交付配置 | 待记录 | `26.00.00.1` | 待记录 | 主机、驱动版本与 libusb 版本待记录 | `usb3:` | USB3 设备打开、基础 I/Q 收发及通信实验待联机验证 |

完成联机后，记录设备型号和版本日志、驱动及固件标识、连接串、采样率、中心频率、通道掩码、请求与实际返回点数、设备时间戳、事件计数和 I/Q 文件大小。分别登记单路、多路、定时和持续收发结果。
