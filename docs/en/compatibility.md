# Compatibility Matrix

[简体中文](../compatibility.md) · **English** | [Documentation home](../../README.md)

## 27.01.00.3

[Build and install](build-27.md) · [RDMA setup](rdma.md) · [CPU affinity](rdma-performance.md)

| Platform | Transport | Verified scope |
| --- | --- | --- |
| Windows x64, VS2019 v142 | PCIEX, PCIES, USB3 | Three build combinations, installation, ABI and Python import. RDMA is unavailable. |
| Linux x86-64, Ubuntu 22.04 | Classic and optional RDMA UC | Six build combinations including RDMA-only and IOVA-enabled builds. Traditional hardware, IOVA mapping and firmware updates remain untested. |
| [Y750S](devices/y750s.md), R5h FULL SR128 | Linux x86-64, 100 GbE, TAP1 | 4T4R multiport at 30.72 MS/s and rate at 491.52 and 245.76 MS/s. Digital loopback only. |

## 26.00.00.1

The baseline is `libyunsdr-26-01-00.1.zip` (SDK `26.00.00.1`). Each row describes one combination of hardware, image, driver, host and transport. See the device guide for model-specific checks. [Build the C library and Python bindings](c-api.md#23-build-the-c-library-and-python-bindings-on-windows-and-linux) · [Run Python examples](python-guide.md#2-set-up-the-python-environment)

| Model or test | Hardware revision | SDK | Firmware or FPGA image | Host and driver | Transport | Verification status |
| --- | --- | --- | --- | --- | --- | --- |
| Build without hardware | — | `26.00.00.1` | — | Windows x64, VS2019 16.11 / MSVC 19.29, libusb 1.0.29 | PCIEX, PCIES, USB3, RFIC configuration enabled | Release build, installation and help output for the throughput example passed. RFIC configuration awaits hardware testing. [MSVC build](c-api.md#windows-build) |
| Build without hardware | — | `26.00.00.1` | — | Windows x64, VS2019, libusb 1.0.29 | USB3 only, RFIC configuration disabled | Release build and installation passed. |
| Communications build without hardware | — | `26.00.00.1` | — | Windows x64, VS2019, PortAudio 19.7.0, FFTW 3.3.5, libusb 1.0.29 | PCIEX and PCIES, also checked with all three backends enabled | Release builds, installation and help output passed for FM audio, video and phase correction. |
| Combined build without hardware | — | `26.00.00.1` | — | Windows x64, VS2019, CPython 3.11.9, SWIG 4.2.1, libusb 1.0.29 | PCIEX, PCIES, USB3, RFIC configuration enabled | A single Release build produced the C library, Python bindings, basic tests and extended examples. Import from the examples directory and offline tick conversion passed. [Windows build](c-api.md#231-windows-x64) |
| Python bindings without hardware | — | `26.00.00.1` | — | Windows x64, standalone VS2022 Build Tools, MSVC `v143` or optional `v142`, CPython 3.11.9, SWIG 4.2.1 | PCIEX, PCIES, USB3, RFIC configuration enabled | Pending tests include the standalone Build Tools build and importing prebuilt bindings on a host without development tools. [Windows build](c-api.md#231-windows-x64) |
| C library and Python bindings | — | `26.00.00.1` | — | Linux x86-64 / AArch64, matching `libpcies.a` and `libfirmware.a`, system libusb | PCIEX, PCIES, USB3, RFIC configuration enabled | Package configuration and dependencies checked. Native builds, prebuilt imports, Spyder and hardware tests are pending. [Linux build](c-api.md#232-linux-x86-64-and-aarch64) |
| [IQX8400](devices/iqx8400.md) | Rev1.1 | `26.00.00.1` pending hardware test | To be recorded | Windows x64, matching PCIe driver version to be recorded | `pciex:` or `pcies:` depending on the supplied configuration | Device open, version queries, acquisition, transmission, duplex operation and synchronization await verification. |
| [IQX8400](devices/iqx8400.md) | Rev1.1 | `26.00.00.1` pending hardware test | To be recorded | Linux x86-64, distribution, kernel and driver versions to be recorded | `pciex:` or `pcies:` depending on the supplied configuration | Build, installation and hardware tests are pending. |
| To be confirmed | To be recorded | `26.00.00.1` | To be recorded | Linux AArch64, distribution, kernel and driver versions to be recorded | Depends on the supplied configuration | Architecture of the bundled AArch64 static dependencies checked. Build and hardware tests are pending. |
| USB3 model as supplied | To be recorded | `26.00.00.1` | To be recorded | Host, driver and libusb versions to be recorded | `usb3:` | USB3 device open, basic I/Q streaming and communications examples await hardware testing. |

After hardware tests, record the device model and version logs, driver and firmware identifiers, device address, sample rate, center frequency, channel masks, requested and returned sample counts, device timestamps, event counts and I/Q file sizes. Record single-channel, multichannel, timed and continuous TX/RX results separately.
