# libyunsdr C API Developer Guide

[简体中文](../c-api.md) · **English** | [Documentation home](../../README.md)

> **27.01.00.3** · [Build and installation](build-27.md) · [RDMA multiport API and examples](rdma.md) · [Linux tuning](rdma-performance.md). The sections below describe the earlier SDK.

This guide covers `libyunsdr-26-01-00.1.zip`. The SDK source declares version **`26.00.00.1`**. Include `yunsdr_api_ss.h` and use the `yunsdr_ss` host library to open a device, configure the radio, stream I/Q samples and work with timestamps. Check the supported transports, channel mappings and parameter ranges for your model and firmware.

[Installation](#2-download-build-and-install) · [Windows](#231-windows-x64) · [Linux](#232-linux-x86-64-and-aarch64) · [Examples](#3-run-the-sdk-examples) · [FM and video](#fm-video) · [API reference](#4-api-reference) · [Architecture](#5-software-architecture) · [I/Q data](#6-iq-format-and-data-flow) · [Synchronization and troubleshooting](#7-timestamps-synchronization-and-troubleshooting)

## Where to start

| Goal | Steps |
| --- | --- |
| Build from source for C/C++ or Python | [Get the SDK](#21-get-the-sdk-and-drivers), build on [Windows](#231-windows-x64) or [Linux](#232-linux-x86-64-and-aarch64), then run the [C examples](#3-run-the-sdk-examples) or [Python examples](python-guide.md#3-run-the-examples). |
| Run Python examples with prebuilt libraries | Follow the [Python Development Guide](python-guide.md) to set up the environment, copy the libraries and run the scripts. |

## 1. Identify your SDK package

| Item | Details |
| --- | --- |
| Original archive | `libyunsdr-26-01-00.1.zip`, 4,258,044 bytes |
| ZIP SHA-256 | `e8f31e95222e291a33cfc1fa5de707bc9867878b20dac0e21628f0e04a55e55a` |
| SDK version | `cmake/modules/YunSDRVersion.cmake` sets `YUNSDR_VERSION_STRING` in `version.h` to `26.00.00.1`. The library prints the same version when it opens a device. |
| API and example sources | `src/yunsdr_ss/include/yunsdr_api_ss.h`, `src/yunsdr_ss/src/`, `src/yunsdr_ss/tests/`, `src/yunsdr_ss/example/` |
| Bundled dependencies | `libpcies` and the RFIC configuration library `libfirmware`. Windows x64 uses `.lib` files in `lib/`, Linux x86-64 uses `.a` files in `lib/` and Linux AArch64 uses `.a` files in `lib/ARM64/`. |
| Supplied with the device | Matching drivers, FPGA image and firmware. The archive contains older DLLs and shared objects in legacy example directories. Rebuild the application libraries from the supplied source. |
| Public source | At the time of review, the public header on branch `2026.2` (commit `efcbf9a7cc46ed70310dfe3687b901917fbfaf6d`) differed from the archive. No matching tag or release was found in the public repository. The source commit for the archive remains unconfirmed. |

The `libyunsdr_ss.pc` template hardcodes `Version: 1.0`. Record both the archive name and the version string from the build. On Windows x64, the Release build, installation and help output of the bundled examples have been verified. See the [compatibility matrix](compatibility.md) for Linux builds and hardware test status by model.

## 2. Download, build and install

The steps below cover the C/C++ compiler, CMake, CPython and SWIG. Each platform uses a single build to produce the C library, Python bindings and examples. Choose the target CPython major and minor version (for example, 3.11) before you start. Match the version and architecture on the build and runtime hosts.

### 2.1 Get the SDK and drivers

1. Locate `libyunsdr-26-01-00.1.zip` in the materials supplied with your device. On the product download page, select the file under **C libyunsdr driver library** and enter the product number when prompted. Windows x64, Linux x86-64 and Linux AArch64 all use the same source archive.
2. Run `Get-FileHash .\libyunsdr-26-01-00.1.zip -Algorithm SHA256` on Windows or `sha256sum libyunsdr-26-01-00.1.zip` on Linux. Compare the result with the SHA-256 digest in Section 1. Follow Section 2.3 for your platform to extract and build the SDK.
3. Obtain drivers that match the device model, FPGA image and host. PCIEX and PCIES require the matching XDMA driver. The **PCIe drivers** section of the product downloads provides a Windows 10/11 x64 archive and an XDMA DKMS package for Ubuntu amd64. On AArch64, use a driver for that architecture or build it from source. For USB3, install the libusb development and runtime files and configure device permissions for your platform.

Builds for Windows ARM64, 32-bit hosts and macOS remain unconfirmed.

### 2.2 Choose a transport backend

| Example address | CMake options | Requirements |
| --- | --- | --- |
| `pciex:0` | `ENABLE_PCIEX=ON` | Use the matching XDMA driver. Index `0` selects the first enumerated device. |
| `pcies:0.0` | `ENABLE_PCIES=ON` and keep `ENABLE_PCIEX=ON` | XDMA Bypass requires the bundled `libpcies` and compatible drivers and firmware. Linking with both options enabled has been verified with MSVC on Windows x64. |
| `usb3:0` | `ENABLE_USB3=ON` | Install the libusb development files and the matching device driver or access rules. The device index is `0`. |

Choose `pciex:` or `pcies:` according to the firmware and driver. For `pcies:`, check the CMake log for `Found LIBPCIES` and verify the library path. For USB3, confirm that the OS recognizes the device and the current user can access it. Pass one complete address per device open call. Examples that accept two handles can take a quoted pair of addresses separated by a semicolon.

| Build option | Package default | Effect |
| --- | --- | --- |
| `ENABLE_PCIEX`, `ENABLE_PCIES` | ON, ON | This guide enables both for PCIe. CMake includes PCIES only if it finds `libpcies` for the target architecture and the corresponding headers. |
| `ENABLE_USB3` | ON | Requires libusb at configuration time. Set it to OFF explicitly for a PCIEX/PCIES-only build. |
| `ENABLE_EXAMPLE` | OFF | Builds the extended examples in `src/yunsdr_ss/example/`. The three basic tests in `tests/` build even when this option is OFF. |
| `ENABLE_PYTHON`, `BUILD_PYTHON` | OFF, ON | The commands below enable both options to generate SWIG bindings for the selected CPython version. |
| `ENABLE_COMLABS` | OFF | Adds FM and video programs to `tests/`. The phase correction target also requires `ENABLE_EXAMPLE=ON`. |
| `ENABLE_FIRMWARE` | ON | Enables the RFIC configuration library `libfirmware`. Disable this option for USB3-only builds (Section 2.3). |

| Configuration used in this guide | PCIEX | PCIES | USB3 | RFIC configuration (`libfirmware`) |
| --- | --- | --- | --- | --- |
| Windows x64 MSVC | ON | ON | ON | ON |
| Linux x86-64 / AArch64 | ON | ON | ON | ON |

### 2.3 Build the C library and Python bindings on Windows and Linux

#### 2.3.1 Windows x64

**1. Install the tools.**

- Install [Visual Studio 2022 Build Tools](https://aka.ms/vs/17/release/vs_BuildTools.exe). In Visual Studio Installer, select **Desktop development with C++**, MSVC v143 x64/x86 build tools and a Windows 10 or 11 SDK. To use the bundled CMake, select **C++ CMake tools for Windows**. Alternatively, install the Windows x64 MSI from [CMake](https://cmake.org/download/) and add it to `Path` during installation. VS2022 requires CMake 3.21 or later.
- Install [CPython 3.11.9 x64](https://www.python.org/downloads/release/python-3119/) with the Python Launcher. The build uses the headers and import library from this installation. Extract the entire [SWIG 4.2.1 Windows archive](https://sourceforge.net/projects/swig/files/swigwin/swigwin-4.2.1/swigwin-4.2.1.zip/download) to a directory such as `C:\YunSDR\tools\swigwin-4.2.1`. Add the directory containing `swig.exe` to your user `Path`.
- Download and extract the [libusb 1.0.29 Windows binaries](https://github.com/libusb/libusb/releases/download/v1.0.29/libusb-1.0.29.7z). For VS2022, use the x64 import library and DLL in `VS2022\MS64\dll`.

<a name="check-cmake"></a>

Open **Developer PowerShell for VS 2022** from the Start menu. Run the remaining commands in this section in the same window.

```powershell
Get-Command cmake.exe, swig.exe
cmake --version
swig -version
py -3.11 --version
```

If a regular PowerShell window cannot find the CMake bundled with Visual Studio, switch to Developer PowerShell. For a standalone installation, add the directory containing `cmake.exe` to `Path` and reopen the terminal.

**2. Prepare the source and build variables.** Extract the SDK to a path without spaces. Edit the first line to point to the source directory containing `CMakeLists.txt` and set `$usb` to the extracted libusb directory. Skip virtual environment creation if `.venv-sdk` already exists and uses the same CPython version.

```powershell
Set-Location -LiteralPath 'C:\YunSDR\libyunsdr-26-01-00.1'
$usb = 'C:\YunSDR\deps\libusb-1.0.29'
$generator = 'Visual Studio 17 2022'
$toolset = 'v143'
$usbVs = 'VS2022'
$buildDir = 'build-win64'
$prefix = "$PWD\sdk-win64"

py -3.11 -m venv .venv-sdk
$py = (Resolve-Path -LiteralPath .\.venv-sdk\Scripts\python.exe).Path
$pyHome = & $py -c "import sys; print(sys.base_prefix)"
$swig = (Get-Command swig.exe).Source
New-Item -ItemType Directory -Force -Path "$prefix\bin" | Out-Null
```

For Visual Studio 2019, open its Developer PowerShell and change `$generator`, `$toolset` and `$usbVs` to `'Visual Studio 16 2019'`, `'v142'` and `'VS2019'`, respectively. Use a new build directory when changing generators or toolsets.

<a name="windows-build"></a>

**3. Configure, build and install.** This configuration enables PCIEX, PCIES, USB3, the RFIC configuration library, Python bindings and extended examples.

```powershell
cmake -S . -B $buildDir -G $generator -A x64 -T $toolset `
  -DCMAKE_BUILD_TYPE=Release "-DCMAKE_INSTALL_PREFIX=$prefix" `
  "-DPython_EXECUTABLE=$py" "-DPython_ROOT_DIR=$pyHome" "-DSWIG_EXECUTABLE=$swig" `
  "-DLIBUSB_HEADER_FILE=$usb\include\libusb.h" "-Dusb_LIBRARY=$usb\$usbVs\MS64\dll\libusb-1.0.lib" `
  -DENABLE_PCIEX=ON -DENABLE_PCIES=ON -DENABLE_USB3=ON -DENABLE_FIRMWARE=ON `
  -DENABLE_PYTHON=ON -DBUILD_PYTHON=ON -DENABLE_EXAMPLE=ON -DENABLE_COMLABS=OFF `
  -DENABLE_PCIE=OFF -DENABLE_SFP=OFF
```

Check that CMake finds the Python `Interpreter` and `Development` components, SWIG, the Windows x64 builds of `libpcies` and `libfirmware`, and libusb 1.0.29. Start the build after `Generating done` appears.

```powershell
cmake --build $buildDir --config Release --parallel 4
```

Once the build succeeds, install the SDK and copy the libusb DLL next to the Python bindings.

```powershell
cmake --install $buildDir --config Release
Copy-Item -LiteralPath "$prefix\lib\libusb-1.0.dll" -Destination "$prefix\bin"
```

| Location | Contents |
| --- | --- |
| `sdk-win64\include`, `sdk-win64\lib` | Public C headers, the `yunsdr_ss.lib` import library and the `libyunsdr_ss.lib` static library |
| `sdk-win64\bin` | `yunsdr_ss_api.py`, `_yunsdr_ss_api.pyd`, `libyunsdr_ss.dll` and `libusb-1.0.dll` |
| `sdk-win64\tests\yunsdr_ss`, `sdk-win64\example\yunsdr_ss` | Compiled basic tests and extended examples |

For PCIEX and PCIES with RFIC configuration only, set `ENABLE_USB3=OFF` and omit the libusb paths and DLL copy step. For USB3 only, set `ENABLE_PCIEX=OFF`, `ENABLE_PCIES=OFF` and `ENABLE_FIRMWARE=OFF`. In this package, the RFIC configuration library references symbols from the PCIES library. Use separate build and installation directories for each configuration.

##### Windows device drivers

Install the Windows x64 driver for your model before testing with hardware. For PCIEX or PCIES, use the matching XDMA driver. For an INF package, select **Update driver → Browse my computer for drivers** in Device Manager and select the matching INF directory. For USB3, connect to a SuperSpeed port and check the hardware ID, driver binding and device status in Device Manager.

#### 2.3.2 Linux x86-64 and AArch64

**1. Install the tools.** These commands target Debian and Ubuntu. The `python3-dev` package provides the development files for the system CPython installation. The build uses `swig` to generate the bindings. Check the host architecture with `uname -m`.

```bash
sudo apt update
sudo apt install build-essential cmake pkg-config swig unzip file pciutils usbutils \
  libusb-1.0-0-dev python3 python3-dev python3-venv
python3 --version
cmake --version
swig -version
pkg-config --modversion libusb-1.0
```

Use the same CPython major and minor version at build time and runtime. If the system interpreter meets your requirements, use `py=/usr/bin/python3` below. If you install another interpreter from your distribution, install its matching development package as well.

To select a specific CPython version, follow [Section 2.2.1 of the Python guide](python-guide.md#pyenv) through `pyenv install -s 3.11.9`. That section also covers custom installation paths. Return here and replace `py=/usr/bin/python3` in step 2 with the line below in the same terminal where `pyenv` is available. The subsequent `py_home` assignment picks up the selected interpreter's installation directory.

```bash
py="$(PYENV_VERSION=3.11.9 pyenv which python3.11)"
```

**2. Extract and configure.** Run the extraction command in the directory containing the archive. If you already extracted it, go directly to the directory containing `CMakeLists.txt`. The configuration enables all three transports, the RFIC configuration library, Python bindings and extended examples.

```bash
unzip libyunsdr-26-01-00.1.zip -d libyunsdr-26-01-00.1
cd libyunsdr-26-01-00.1
py=/usr/bin/python3
py_home="$("$py" -c 'import sys; print(sys.base_prefix)')"

cmake -S . -B build-linux -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/usr/local \
  -DPython_EXECUTABLE="$py" -DPython_ROOT_DIR="$py_home" \
  -DENABLE_PCIEX=ON -DENABLE_PCIES=ON -DENABLE_USB3=ON -DENABLE_FIRMWARE=ON \
  -DENABLE_PYTHON=ON -DBUILD_PYTHON=ON -DENABLE_EXAMPLE=ON -DENABLE_COMLABS=OFF \
  -DENABLE_PCIE=OFF -DENABLE_SFP=OFF
```

Check the Python version and the detection results for `Interpreter`, `Development` and SWIG. Confirm that CMake finds libusb and that `Found LIBPCIES` and `Found LIBFIRMWARE` point to the bundled libraries for your architecture. Use `lib/` for x86-64 and `lib/ARM64/` for AArch64.

**3. Build and locate the output files.**

```bash
cmake --build build-linux --parallel 4
```

| Location | Contents |
| --- | --- |
| `build-linux/lib/` | `libyunsdr_ss.so`, the static C library, `yunsdr_ss_api.py` and `_yunsdr_ss_api.so` |
| `build-linux/tests/`, `build-linux/example/` | Compiled basic tests and extended examples |
| `src/yunsdr_ss/include/` | Public C header `yunsdr_api_ss.h` |

Run the C examples directly from the build directory. For Python files, see Section 2.4. To install the C library under `/usr/local`, run these commands from the source root.

```bash
sudo cmake --install build-linux
sudo ldconfig
```

Use a new build directory for each reduced configuration. For PCIEX and PCIES with RFIC configuration, set `ENABLE_USB3=OFF`. For USB3 only, keep `ENABLE_USB3=ON` and set `ENABLE_PCIEX`, `ENABLE_PCIES` and `ENABLE_FIRMWARE` to `OFF`.

##### Linux device drivers

**PCIEX / PCIES.** Use the DKMS package or driver source supplied for your device. Both methods require headers that match the running kernel. On AArch64, use a package or source for that architecture.

1. **Ubuntu amd64 DKMS package.** Run the following in the directory containing the matching `.deb` file. Substitute the filename of the package you received.

   ```bash
   sudo apt install dkms "linux-headers-$(uname -r)"
   sudo apt install ./xdma-dkms_2020.2.2_amd64.deb
   dkms status
   sudo modprobe xdma
   ```

2. **Driver source.** These instructions apply to distributions that contain `XDMA/linux-kernel/xdma` and `XDMA/linux-kernel/tests` after extraction. Install the kernel headers and build the module from the driver package root. If the supplied instructions specify `load_driver.sh 4`, use that argument in the `tests` directory. For other releases, follow the argument conventions of the supplied script.

   ```bash
   sudo apt install "linux-headers-$(uname -r)"
   cd XDMA/linux-kernel/xdma
   make clean
   make
   cd ../tests
   sudo ./load_driver.sh 4
   ```

3. **Check the driver binding.** Run `lspci -nnk`, locate the board and confirm that `Kernel driver in use` shows the expected driver. Check the device nodes (typically `/dev/xdma0_*` for XDMA) and verify permissions for the account running the application. If the kernel rejects the module signature, follow your system's procedure to sign and load the module.

**USB3 detection and access.** Verify the device ID with `lsusb` and the negotiated link speed with `lsusb -t`. If the device comes with a `.rules` file, install it in `/etc/udev/rules.d/`, run `sudo udevadm control --reload-rules` and reconnect the device. Test `usb3:0` as a regular user.

### 2.4 Collect the Python runtime files

Copy the files below from a single build into the Python examples directory, or package them for a runtime host with the same platform, architecture and CPython major and minor version. Include the SDK and Python versions, enabled backends and runtime dependencies in the package notes.

| Platform | Source directory | Runtime files |
| --- | --- | --- |
| Windows x64 | `sdk-win64\bin\` | `yunsdr_ss_api.py`, `_yunsdr_ss_api.pyd`, `libyunsdr_ss.dll` and, for USB3 builds, `libusb-1.0.dll` |
| Linux x86-64 / AArch64 | `build-linux/lib/` | `yunsdr_ss_api.py`, `_yunsdr_ss_api.so` and `libyunsdr_ss.so` |

For file copying, interpreter selection and debugging, see the [Python Development Guide](python-guide.md#2-set-up-the-python-environment).

## 3. Run the SDK examples

<a name="basic-test-commands"></a>

### 3.1 Where to run the commands

Open PowerShell or Bash, switch to the test directory for your build and run each program using its relative path. Adjust the directory in the first line. The program writes `.dat` files to its working directory. Installed Windows examples include the matching DLLs. Linux examples load shared libraries from the adjacent `lib/` directory of the same build.

| Programs | Windows x64 | Linux |
| --- | --- | --- |
| Three basic tests | `sdk-win64\tests\yunsdr_ss\*.exe` or `build-win64\tests\Release\` before installation | `build-linux/tests/` |
| Extended examples | `sdk-win64\example\yunsdr_ss\*.exe` or `build-win64\example\Release\` before installation | `build-linux/example/` |
| FM audio and video | `sdk-win64-comlabs\tests\yunsdr_ss\` | `build-linux-comlabs/tests/` |

First run each program with `-h` to check that it loads. Some examples return a nonzero exit code after displaying help. On Linux, launch the examples from the build directories listed above.

```powershell
Set-Location -LiteralPath 'C:\YunSDR\libyunsdr-26-01-00.1\sdk-win64\tests\yunsdr_ss'
.\yunsdr_ss_rate.exe -h
.\yunsdr_ss_txrx_multiport.exe -h
.\yunsdr_ss_trx_multiport_zerocopy.exe -h
```

```bash
cd "$HOME/libyunsdr-26-01-00.1/build-linux/tests"
export LD_LIBRARY_PATH="$PWD/../lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
./yunsdr_ss_rate -h
./yunsdr_ss_txrx_multiport -h
./yunsdr_ss_trx_multiport_zerocopy -h
```

Choose the hardware test commands for your host OS. Adjust frequency, sample rate, block size and gain to match the device and input signal. Before any TX test, connect the wired loopback and attenuators as specified for your board. On Windows, run the zero-copy program directly in an interactive terminal. Piping or redirecting its output can cause it to exit before parsing the arguments.

### 3.2 Common options

| Option | Meaning and usage |
| --- | --- |
| `-a` | Device address, such as `'pciex:0'`, `'pcies:0.0'` or `'usb3:0'`. Multi-device programs can accept `'pcies:0.0;pcies:0.1'`. |
| `-f`, `-s` | Center frequency in Hz and I/Q sample rate in samples per second, for example `-f 2400000000 -s 30720000`. |
| `-g`, `-G` | RX gain in dB and the example's internal TX gain parameter. The example converts `-G` to the TX attenuation expected by the API. |
| `-c`, `-C` | RX and TX masks in standard examples. `0x1` selects channel 1 and `0x3` selects channels 1 and 2. In `yunsdr_ss_trx_multiport_zerocopy`, `-c` specifies the number of consecutive channels. |
| `-N` | Complex samples per channel per call in the basic TX/RX examples. The basic zero-copy example uses the frame size specified by `-m` to divide `-N` into frames. |
| `-t`, `-T` | Tone offset in Hz and lead time in samples in programs that support these options. Case matters. |
| `-i` | Read a local IQ16 file where supported. Check the input length against the expected block size. On Windows, if the source opens binary I/Q data in `r` mode, change it to `rb` and rebuild. |

Check the argument parser in this package. The help text for `yunsdr_ss_rate`, `yunsdr_ss_txrx_multiport` and `yunsdr_ss_txrx_time` lists `-E`, but their `getopt` option strings omit it. The programs use the default synchronization wait. `yunsdr_ss_txrx_multiport` runs a fixed, finite-frame TX/RX sequence. The mode option `-r` applies to `yunsdr_ss_rate` and `yunsdr_ss_txrx_time`.

<a name="basic-tests"></a>

### 3.3 Basic test programs

**Single-channel receive test with `yunsdr_ss_rate`**

Use `-r 1` for RX only, `-r 0` for TX only or `-r 2` for both directions. The `-n` option sets the number of measurement rounds. The default is 21. The quick check below uses 3. The program estimates throughput from the requested sample count and elapsed time without checking the actual count returned for each block. Check overflow and other events to assess stream stability. To inspect the samples, run the finite-frame example below and open the I/Q files. The source divides by `1024²` and labels the result `Mbyte/s` in the log.

Windows PowerShell

```powershell
.\yunsdr_ss_rate.exe -a 'pciex:0' -f 2400000000 -s 30720000 -g 5 -c 0x1 -C 0x0 -N 30720 -r 1 -n 3
```

Linux Bash

```bash
./yunsdr_ss_rate -a 'pciex:0' -f 2400000000 -s 30720000 -g 5 -c 0x1 -C 0x0 -N 30720 -r 1 -n 3
```

**Single-channel USB3 receive test**

The default build includes USB3. Run this example from the test directory listed above. Select a frequency, sample rate and block size supported by your device. Mask `0x1` selects local channel 1.

Windows PowerShell

```powershell
.\yunsdr_ss_rate.exe -a 'usb3:0' -f 2400000000 -s 10000000 -g 5 -c 0x1 -C 0x0 -N 30720 -r 1 -n 3
```

Linux Bash

```bash
./yunsdr_ss_rate -a 'usb3:0' -f 2400000000 -s 10000000 -g 5 -c 0x1 -C 0x0 -N 30720 -r 1 -n 3
```

**Finite-frame multichannel TX/RX with `yunsdr_ss_txrx_multiport`**

The program transmits a built-in tone or the file specified by `-i`, then writes IQ16 samples for each channel. With `-N 30720`, each complete file contains 122,880 bytes. The single-device example produces `rx_iq_samples_ch0.dat` and `rx_iq_samples_ch1.dat`. Here, `ch0` denotes local channel 1. Files for the second handle start with `rx2_iq_samples`. The program saves data to disk at a preset frame index. Even if the file size is correct, inspect the signal and check the timestamp messages in the terminal.

Windows PowerShell

```powershell
.\yunsdr_ss_txrx_multiport.exe -a 'pciex:0' -f 2400000000 -s 30720000 -g 5 -G 70 -c 0x3 -C 0x3 -N 30720
Get-Item -LiteralPath .\rx_iq_samples_ch0.dat, .\rx_iq_samples_ch1.dat | Select-Object Name, Length
```

Linux Bash

```bash
./yunsdr_ss_txrx_multiport -a 'pciex:0' -f 2400000000 -s 30720000 -g 5 -G 70 -c 0x3 -C 0x3 -N 30720
wc -c rx_iq_samples_ch0.dat rx_iq_samples_ch1.dat
```

**Inspect the received samples.** Place `check.m` and `read_short_binary.m` in the test directory with the sample files. Open `check.m` and replace the path in `read_short_binary(...)` with the actual filename, such as `rx_iq_samples_ch0.dat`. In MATLAB, switch to the test directory and run `check` to inspect the I/Q time series and complex plane. Alternatively, install NumPy and Matplotlib, set the actual sample rate in the bundled `single_tone.py` script and run it in the test directory. It reads files matching `rx_iq_samples_ch*.dat`.

**Full-duplex PCIEX test with `yunsdr_ss_trx_multiport_zerocopy`**

Use `pciex:`. Set `-c` to the number of consecutive channels starting at local channel 1, `-N` to the number of valid samples per channel and `-m` to the samples per channel per frame. In this example, `30720 / 7680 = 4` frames. The RX frame length in the address matches `-m`. The program streams continuously in both directions and reports throughput. Press Ctrl+C to stop.

Windows PowerShell

```powershell
.\yunsdr_ss_trx_multiport_zerocopy.exe -a 'pciex:0,nsamples_recv_frame:7680' `
  -f 500000000 -s 30720000 -g 6 -G 65 -c 1 -N 30720 -m 7680
```

Linux Bash

```bash
./yunsdr_ss_trx_multiport_zerocopy -a 'pciex:0,nsamples_recv_frame:7680' \
  -f 500000000 -s 30720000 -g 6 -G 65 -c 1 -N 30720 -m 7680
```

#### 3.3.1 PCIES test with two handles

1. With the matching XDMA driver and a Bypass image that supports splitting a 4T4R device, the first board can expose `pcies:0.0` and `pcies:0.1`. Open a separate handle for each address. Mask `0x3` selects both local channels on each handle. Use a known signal to verify which physical RF ports map to each group.
2. Connect the test setup as specified for your model and verify sample rate support. Run the synchronized finite-frame and throughput tests below. Keep the quotes around the address pair so the shell passes both addresses and the semicolon as one argument. Here, `-s 122880000` sets 122.88 MS/s per channel and `-N 122880` selects 1 ms of samples per channel. Adjust frequency, sample rate, block size and gain to suit your device.

   Windows PowerShell

   ```powershell
   .\yunsdr_ss_txrx_multiport.exe -a 'pcies:0.0;pcies:0.1' `
     -f 2400000000 -s 122880000 -g 5 -G 70 -c 0x3 -C 0x3 -N 122880
   .\yunsdr_ss_rate.exe -a 'pcies:0.0;pcies:0.1' `
     -f 2400000000 -s 122880000 -g 5 -G 70 -c 0x3 -C 0x3 -N 122880 -r 2 -n 3
   ```

   Linux Bash

   ```bash
   ./yunsdr_ss_txrx_multiport -a 'pcies:0.0;pcies:0.1' \
     -f 2400000000 -s 122880000 -g 5 -G 70 -c 0x3 -C 0x3 -N 122880
   ./yunsdr_ss_rate -a 'pcies:0.0;pcies:0.1' \
     -f 2400000000 -s 122880000 -g 5 -G 70 -c 0x3 -C 0x3 -N 122880 -r 2 -n 3
   ```

3. Confirm that the startup log lists both addresses and both open calls succeed. The finite-frame test should produce two channel files per handle, with prefixes `rx_iq_samples_` and `rx2_iq_samples_` respectively. Each complete file contains 491,520 bytes in this example. Compare the starting timestamps in the log with the position of the known signal in each file. For the throughput test, check rates and TX/RX event counts for both groups. See [IQX8400 integration](devices/iqx8400.md).

<a name="fm-video"></a>

### 3.4 FM audio reception and video transmission

First verify connectivity and I/Q streaming with the [basic tests in Section 3.3](#basic-tests). The commands below use `pciex:0`. For `pcies:` or `usb3:`, check the backend, supported sample rates and TX/RX modes. See the [compatibility matrix](compatibility.md) for hardware test results.

[Build the examples](#341-build-the-communications-examples) · [FM reception](#342-fm-audio-reception) · [Video transmission](#343-video-transmission)

#### 3.4.1 Build the communications examples

With `-DENABLE_COMLABS=ON`, the build in `tests/` produces `yunsdr_ss_rx_fm_audio` and `yunsdr_ss_txrx_video`. Both link against single-precision FFTW3F. This package also checks for double-precision FFTW3 during CMake configuration. FM requires PortAudio v19 and, on Linux, the ALSA development package. Enabling `ENABLE_EXAMPLE` also builds `yunsdr_ss_trx_multiport_cali`.

##### Windows x64

**Prepare FFTW.** Download the official Windows x64 archive. The verified build used `fftw-3.3.5-dll64.zip`. Extract it and check for `fftw3.h`, both DLLs and their matching `.def` files. Open x64 Developer PowerShell for your Visual Studio version, switch to the extracted directory and use `lib.exe` to generate the MSVC import libraries next to the DLLs. See [FFTW for Windows](https://www.fftw.org/install/windows.html).

```powershell
lib.exe /nologo /machine:x64 /def:libfftw3-3.def /out:libfftw3-3.lib
lib.exe /nologo /machine:x64 /def:libfftw3f-3.def /out:libfftw3f-3.lib
```

**Prepare PortAudio.** Use the x64 headers, import library and matching DLL supplied with the device, if available. The verified source build used v19.7.0 with VS2019 x64 to produce a Release shared library. Adjust the paths below. If CMake 4 reports a policy version error for the older project, append `"-DCMAKE_POLICY_VERSION_MINIMUM=3.5"` to the configuration command. [PortAudio v19.7.0 source](https://github.com/PortAudio/portaudio/releases/tag/v19.7.0) · [PortAudio CMake guide](https://files.portaudio.com/docs/v19-doxydocs/compile_cmake.html)

```powershell
$paSrc = "C:\YunSDR\deps\portaudio-19.7.0"
$pa = "C:\YunSDR\deps\portaudio-x64"
cmake -S $paSrc -B "$paSrc\build-x64" -G $generator -A x64 -T $toolset `
  "-DCMAKE_INSTALL_PREFIX=$pa" -DPA_BUILD_SHARED=ON -DPA_BUILD_STATIC=OFF -DPA_USE_ASIO=OFF
cmake --build "$paSrc\build-x64" --config Release --parallel 4
cmake --install "$paSrc\build-x64" --config Release
Copy-Item "$pa\bin\portaudio_x64.dll" "$pa\lib\portaudio_x64.dll"
```

Installation produces `include\portaudio.h`, `lib\portaudio_x64.lib` and `bin\portaudio_x64.dll`. The last command puts the DLL beside the import library for this SDK's post-build copy step. For prebuilt files, make sure the DLL matches the import library in directory, base name and architecture.

**Configure libyunsdr.** Set the first three paths to your SDK source, FFTW and PortAudio directories. Reuse `$generator` and `$toolset` from Section 2.3.1. The following configuration builds for PCIEX/PCIES. During project initialization, `load-pkgconfig.cmake` loads the CMake PkgConfig module needed to configure the communications examples when USB3 is disabled. To include USB3, set `ENABLE_USB3` to `ON` and add the libusb paths from the [default MSVC build](#windows-build).

```powershell
Set-Location -LiteralPath 'C:\YunSDR\libyunsdr-26-01-00.1'
$fftw = "C:\YunSDR\deps\fftw-3.3.5-dll64"
$pa = "C:\YunSDR\deps\portaudio-x64"
'find_package(PkgConfig QUIET)' | Set-Content -LiteralPath .\load-pkgconfig.cmake -Encoding ascii
cmake -S . -B build-win64-comlabs -G $generator -A x64 -T $toolset `
  "-DCMAKE_INSTALL_PREFIX=$PWD\sdk-win64-comlabs" "-DCMAKE_PROJECT_INCLUDE=$PWD\load-pkgconfig.cmake" `
  -DENABLE_COMLABS=ON -DENABLE_EXAMPLE=ON -DENABLE_USB3=OFF `
  -DENABLE_PCIEX=ON -DENABLE_PCIES=ON -DENABLE_PCIE=OFF -DENABLE_SFP=OFF `
  "-DFFTW3_INCLUDE_DIRS=$fftw" "-DFFTW3F_INCLUDE_DIRS=$fftw" `
  "-DFFTW3_LIBRARIES=$fftw\libfftw3-3.lib" "-DFFTW3F_LIBRARIES=$fftw\libfftw3f-3.lib" `
  "-DPORTAUDIO_INCLUDE_DIRS=$pa\include" "-DPORTAUDIO_LIBRARIES=$pa\lib\portaudio_x64.lib"
cmake --build build-win64-comlabs --config Release --parallel 4
cmake --install build-win64-comlabs --config Release
```

After installation, switch to the test directory and check the help output. The installer places the SDK, FFTW and PortAudio DLLs next to the executables.

```powershell
Set-Location -LiteralPath .\sdk-win64-comlabs\tests\yunsdr_ss
.\yunsdr_ss_rx_fm_audio.exe -h
.\yunsdr_ss_txrx_video.exe -h
```

**Using the CMake GUI**

1. Open `cmake-gui` and specify the source root and a separate `build-win64-comlabs` directory. Click **Configure**, select the generator for your Visual Studio version and choose **x64**. Set `CMAKE_INSTALL_PREFIX` to the actual `sdk-win64-comlabs` path. Enable `ENABLE_COMLABS` and `ENABLE_EXAMPLE` and set the backend options as in the preceding commands.
2. Click **Add Entry** and add `CMAKE_PROJECT_INCLUDE` as a **FILEPATH** pointing to the full path of the `load-pkgconfig.cmake` file created earlier. Enter the dependencies below. If a variable already exists, edit its value.

   | CMake variable | Type | Value |
   | --- | --- | --- |
   | `FFTW3_INCLUDE_DIRS`, `FFTW3F_INCLUDE_DIRS` | PATH | Directory containing `fftw3.h` |
   | `FFTW3_LIBRARIES` | FILEPATH | Full path to `libfftw3-3.lib` |
   | `FFTW3F_LIBRARIES` | FILEPATH | Full path to `libfftw3f-3.lib` |
   | `PORTAUDIO_INCLUDE_DIRS` | PATH | Directory containing `portaudio.h` |
   | `PORTAUDIO_LIBRARIES` | FILEPATH | Full path to `portaudio_x64.lib` |

3. Click **Configure** again, check the files resolved for FFTW and PortAudio, then click **Generate**. Open `YUNSDRLIB.sln` from the build directory in Visual Studio. Select **Release | x64** and build **ALL_BUILD** followed by **INSTALL**.
4. In the installation directory, check `tests\yunsdr_ss\` for `yunsdr_ss_rx_fm_audio.exe`, `yunsdr_ss_txrx_video.exe`, `udp_qpsk.py` and their dependent DLLs. Run each executable with `-h` and confirm that it starts and lists its options.

##### Linux x86-64 and AArch64

Complete the prerequisites for the core build first. Run the following from the libyunsdr source root on Debian or Ubuntu. For USB3, install `libusb-1.0-0-dev` first and change the option to `-DENABLE_USB3=ON`. The user running the FM example also needs access to an audio output device.

```bash
sudo apt install libasound2-dev portaudio19-dev libfftw3-dev
pkg-config --modversion portaudio-2.0 fftw3 fftw3f
printf '%s\n' 'find_package(PkgConfig QUIET)' > load-pkgconfig.cmake
cmake -S . -B build-linux-comlabs -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_PROJECT_INCLUDE="$PWD/load-pkgconfig.cmake" \
  -DENABLE_COMLABS=ON -DENABLE_EXAMPLE=ON -DENABLE_USB3=OFF \
  -DENABLE_PCIEX=ON -DENABLE_PCIES=ON -DENABLE_PCIE=OFF -DENABLE_SFP=OFF
cmake --build build-linux-comlabs --parallel 4
```

Switch to the test directory, set the shared library path and check the help output. If starting elsewhere, adjust the `cd` command to use the actual test directory.

```bash
cd build-linux-comlabs/tests
export LD_LIBRARY_PATH="$PWD/../lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
./yunsdr_ss_rx_fm_audio -h
./yunsdr_ss_txrx_video -h
```

Check that the configuration log reports PortAudio, ALSA and FFTW. To diagnose shared library issues, run `ldd ./yunsdr_ss_rx_fm_audio` or `ldd ./yunsdr_ss_txrx_video` in the test directory. For a system installation, run `sudo cmake --install build-linux-comlabs` and `sudo ldconfig` from the source root. The Windows build, installation and help output have been verified. See the [compatibility matrix](compatibility.md) for Linux build and RF test status.

For a graphical interface on Debian or Ubuntu, install `cmake-qt-gui` and launch `cmake-gui` from the source directory. Specify the source directory and `build-linux-comlabs`. On the first **Configure**, select **Unix Makefiles**. Set `CMAKE_BUILD_TYPE` to `Release` and use the remaining options from the commands above. Click **Configure** again, then **Generate**. Build and check the programs as shown above.

#### 3.4.2 FM audio reception

##### Connections and parameters

1. Connect a suitable antenna to the first RX port, or feed in a known FM signal from a signal generator. Verify that the device covers the selected frequency. Set the intended speakers or headphones as the host's default audio output.
2. Specify the device with `-a`, the station frequency in Hz with `-f` and RX gain in dB with `-g`. Use `-c 0x1` for local channel 1. The example value `91600000` corresponds to 91.6 MHz. Replace it with a frequency you can receive.
3. Pass `-s 10000000` explicitly to configure the device sample rate. The demodulator in this package assumes 10 MS/s and a basic RX frame of 30720 samples. Verify that the device can deliver 10 MS/s and leave the RX frame length in the address at its default. Changing `-N` leaves the demodulator's basic RX frame unchanged.

##### Start and verify reception

Switch to the communications test directory from Section 3.4.1. On Linux, keep the `LD_LIBRARY_PATH` setting from that section. Choose the command for your host.

```powershell
.\yunsdr_ss_rx_fm_audio.exe -a 'pciex:0' -f 91600000 -s 10000000 -g 10 -c 0x1
```

```bash
./yunsdr_ss_rx_fm_audio -a 'pciex:0' -f 91600000 -s 10000000 -g 10 -c 0x1
```

The SDK receives multichannel I/Q samples from the RF input. The example filters the signal, demodulates FM and downsamples the audio for playback through PortAudio. This version produces approximately 50 kHz audio using `10 MHz / 40 / 5`. Once the log shows the device version, RX frame length and PortAudio initialization, check that you hear the correct station without interruptions. Press Ctrl+C to stop.

- If the device fails to open, test the same address with `yunsdr_ss_rate -r 1` first.
- If I/Q samples arrive but there is no sound, check the frequency, antenna, gain and default audio output. For PortAudio device or sample rate errors, verify that the default output and its backend accept the example's audio format.
- For distortion or dropouts, check for a weak signal or saturation. Then inspect the actual I/Q sample rate, receive blocks and device overflow events.

#### 3.4.3 Video transmission

##### Signal path and ports

The bundled program handles TX and RX in one process. Install VLC on the same host and use a device capable of simultaneous TX and RX at 10 MS/s. Connect the selected TX and RX ports through an attenuated RF loopback as specified for the device. Check the transmit power and RX input range. Use the supplied `bbc_video.ts` test clip or use VLC to encapsulate a short video in MPEG-TS.

![VLC sends MPEG-TS on UDP 1234. After QPSK modulation, RF loopback and demodulation, UDP 1235 carries video to VLC and UDP 1236 carries constellation data.](assets/video-loopback.svg)

| Local endpoint | Sender | Receiver |
| --- | --- | --- |
| `127.0.0.1:1234` | Sending VLC instance | Video input of `yunsdr_ss_txrx_video` |
| `127.0.0.1:1235` | `yunsdr_ss_txrx_video` | Receiving VLC instance using `udp://@:1235` |
| `127.0.0.1:1236` | `yunsdr_ss_txrx_video` | Optional `udp_qpsk.py` script |

The supplied `src/yunsdr_ss/tests/rx_video.c` source fixes the addresses and ports. The `-a` argument specifies the SDR address. VLC opens the video file and sends it over UDP. The `-N` option leaves the modem's basic RX frame unchanged. To change UDP ports, edit and rebuild the program, then update VLC and the script to match.

##### Configure VLC and start streaming

1. **Start the receiving VLC instance first.** If VLC allows only one instance, disable that restriction under **Tools → Preferences → Interface** so you can open separate send and receive windows. In the receive window, select **Media → Open Network Stream**, enter `udp://@:1235` and click **Play**.
2. **Start the SDR video program.** Run it in the communications test directory from Section 3.4.1. On Linux, retain the `LD_LIBRARY_PATH` setting from that section. Use `-s 10000000` to match the modem's fixed time base. Set the RF center frequency in Hz with `-f`. Use `-c 0x1 -C 0x1` for local RX and TX channel 1. Adjust `-g` and `-G` for the loopback level.

   ```powershell
   .\yunsdr_ss_txrx_video.exe -a 'pciex:0' -f 500000000 -s 10000000 -g 6 -G 65 -c 0x1 -C 0x1
   ```

   ```bash
   ./yunsdr_ss_txrx_video -a 'pciex:0' -f 500000000 -s 10000000 -g 6 -G 65 -c 0x1 -C 0x1
   ```

3. **Send the video from a second VLC instance.**

   - Choose **Media → Stream**. On the **File** tab, add the local test clip and click **Stream**. Check the input and click **Next**.
   - Under **New destination**, select **UDP (legacy)** and click **Add**. Enter `127.0.0.1` for the address and `1234` for the port. Select **Display locally** for a local preview. Click **Next**.
   - For a suitable low-bitrate MPEG-TS file, you can disable transcoding. Otherwise, select **Activate Transcoding** and choose **Video - MPEG-2 + MPGA (TS)**. Edit the profile, check that **Encapsulation** is **MPEG-TS**, set the video and audio bitrates on the codec tabs and save the profile. Start with a low-resolution, low-bitrate clip.
   - Click **Next**, check that the destination port is `1234` and click **Stream** to start sending.

4. **Check the received video and audio.** The receiving VLC instance should play the source continuously. To inspect local UDP listeners, run `Get-NetUDPEndpoint -LocalPort 1234,1235` on Windows or `ss -lunp` on Linux. Check that the SDR program listens on `1234` and the receiving VLC instance on `1235`. If both are listening but VLC is still waiting, verify that the source is streaming and the RF loopback recovers MPEG-TS.
5. **Stop the test.** Stop the sending VLC stream, press Ctrl+C in the SDR terminal, then close the receiving VLC window and the plotting script.

##### Inspect the QPSK constellation and troubleshoot

On a host with a graphical desktop, open another terminal and switch to the test directory containing `udp_qpsk.py` from Section 3.4.1. Create a virtual environment and install dependencies on the first run. On subsequent runs, use only the last line of the block for your platform. On Debian or Ubuntu, install `python3-venv` if venv is missing.

```powershell
py -3.11 -m venv .venv-sdk
& .\.venv-sdk\Scripts\python.exe -m pip install numpy matplotlib
& .\.venv-sdk\Scripts\python.exe .\udp_qpsk.py
```

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install numpy matplotlib
./.venv/bin/python ./udp_qpsk.py
```

With the link active, look for distinct QPSK clusters and steady VLC playback. When the script times out waiting for packets on local port `1236`, it plots random noise. Verify that actual UDP packets are arriving even if a scatter plot appears.

- **VLC keeps waiting.** Check the destination `127.0.0.1:1234`, the receive URL `udp://@:1235` and the two separate VLC instances. Check for port conflicts.
- **The picture breaks up or stalls.** Check MPEG-TS encapsulation and VLC codec settings. Reduce the input video and audio bitrates first. Then verify the actual 10 MS/s rate, loopback level, gain, TX/RX events and constellation.
- **No distinct constellation clusters.** Check for data on `1236` and verify the RX/TX port mapping and RF loopback. Establish a baseline with the basic tone TX/RX example before restarting the video test.

### 3.5 Extended examples and device diagnostics

Build the extended examples with `ENABLE_EXAMPLE=ON`. The table lists key options specific to each program. Set frequency, sample rate, gain and masks as described in Section 3.2. Configure any device-specific modes according to the model documentation first. Some `-h` output describes older options. The table follows the argument parsers and call paths in this package.

| Program | Purpose | Key options and results |
| --- | --- | --- |
| `yunsdr_ss_txrx_time` | Timed TX, RX or both | `-r 0/1/2` selects TX, RX or both, respectively. `-T` specifies the lead in samples. Inspect the current device tick, TX/RX times and channel events. |
| `yunsdr_ss_tx_multiport` | Multichannel TX or continuous RX with periodic recording | `-M 0` selects TX, `-M 1` selects RX and `-i` specifies the waveform. For RX, `-n` sets recording duration in milliseconds, converted to blocks by the program. `-b` sets the interval in minutes. Filenames include time and channel suffixes. |
| `yunsdr_ss_tx_regular_multiport` | Periodically schedule TX/RX with the multiport API | `-c` and `-C` select channels. `-N` sets the block size and `-T` the lead in samples. Monitor TX/RX logs and timing during continuous operation. |
| `yunsdr_ss_tx_loop_zero` | Zero-copy TX/RX and cyclic TX | `-M 0/1` selects TX or RX. `-c` and `-C` are masks. Check `-N` against the device frame configuration and source. Follow the example's TX framing. |
| `yunsdr_ss_rate_zerocopy` | Measure zero-copy throughput by frame length | `-r 0/1/2` selects the direction. `-m` and `-M` set RX and TX frame lengths, respectively. `-c` and `-C` are bitmasks. `-n` sets the number of measurement rounds (default 21). |
| `yunsdr_ss_utc_gps` | Test GPS/UTC, PPS and device timestamps | `-a` selects the device. `-c`, `-C` and `-N` configure the test stream. Inspect UTC, GPS status and tick logs. The device must support the relevant clock source. |
| `yunsdr_ss_utc_gps_zerocopy` | Test GPS/UTC using raw frames | In addition to the device settings, use `-m` to set RX frame length. Compare PPS and timestamps from the firmware. TX frame length stays at the source default. The help text lists `-M`, but this version does not parse it. |
| `yunsdr_ss_trx_multiport_cali` | Transmit, receive and test phase correction | Enable both `ENABLE_COMLABS` and `ENABLE_EXAMPLE`. `-e` selects the correction mode defined in the source. `-v` provides compensation in the phase calculation. Use values from the model-specific calibration procedure. |
| `yunsdr_ss_commen` | Model-specific SYSREF control | `-a` selects the device. `-v` writes the SYSREF value through an extended command. Run only when the device documentation defines that value. |
| `yunsdr_ss_firmware_update` | Query flash or inspect and update a matching image | `-a` selects the address, `-info` queries information and `-f` specifies the firmware file. Follow the model-specific update procedure. For routine installation checks, run only `-h`. |

**Timed full-duplex example.** Change the first line to your extended examples directory. For RX only, use `-r 1`. The setting `-T 0` uses the default lead. Base any nonzero compensation on the measured delay. Press Ctrl+C to stop continuous operation.

Windows PowerShell

```powershell
Set-Location -LiteralPath 'C:\YunSDR\libyunsdr-26-01-00.1\sdk-win64\example\yunsdr_ss'
.\yunsdr_ss_txrx_time.exe -a 'pciex:0' -f 2400000000 -s 30720000 `
  -g 5 -G 65 -c 0x1 -C 0x1 -N 30720 -r 2 -T 0
```

Linux Bash

```bash
cd "$HOME/libyunsdr-26-01-00.1/build-linux/example"
export LD_LIBRARY_PATH="$PWD/../lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
./yunsdr_ss_txrx_time -a 'pciex:0' -f 2400000000 -s 30720000 \
  -g 5 -G 65 -c 0x1 -C 0x1 -N 30720 -r 2 -T 0
```

The archive includes `yunsdr_ss_pcies_multiport.c` and `yunsdr_ss_mrf16.c` as source files. This version disables them with `if(0)` in CMake. For PCIES hardware tests, use the two programs in [Section 3.3.1](#331-pcies-test-with-two-handles).

## 4. API reference

See the installed `include/yunsdr_api_ss.h` for complete declarations. The tables omit the common `yunsdr_` prefix. Sample conversion functions are listed by their full names.

### 4.1 Device lifetime, indexing and return values

| Function or parameter | Behavior |
| --- | --- |
| `open_device(url)`, `close_device(dev)` | Opening a device returns `YUNSDR_DESCRIPTOR *` on success or `NULL` on failure. Stop worker threads, close each valid handle once, then free the application's buffers. |
| `get_device_configuration(dev, &cfg)` | Retrieves the `DEV_CFG` topology code. Some link faults can still produce a return value of 0 with `NULLSubDevNULLRF` or a partial topology. Check both the return value and the code. |
| `get_model_version(dev, &version)` | Reads the device model and version field. Interpret it according to the model. |
| `get_firmware_version(dev, &version)` | The low 16 bits hold the FPGA version and the high 16 bits hold the ARM version. Record these separately from the host SDK version. |
| `set_log_level(level)` | Sets the library log level. Opening a device resets it to `LOG_LVL_INFO`. Adjust it again after the open succeeds. |
| `rf_id`, `dev_id` | Select the RF control target and the device or subdevice, respectively. The examples start at 0 for the first object. Verify offsets against the model's topology. |
| `RF_RX_CHANNEL`, `RF_TX_CHANNEL` | Standard single-channel calls use one-based channel enums. For example, `RX1_CHANNEL` equals 1. |
| `channel_mask`, `buffer[]` | In standard multiport calls, bit `i` selects local channel `i+1` and uses `buffer[i]`. For channels 1 and 3, use mask `0x5` with `buffer[0]` and `buffer[2]`. |
| Return values | Control and query calls typically return 0 on success and a negative value on failure. Standard sample calls return a sample count on success, per channel in the multiport examples. Depending on the backend, a short transfer can return `-EIO` or the actual count. Record the backend, arguments and library log when reporting failures. |

The application owns the stream buffers and must keep them valid until the call completes. The public header does not fully specify concurrency guarantees. Coordinate configuration and close operations with outstanding I/O. Start with one calling thread per direction and verify duplex and multi-handle concurrency on the target setup. Before each call, check for non-null pointers, a nonzero mask, supported channels, adequate buffer space and valid counts. Some paths dereference the supplied pointers directly.

### 4.2 RF configuration and device status

| Function group | Functions | Parameters and usage |
| --- | --- | --- |
| Capability queries | `get_sampling_freq_range`, `get_rx_freq_range`, `get_tx_freq_range`, `get_rx_gain_range`, `get_tx_gain_range` | Output parameters give the maximum first, then the minimum. Units are samples/s, Hz and dB. Check the discrete settings supported by your model within these ranges. |
| Center frequency | `set_rx_lo_freq`, `set_tx_lo_freq`, `get_rx_lo_freq`, `get_tx_lo_freq` | `uint64_t` in Hz |
| Sample rate | `set_rx_sampling_freq`, `set_tx_sampling_freq`, `get_tx_sampling_freq` | `uint32_t` in samples/s. This version's public header exposes a TX rate getter. Check the model documentation for how to verify the RX rate. |
| RF bandwidth | `set_rx_rf_bandwidth`, `set_tx_rf_bandwidth`, `get_rx_rf_bandwidth`, `get_tx_rf_bandwidth` | `uint32_t` in Hz. Set RF bandwidth and I/Q sample rate independently. |
| RX gain | `set/get_rx1_gain_control_mode`, `set/get_rx2_gain_control_mode`, `set/get_rx1_rf_gain`, `set/get_rx2_rf_gain` | Select `RF_GAIN_MGC`, `RF_GAIN_FASTATTACK_AGC` or `RF_GAIN_SLOWATTACK_AGC`. Manual gain is an `int32_t` value in dB. `rx1/rx2` identify paths under the selected `rf_id`. |
| TX attenuation and power | `set/get_tx1_attenuation`, `set/get_tx2_attenuation`, `set_tx1_abs_power`, `set_tx2_abs_power` | Attenuation is a `uint32_t` value in mdB. 1000 mdB = 1 dB. Verify absolute power units, steps and calibration for the model. |
| Clock and synchronization | `set_ref_clock`, `set_pps_select`, `do_mcs`, `enable_timestamp`, `read_timestamp` | Select an internal or external reference. PPS options are internal, GPS and external. MCS, PPS and clock switching support depend on firmware. |
| Channel events and status | `get_channel_event`, `get_rx1_rssi`, `get_rx2_rssi`, `get_fpga_temperature` | Events include TX/RX timeouts, TX underruns and RX overflows. Examples use one-based channel numbers. Check the firmware for counter reset behavior and RSSI and temperature units. |
| Position and UTC | `get_gps_status`, `get_utc`, `get_xyz` | Use on supported models. This package uses the `GPS_STATUS` layout with `USE_GPS_UBLOX` enabled and `TIME_24H` for UTC. Verify handling of western longitudes, southern latitudes and negative altitudes on the target firmware and hardware. |
| Device modes and buffering | `set_duplex_select`, `set_rx_ant_enable`, `set_trxsw_fpga_enable`, `tx_cyclic_enable`, `set_tx_cyclic_size`, `set/get_hwbuf_depth` | Product firmware defines behavior, units and valid settings. Follow the model-specific procedure to stop cyclic transmission. |
| Other device controls | `set_tx_lo_int_ext`, `set_rx_lo_int_ext`, `set_ext_lo_freq`, `set_vco_select`, `set_auxdac1`, `set_rx_fir_en_dis`, `set_tx_fir_en_dis` | External LO, calibration, auxiliary DAC and filter support vary by model. The argument to `set_auxdac1` is in mV. |
| Correction | `set_rxchannel_coef`, `set_txchannel_coef`, `set_rxchannel_ampcoef`, `set_txchannel_ampcoef`, `enable_rxchannel_corr`, `enable_txchannel_corr` | Verify coefficient formats and channel mapping. Apply amplitude correction only to channels supported by both the firmware and the implementation. |
| GPIO and extensions | `gpio_set_direction`, `gpio_write`, `gpio_read`, `get/set_rfchip_reg`, `get/set_extend_cmd` | Consult the model documentation for GPIO direction and values, RFIC register addresses and extended commands. |
| Flash image maintenance | `firmware_update` | Use the image and update mode specified for the device. See [extended examples and diagnostics](#35-extended-examples-and-device-diagnostics). |

In the table, `set/get_` stands for two functions with the prefixes `set_` and `get_`.

### 4.3 I/Q streaming

| Function | Parameters and behavior |
| --- | --- |
| `read_samples`, `write_samples` | Standard single-channel, single-buffer calls. In this package, the PCIEX implementations on Linux and Windows and the PCIES static library on Linux x86-64 return `-ENOSYS` for these calls. Use the standard multiport API with a single-channel mask. |
| `write_samples2` | Single-channel transmission with `flags`. Confirm backend support and parameter semantics before use. |
| `read_samples_multiport(dev, buffer, count, mask, &ts)` | Provide a separate buffer for each set bit. After a successful read, `ts` holds one device timestamp for the call. PCIEX takes it from the lowest selected channel. Pass a valid pointer and initialize the timestamp to 0 for ordinary acquisition. |
| `write_samples_multiport(dev, buffer, count, mask, ts, flags)` | `buffer[i]` points to data for local channel `i+1`. The `count` argument specifies complex samples per channel. The examples typically use `flags=0`. Supply a device tick for timed TX. The examples use `ts=0` when no explicit timing is requested. |
| `read/write_samples_zerocopy` | Transport-specific raw frames. The PCIEX test path takes a channel mask and a count of 32-bit words including frame headers. See Section 6. |
| `read/write_samples_multiport_Matlab`, `read/write_samples_multiport_Python` | A contiguous buffer holds IQ16 data one channel at a time in ascending order of set bits. The channel stride is `count` 32-bit words. `read_samples_multiport_Matlab2` also accepts a second handle and its associated pointer. |
| `dump_samples_multiport` | The library reads samples and writes one file per channel using standard single-channel RX. Verify backend support and file contents. With standard multiport RX and application-managed file writes, the application can track the actual returned count. |
| `float_to_int16`, `int16_to_float` | Convert scalar arrays using the specified scale. Length counts individual I and Q components. Explicit SIMD variants must match the build target, exported symbols and CPU features. |

For block transfers, distinguish errors (`rc < 0`), zero-length transfers (`rc == 0`), short transfers (`0 < rc < count`) and full transfers. If the backend defines positive values as valid sample counts, use `rc` to size file writes and advance pointers. Before retrying timed TX, check whether the previous request was partially submitted to avoid duplicate transmissions. For continuous streaming, check sample counts and device timestamps for gaps.

## 5. Software architecture

The application uses the same device handle for control requests and I/Q streaming. The host library selects backend functions through `YUNSDR_TRANSPORT`. PCIEX, PCIES and USB3 each manage their host interface and internal framing.

![The C API routes control and streaming requests through a device handle to PCIEX, PCIES or USB3. Drivers or libusb connect the host to the SDR firmware and FPGA.](assets/c-api-architecture.svg)

Open the device, read its capabilities and versions, configure RF and clocks, then allocate buffers. Monitor status while streaming. Stop worker threads before closing the handle.

## 6. I/Q format and data flow

### 6.1 Standard IQ16 buffers and files

On a little-endian host using the default IQ16 format, each complex sample consists of a signed `int16_t I` followed by a signed `int16_t Q`. Each channel stores samples in the order `I0 Q0 I1 Q1 …`.

| Quantity | Size |
| --- | --- |
| One complex sample | Two `int16_t` values, 4 bytes |
| `count=N` | At least `4N` bytes per channel |
| `K` channels with `N` samples each | `K` channel buffers with `4KN` bytes of total payload |
| `K` channels at sample rate `Fs` | `4 × Fs × K` B/s of payload per direction. Allow additional capacity for headers, alignment and transport overhead. |

Standard multiport RX returns one payload per channel. When writing raw IQ16 files, store the sample rate, channel, center frequency, timestamp and byte order separately. A raw file contains only the samples written. Some PCIEX or USB3 paths support `format:float`, which uses two `float` values per sample in the application buffer. Verify the backend, scaling and API combination separately.

![RX converts RF input to channel buffers through the ADC, downconversion, framing and host unpacking. TX frames channel data on the host and schedules it on the device before upconversion and the DAC.](assets/iq-stream-flow.svg)

### 6.2 Zero-copy transfers and raw frames

The public header specifies a 64-byte header to account for on zero-copy RX. The PCIEX example `yunsdr_ss_trx_multiport_zerocopy` also requires 4096-byte buffer alignment and passes the **total number of 32-bit words including headers** to the zero-copy API. Although the public declarations use channel enum types, this path interprets those arguments as masks. When the per-channel sample count `N` is divisible by `MTU`, the example allocates `K × (4N + 64 × N / MTU)` bytes. Raw frames include a channel identifier, sample count and timestamp. For other backends or firmware, check the applicable frame layout, alignment, padding and count semantics. Start with standard IQ16 as described in Section 6.1 when bringing up an application.

| PCIEX `YUNSDR_META_V2` byte offset | Field | Meaning |
| --- | --- | --- |
| 0–3 | `head` | Frame header marker |
| 4–5 | `nsamples` | Complex samples in this frame |
| 6, 7 | `port`, `flags` | Transport port index and flags |
| 8–15 | `timestamp_l`, `timestamp_h` | Low and high 32 bits of the 64-bit device tick |
| 16–63 | `padding[12]` | Reserved header space |
| 64 onward | `payload` | Sample payload |

This layout comes from the PCIEX implementation and zero-copy example in this package. A standard IQ16 file starts with the first I component. If a zero-copy file retains raw frames, unpack them according to the transport format before reading I/Q samples.

## 7. Timestamps, synchronization and troubleshooting

1. For devices that require synchronization, connect a common reference and PPS as specified for the model. Select the matching sources with `yunsdr_set_ref_clock` and `yunsdr_set_pps_select`, then call `yunsdr_enable_timestamp` according to the firmware procedure. Measure whether the device counters share the same starting instant.
2. Read the current device tick with `yunsdr_read_timestamp` or record the tick of the first sample returned by a successful read. For `yunsdr_ticksToTimeNs(ticks, rate)` and `yunsdr_timeNsToTicks(ns, rate)`, pass the actual device counter frequency in ticks/s as `rate`. The bundled timed examples use the I/Q sample rate for conversion. Verify that your firmware uses the same time base. Device ticks are relative to the start of the device counter.
3. For timed TX, calculate `target tick = current tick + lead time in ticks`. Verify the required lead time and waveform alignment under different loads. The RX timestamp pointer's role depends on the call and backend. Standard PCIEX multiport RX uses it for output only. Its incoming value does not schedule reception.
4. After the bundled TX/RX example runs successfully, compare the time and frequency domain results across channels using the same input. For continuous RX, use the device time base to check tick differences between adjacent blocks, missing samples and RX overflow events. In duplex mode, also monitor TX underruns and timeouts.

| Symptom | What to check |
| --- | --- |
| PowerShell cannot find `cmake` (`CommandNotFoundException`) | [Locate or install CMake](#check-cmake), verify `cmake.exe` and rerun configuration in the same window. |
| `open_device` returns `NULL` | Check the address prefix and index, the backends actually enabled by CMake, driver binding and device permissions, then the FPGA image and link status. |
| Missing `libyunsdr_ss.dll` or `libyunsdr_ss.so` | Check installation and runtime search paths, dependencies and architecture. Use matching headers and libraries for the SDK configuration and the application. |
| Windows linker error for `extract_subsystem_id` | Enable both PCIES and PCIEX, rebuild and check that the bundled `libpcies.lib` matches the target architecture. |
| USB3-only link fails on `yunsdr_firmware_update_init` or `yunsdr_firmware_update_deinit` | Configure with `-DENABLE_FIRMWARE=OFF` and rebuild. |
| Communications build cannot find `PKG_CHECK_MODULES` | Set `CMAKE_PROJECT_INCLUDE` as shown in the [communications build instructions](#341-build-the-communications-examples) to load PkgConfig during project initialization. |
| `-ENOSYS` or `-EINVAL` | Check backend support for the call, masks, buffers, block size and alignment. For a single channel on standard PCIEX, use `multiport` with one bit set. |
| TX/RX timeouts, short transfers or `-EIO` | Try fewer channels and a supported sample rate. Inspect actual sample counts, DMA or USB link status, channel events and how quickly the application consumes data. |
| Unexpected file size | Check sample counts versus bytes, channel filenames, short-read handling, binary file modes and whether frame headers were included. |
| Timestamp gaps or misaligned channels | Check the reference, PPS and firmware counter initialization sequence. Verify the sample rate and time base, then compare first-sample ticks and a known signal from a common source. |

[Compatibility matrix](compatibility.md) · [IQX8400 Rev1.1 integration](devices/iqx8400.md)
