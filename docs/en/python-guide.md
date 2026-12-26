# libyunsdr Python Development Guide

[简体中文](../python-guide.md) · **English** | [Documentation home](../../README.md)

> **27.01.00.3** · See [Python bindings](build-27.md) for the matching CPython version and import test. The [RDMA verification](devices/y750s.md) used C programs. The examples below target the earlier SDK.

This guide covers SDK **`26.00.00.1`**. Get the matching examples, create a virtual environment for your operating system, copy the runtime files and run the scripts.

[Windows and Spyder](#21-windows-x64) · [Linux and Spyder](#22-linux-x86-64-and-aarch64) · [Run the examples](#3-run-the-examples) · [Results and screenshots](#4-results-and-screenshots) · [API and I/Q data](#5-api-and-iq-data) · [Troubleshooting](#6-troubleshooting)

## 1. Get the examples and runtime libraries

In the product downloads, select your device under **Python API basics and sample programs** and enter the product number when prompted. Extract the supplied archive (for example, `python_20260213.7z`) and open the directory containing `test_cofdm.py`, `cofdm_tx.py` and `cofdm_rx.py`. Available scripts depend on the package you received.

The offline OFDM example requires only Python and the script dependencies. For hardware examples, use matching prebuilt libraries or build them yourself. Match the SDK version, platform, architecture, CPython major and minor version and backend to the scripts. For example, `cp311` requires CPython 3.11. Use the Python wrapper, extension and C library from one build. Move older files with the same names out of the way before switching versions. [Build and output directories](c-api.md#23-build-the-c-library-and-python-bindings-on-windows-and-linux) · [Drivers and transports](c-api.md#21-get-the-sdk-and-drivers)

## 2. Set up the Python environment

### 2.1 Windows x64

#### 2.1.1 Create or reuse .venv-sdk

Install a 64-bit CPython version that matches the libraries and keep the Python Launcher installed. The example uses 3.11. Change the first path to your examples directory. Skip environment creation if a matching `.venv-sdk` already exists. Subsequent commands use relative paths and require no activation. [CPython 3.11.9 x64 installer](https://www.python.org/downloads/release/python-3119/)

```powershell
Set-Location -LiteralPath 'C:\YunSDR\python_20260213'
py -3.11 -m venv .venv-sdk
& .\.venv-sdk\Scripts\python.exe -m pip install numpy matplotlib ModulationPy
```

#### 2.1.2 Copy the runtime files

From the prebuilt package or your own `sdk-win64\bin\` directory, copy these files into the directory containing the `.py` script you plan to run, for example `C:\YunSDR\python_20260213`.

- `yunsdr_ss_api.py`
- `_yunsdr_ss_api.pyd`
- `libyunsdr_ss.dll`
- `libusb-1.0.dll` (required for USB3 builds)

If the files already came with the examples and are next to the scripts, proceed to Section 2.1.3 or 2.1.4. For the supplied MSVC binaries, follow the package instructions to install the [Microsoft Visual C++ v14 x64 runtime](https://aka.ms/vc14/vc_redist.x64.exe).

#### 2.1.3 Install and start Spyder

Run the commands in the examples directory. Use the first line to install Spyder on the first run. The second line opens a new instance with the current directory as its working directory. See [Installing Spyder with pip](https://docs.spyder-ide.org/current/installation.html#using-pip).

```powershell
& .\.venv-sdk\Scripts\python.exe -m pip install spyder
& .\.venv-sdk\Scripts\spyder.exe --new-instance --workdir . .\test_cofdm.py
```

Press **F5** in the editor to run a script, or set breakpoints and start from the **Debug** menu. Before debugging a script that calls libyunsdr, copy the libraries next to it as described in Section 2.1.2. If the console uses another interpreter, select the actual `.venv-sdk\Scripts\python.exe` path under **Preferences → Python interpreter** and restart the kernel. [Spyder interpreter settings](https://docs.spyder-ide.org/current/faq.html)

#### 2.1.4 Run Python examples in PowerShell

Run this command in the directory containing `.venv-sdk` and the scripts.

```powershell
& .\.venv-sdk\Scripts\python.exe .\test_cofdm.py
```

The offline simulation `test_cofdm.py` writes or overwrites `rf_data.bin` in the current directory. Close the Matplotlib window to see EVM, frequency offset and other results in the terminal. For hardware tests, copy the libraries as in Section 2.1.2 and replace the script name in the command. See [OFDM results](#4-results-and-screenshots).

### 2.2 Linux x86-64 and AArch64

These commands use Bash on Debian or Ubuntu with CPython 3.11. Check the architecture with `uname -m`. Replace `$HOME/python_20260213` with your examples directory.

<a name="pyenv"></a>

#### 2.2.1 Install pyenv and create venv311

1. To install CPython with pyenv, first install the dependencies for building Python itself. If a compatible CPython 3.11 is already installed, skip pyenv setup, run `python3.11 -m venv venv311` in the examples directory and then run the last line of step 3. If the system interpreter lacks `venv`, install the matching venv package for your distribution.

   ```bash
   sudo apt update
   sudo apt install build-essential git curl \
     libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev \
     libncurses-dev xz-utils tk-dev libffi-dev liblzma-dev
   ```

2. Set the pyenv installation directory. The default `$HOME/.pyenv` is under your home directory. You can change the first line to a writable absolute path such as `/data/lichen/pyenv`. Start with an empty directory for a new installation. For an existing installation, set the actual path and skip directory creation and cloning. [pyenv installation](https://github.com/pyenv/pyenv#installation)

   ```bash
   export PYENV_ROOT="$HOME/.pyenv"
   mkdir -p "$PYENV_ROOT"
   git clone https://github.com/pyenv/pyenv.git "$PYENV_ROOT"
   export PATH="$PYENV_ROOT/bin:$PATH"
   ```

3. Create `venv311` in the examples directory. For bindings built for another CPython version, substitute that version below and use the corresponding environment path in subsequent commands.

   ```bash
   cd "$HOME/python_20260213"
   pyenv install -s 3.11.9
   PYENV_VERSION=3.11.9 pyenv exec python -m venv venv311
   ./venv311/bin/python -m pip install numpy matplotlib ModulationPy
   ```

   To use `pyenv` in new terminals, add both `export` lines from the installation step to `~/.bashrc`. You can run the existing virtual environment directly with `./venv311/bin/python`.

#### 2.2.2 Copy the runtime files

From the matching prebuilt package or your own `build-linux/lib/` directory, copy these files into the directory containing the script.

- `yunsdr_ss_api.py`
- `_yunsdr_ss_api.so`
- `libyunsdr_ss.so`

If the USB3 build depends on system libusb, install `libusb-1.0-0` on Debian or Ubuntu. Before running hardware examples, execute the following in the script directory so the dynamic loader can locate the C library there. Start Python or Spyder in the same terminal.

```bash
export LD_LIBRARY_PATH="$PWD${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

#### 2.2.3 Debug in Spyder using venv311

Open a terminal on a Linux desktop and switch to the examples directory. Install Spyder on the first run, then launch it and open the example. See [Installing Spyder with pip](https://docs.spyder-ide.org/current/installation.html#using-pip).

```bash
./venv311/bin/python -m pip install spyder
./venv311/bin/spyder --new-instance --workdir . ./test_cofdm.py
```

Press **F5** in the editor to run the script. To debug, set breakpoints in the line number margin and use the **Debug** menu. If the kernel uses another interpreter, select the actual path to `venv311/bin/python` under **Preferences → Python interpreter** and restart the kernel. For examples that require SciPy, run `./venv311/bin/python -m pip install scipy`. [Debugging in Spyder](https://docs.spyder-ide.org/current/panes/debugging.html)

Before debugging hardware examples, copy the libraries and set `LD_LIBRARY_PATH` as described in Section 2.2.2. Start Spyder in the same terminal. Graphical debugging on AArch64 requires compatible Qt dependencies. [Linux drivers and device access](c-api.md#linux-device-drivers)

#### 2.2.4 Run Python examples in Bash

Run the following in the directory containing `venv311` and the scripts. The offline OFDM example runs without loading the SDK or connecting a device. For hardware examples, first prepare the bindings and library path as described in Section 2.2.2, then substitute the script name.

```bash
./venv311/bin/python ./test_cofdm.py
```

## 3. Run the examples

Start in the examples directory. Run `test_cofdm.py` first to check Python, the dependencies and the plotting environment. See the commands for [Windows](#214-run-python-examples-in-powershell) or [Linux](#224-run-python-examples-in-bash).

| Script | Purpose | What to inspect |
| --- | --- | --- |
| `test_cofdm.py` | Host-side OFDM modulation, noise injection, synchronization and demodulation | Check the plots for the correlation peak, constellation and spectrum. Read the frequency offset and EVM in the terminal. |
| `yunsdr_tx_rxcyclic.py` | Cyclic TX/RX on hardware with a tone or wideband signal selected in the script | For a tone, the baseband peak and amplitude and phase per channel. For wideband signals, the synchronization peak, constellation and EVM. |
| `yunsdr_tx.py` | Standalone transmission | Terminal output and the spectrum on the receiving device |
| `coeff_calc.py`, `config_coeff.py` | Generate and apply phase compensation coefficients | Coefficient file and phase differences relative to the reference channel before and after compensation |
| `disable_coeff.py`, `calib_from_gps.py` | Disable or clear compensation, or perform reference calibration on supported models, respectively | Device status and measurements after calibration |

Before running hardware examples, copy the libraries for your platform. Check the device address, RF type, center frequency, sample rate, block size per channel and channel mask in the script. Before transmitting, set up a wired loopback with attenuation as specified for the board. Verify one channel first. The following commands launch the cyclic TX/RX script.

Windows PowerShell

```powershell
& .\.venv-sdk\Scripts\python.exe .\yunsdr_tx_rxcyclic.py
```

Linux Bash

```bash
export LD_LIBRARY_PATH="$PWD${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
./venv311/bin/python ./yunsdr_tx_rxcyclic.py
```

In Spyder, open the same script, set the working directory to the script directory and press **F5**. For continuous operation, press Ctrl+C in the terminal or stop the current run in Spyder. Follow the example's shutdown sequence to stop transmission and close the device.

For RX phase calibration, feed the channels with a tone from a common source. Save the phase differences in the cyclic TX/RX example. Generate coefficients at the same frequency with `coeff_calc.py`, then select and apply the corresponding file with `config_coeff.py`. Rerun the cyclic example and compare phase differences. When changing frequency, repeat measurements as required for the model.

## 4. Results and screenshots

These screenshots come from the original tests in the YunSDR Python guide. The traces and readings reflect those test configurations. When running with `venv311` and Spyder, compare the correlation peaks, constellation patterns, spectral peaks and channel phases in the corresponding plots. Record the device, sample rate, center frequency and reference clock for your own measurements.

### Offline OFDM

Run `test_cofdm.py` and inspect the correlation peak, demodulated constellation and occupied bandwidth. Close the plot window to see EVM and frequency offset statistics in the terminal. The script writes or overwrites `rf_data.bin` in the current directory. EVM measures the deviation of demodulated symbols from their ideal constellation points. Frequency offset estimates the carrier frequency error.

![Offline OFDM correlation peak, waveform, constellation and spectrum](../assets/python-tests/ofdm-offline.png)

### Tone and wideband loopback

For a tone, inspect the I/Q trajectory and compare the main spectral peak with the configured tone offset. The FFT typically shows frequency relative to the RX center frequency. Add the RX center frequency to obtain the RF frequency.

![Tone loopback time series, I/Q trajectory, power spectrum and amplitude](../assets/python-tests/tone-loopback.png)

For a wideband signal, inspect the synchronization peak, demodulated constellation and occupied bandwidth. Check frequency offset and EVM in the console.

![Wideband loopback correlation peak, channel response, constellation and spectrum](../assets/python-tests/wideband-loopback.png)

### Results after phase calibration

For the tone test, use a common input and compare the phase readings at the main peak across channels. Capture again after compensation and check the residual phase differences against your project limits.

![Multichannel power spectra, amplitudes and console phase readings after tone calibration](../assets/python-tests/tone-phase-aligned.png)

For the wideband test, inspect each channel's demodulated output and record channel phase, frequency offset and EVM after calibration.

![Synchronization peak, channel response, constellation, spectrum and EVM after wideband phase calibration](../assets/python-tests/wideband-phase-aligned.png)

## 5. API and I/Q data

| Call | Behavior |
| --- | --- |
| `yunsdr_open_device(url)` / `yunsdr_close_device(dev)` | Opening a device returns a handle on success or `None` on failure. Close a valid handle in a `finally` block. |
| `yunsdr_get_model_version(dev)`, `yunsdr_get_firmware_version(dev)` | Unpack the result as `rc, value`. The low 16 bits of the firmware value hold the FPGA version and the high 16 bits hold the ARM version. |
| `yunsdr_read_timestamp(dev, dev_id)` | Unpack as `rc, tick`. The device configuration determines the time base. |
| `yunsdr_read_samples_multiport_Python(dev, buf, count, mask, 0)` | Unpack as `nread, tick`. The call writes I/Q data to `buf`. The last argument initializes the timestamp. Use `0` for ordinary reception. |
| `yunsdr_write_samples_multiport_Python(dev, buf, count, mask, tick, flags)` | Returns the number of samples written or a negative value. Standard examples use `flags=0`. For timed transmission, set `tick` to the scheduled time in device ticks. |

Query functions have individual SWIG signatures. For example, this version of `yunsdr_get_device_configuration(dev, OUTPUT)` still requires a `DEV_CFG` pointer. Check the declarations in the `yunsdr_ss_api.py` generated by your build. Pass frequencies, sample rates, masks and sample counts as native Python `int` values, for example `int(30.72e6)`.

For standard IQ16, use a C-contiguous `np.int16` array of shape `(K, N, 2)`. Here, `K` is the number of set bits in the mask and `N` is the complex sample count per channel passed to the API. The last dimension contains I followed by Q. Pack channels in ascending bit order. For mask `0x5`, array rows 0 and 1 correspond to local channels 1 and 3. Each channel requires `4N` bytes. The RX array must be writable. Check the buffer length, contiguity and format because the wrapper passes the Python buffer address directly to C.

In this version, the buffer typemap acquires a `Py_buffer` without calling `PyBuffer_Release`. Before long continuous acquisitions, address the buffer lifetime issue in the wrapper for your SDK version and verify memory usage.

The examples pass frequency in Hz and sample rate in samples/s. TX attenuation is in mdB. Verify channel mapping and supported cyclic modes for your model and firmware. The returned device tick marks the start of a sample block. Use the actual counter frequency for time conversion. [C API reference](c-api.md#4-api-reference)

## 6. Troubleshooting

| Symptom | What to check |
| --- | --- |
| `No module named 'yunsdr_ss_api'` | Use the examples' virtual environment. Check that `yunsdr_ss_api.py` and the matching `.pyd` or `.so` file are in the script directory. |
| `DLL load failed` on Windows or `cannot open shared object file` on Linux | Check the CPython major and minor version, host architecture and matching `libyunsdr_ss` library next to the extension. Check the libusb shared library for USB3. On Linux, run `ldd` in the test terminal. |
| Spyder and the terminal use different interpreter or SDK paths | Use `.venv-sdk` in the script directory on Windows or `venv311` on Linux. For hardware scripts, check the SDK files there and set `LD_LIBRARY_PATH` on Linux. Inspect `sys.executable` and `api.__file__` for the actual paths. Restart the kernel after changing interpreters. |
| No plot window in Spyder on Linux | Check that the session has a graphical desktop and verify the Qt graphics backend. For a Qt platform plugin load failure, check the distribution's graphics dependencies indicated by the terminal error. |
| `None` handle or device open failure | Check the address prefix, enabled SDK backends, host driver and permissions. Verify the same device with the [basic C tests](c-api.md#basic-tests) first. |
| Unexpected sample count or misplaced channels | Check the mask, `int16` array type, contiguity and per-channel count. Mask `0x5` requires two contiguous channel blocks in ascending order of set bits. |
| Unexpected spectral peak or phase | Check the actual RX sample rate, I/Q order, center frequency, reference clock and common-source loopback. Check for overload or a weak input. |
