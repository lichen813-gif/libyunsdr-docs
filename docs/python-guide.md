# libyunsdr Python 开发指南

**简体中文** · [English](en/python-guide.md) | [文档首页](../README.md)

> **27.01.00.3** · 新版 CPython 版本和导入检查见[构建说明](build-27.md)。[RDMA 实板验证](devices/y750s.md)使用 C 测试程序。下列例程对应旧版 SDK。

适用 SDK 版本为 **`26.00.00.1`**。先取得配套例程，再按系统创建虚拟环境、放置运行库并运行脚本。

[Windows 环境与 Spyder](#21-windows-x64) · [Linux 环境与 Spyder](#22-linux-x86-64-与-aarch64) · [运行配套例程](#3-运行配套例程) · [结果与截图](#4-查看结果与测试截图) · [API 与 IQ 数据](#5-api-与-iq-数据) · [常见问题](#6-常见问题)

## 1. 获取例程和运行库

在产品资料的 **Python API基础和基础程序** 中选择对应产品并按提示填写产品编号。配套包如 `python_20260213.7z`，解压后进入含 `test_cofdm.py`、`cofdm_tx.py` 和 `cofdm_rx.py` 的目录。例程清单以收到的版本为准。

离线 OFDM 只用 Python 环境和例程依赖。联机例程可使用配套预编译库，也可用自己构建的库。选择与脚本相配的 SDK 版本、平台、架构、CPython 主次版本及后端。例如 `cp311` 需要 CPython 3.11。SDK 的封装、扩展和 C 库应取自同一次构建，换版本时先移走同名旧文件。[C API 的构建与输出位置](c-api.md#23-windows-和-linux-统一构建) · [设备驱动和传输后端](c-api.md#21-获取-sdk-和驱动)

<a name="2-使用预编译-python-绑定"></a>

## 2. 准备 Python 运行环境

### 2.1 Windows x64

<a name="23-windows-虚拟环境与-spyder"></a>
<a name="231-创建或复用-venv-sdk"></a>

#### 2.1.1 创建或复用 .venv-sdk

安装与库匹配的 64 位 CPython，并保留 Python Launcher。以下以 3.11 为例。把第一行路径改成实际例程目录。已有匹配的 `.venv-sdk` 时，跳过创建环境的命令。后续用相对路径启动，无需激活。[CPython 3.11.9 x64 安装包](https://www.python.org/downloads/release/python-3119/)

```powershell
Set-Location -LiteralPath 'C:\YunSDR\python_20260213'
py -3.11 -m venv .venv-sdk
& .\.venv-sdk\Scripts\python.exe -m pip install numpy matplotlib ModulationPy
```

<a name="213-直接使用预编译包"></a>

<a name="212-解压预编译库并验证导入"></a>

<a name="212-手动复制预编译库"></a>

#### 2.1.2 手动复制运行库

从配套预编译包或自己构建的 `sdk-win64\bin\` 中取出以下文件，复制到要运行的 `.py` 脚本所在目录，例如 `C:\YunSDR\python_20260213`。

- `yunsdr_ss_api.py`
- `_yunsdr_ss_api.pyd`
- `libyunsdr_ss.dll`
- `libusb-1.0.dll`（USB3 版需要）

文件随例程交付且已放在脚本旁时，直接用第 2.1.3 或 2.1.4 节的方式运行。使用配套 MSVC 运行文件时，按交付说明安装 Microsoft Visual C++ v14 x64 运行库。[VC++ x64 运行库](https://aka.ms/vc14/vc_redist.x64.exe)

<a name="232-安装并启动-spyder"></a>

#### 2.1.3 安装并启动 Spyder

在例程目录执行。首次使用时运行第一行安装 Spyder。第二行打开一个新实例，将工作目录设为当前目录。[Spyder 的 pip 安装说明](https://docs.spyder-ide.org/current/installation.html#using-pip)

```powershell
& .\.venv-sdk\Scripts\python.exe -m pip install spyder
& .\.venv-sdk\Scripts\spyder.exe --new-instance --workdir . .\test_cofdm.py
```

在编辑器按 **F5** 运行，或设置断点后从「调试」菜单启动。调试调用 libyunsdr 的程序前，先按第 2.1.2 节把库文件复制到脚本旁。若控制台使用了其他解释器，在「首选项 → Python 解释器」选实际的 `.venv-sdk\Scripts\python.exe`，然后重启内核。[Spyder 解释器配置](https://docs.spyder-ide.org/current/faq.html)

<a name="233-在-powershell-运行-python-例程"></a>

#### 2.1.4 在 PowerShell 运行 Python 例程

在 `.venv-sdk` 和脚本所在目录运行。

```powershell
& .\.venv-sdk\Scripts\python.exe .\test_cofdm.py
```

`test_cofdm.py` 是离线仿真。脚本会在当前目录写入或覆盖 `rf_data.bin`，关闭 Matplotlib 图窗后，终端会打印 EVM 和频偏等结果。运行联机例程时，先按第 2.1.2 节放好库，再替换命令中的脚本名。[OFDM 结果示例](#4-查看结果与测试截图)

### 2.2 Linux x86-64 与 AArch64

以下以 Debian/Ubuntu 和 Bash 为例。用 `uname -m` 核对架构。以下例程目录为 `$HOME/python_20260213`，运行前按实际路径修改。以 CPython 3.11 环境为例。

#### 2.2.1 安装 pyenv 并生成 venv311

1. 使用 pyenv 安装 CPython 时，先准备 Python 自身所需的构建依赖。已装有匹配的 CPython 3.11 时，可跳过本节的 pyenv 安装，在例程目录执行 `python3.11 -m venv venv311`，再运行第 3 步的最后一行。系统解释器提示缺少 `venv` 时，按发行版安装相同版本的 venv 软件包。

   ```bash
   sudo apt update
   sudo apt install build-essential git curl \
     libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev \
     libncurses-dev xz-utils tk-dev libffi-dev liblzma-dev
   ```

2. 设置 pyenv 的安装目录。默认 `$HOME/.pyenv` 位于当前用户主目录，也可把第一行改为有写权限的绝对路径，例如 `/data/lichen/pyenv`。新安装时目标目录应为空。已有 pyenv 时，设置实际路径并跳过创建目录和克隆。[pyenv 安装说明](https://github.com/pyenv/pyenv#installation)

   ```bash
   export PYENV_ROOT="$HOME/.pyenv"
   mkdir -p "$PYENV_ROOT"
   git clone https://github.com/pyenv/pyenv.git "$PYENV_ROOT"
   export PATH="$PYENV_ROOT/bin:$PATH"
   ```

3. 在例程目录创建 `venv311`。使用其他 CPython 版本的绑定时，替换下面的 Python 版本，并用对应环境的路径运行后续命令。

   ```bash
   cd "$HOME/python_20260213"
   pyenv install -s 3.11.9
   PYENV_VERSION=3.11.9 pyenv exec python -m venv venv311
   ./venv311/bin/python -m pip install numpy matplotlib ModulationPy
   ```

   要在新终端继续使用 `pyenv` 命令，可把安装时的两条 `export` 加到 `~/.bashrc`。运行已创建的虚拟环境时可直接用 `./venv311/bin/python`。

#### 2.2.2 手动复制运行库

从配套预编译包或自己构建的 `build-linux/lib/` 中取出以下文件，复制到要运行的脚本所在目录。

- `yunsdr_ss_api.py`
- `_yunsdr_ss_api.so`
- `libyunsdr_ss.so`

USB3 版如果依赖系统 libusb，在 Debian/Ubuntu 安装 `libusb-1.0-0`。运行联机例程前，在脚本所在目录执行一行，让动态加载器找到同目录的 C 库。随后在同一终端启动 Python 或 Spyder。

```bash
export LD_LIBRARY_PATH="$PWD${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

#### 2.2.3 从 venv311 启动 Spyder 调试

在 Linux 图形桌面的终端进入例程目录。首次使用时安装 Spyder，再启动并打开例程。[Spyder 的 pip 安装说明](https://docs.spyder-ide.org/current/installation.html#using-pip)

```bash
./venv311/bin/python -m pip install spyder
./venv311/bin/spyder --new-instance --workdir . ./test_cofdm.py
```

在编辑器按 **F5** 运行。在行号栏设置断点后，从「调试」菜单启动调试。若内核选择了其他解释器，在「首选项 → Python 解释器」选择 `venv311/bin/python` 的实际路径，再重启内核。其他例程用到 SciPy 时，执行 `./venv311/bin/python -m pip install scipy`。[Spyder 调试说明](https://docs.spyder-ide.org/current/panes/debugging.html)

调试联机例程时，先按第 2.2.2 节放置库文件并设置 `LD_LIBRARY_PATH`，再在同一终端启动 Spyder。AArch64 图形调试需要有匹配的 Qt 依赖。[Linux 驱动和设备访问](c-api.md#linux-设备驱动)

#### 2.2.4 在 Bash 运行 Python 例程

在 `venv311` 和脚本所在目录直接执行。离线 OFDM 无需加载 SDK 或连接设备。运行联机例程时，先按第 2.2.2 节准备绑定和库路径，再替换脚本名。

```bash
./venv311/bin/python ./test_cofdm.py
```

## 3. 运行配套例程

在例程目录开始。第一次先跑 `test_cofdm.py`，确认 Python、依赖和绘图环境可用。命令见 [Windows](#214-在-powershell-运行-python-例程) 和 [Linux](#224-在-bash-运行-python-例程)。

| 配套脚本 | 用途 | 运行后查看 |
| --- | --- | --- |
| `test_cofdm.py` | 主机端 OFDM 调制、加噪、同步与解调 | 相关峰、星座图、频谱，以及终端显示的频偏和 EVM |
| `yunsdr_tx_rxcyclic.py` | 联机循环收发，可按脚本配置选择单音或宽带信号 | 单音的基带主峰、各路幅度与相位，或宽带的同步峰、星座和 EVM |
| `yunsdr_tx.py` | 独立发射 | 脚本终端输出和接收设备上的频谱 |
| `coeff_calc.py`、`config_coeff.py` | 生成并应用相位补偿系数 | 系数文件、应用前后各路相对参考通道的相位差 |
| `disable_coeff.py`、`calib_from_gps.py` | 分别用于关闭或清除补偿、执行机型支持的参考校准 | 设备返回状态及校准后的测量结果 |

运行联机例程前，按所用平台复制库，在脚本中核对设备地址、射频类型、中心频率、采样率、每路块长和通道掩码。发送前按板卡要求连接带衰减器的有线回环，先验证一路。以循环收发为例，下面的命令直接运行配套脚本。

Windows PowerShell

```powershell
& .\.venv-sdk\Scripts\python.exe .\yunsdr_tx_rxcyclic.py
```

Linux Bash

```bash
export LD_LIBRARY_PATH="$PWD${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
./venv311/bin/python ./yunsdr_tx_rxcyclic.py
```

在 Spyder 中打开同一个脚本后按 **F5**。工作目录设为脚本目录。脚本持续运行时，从终端用 Ctrl+C 结束，或在 Spyder 中停止当前运行，并按例程的流程停止发射、关闭设备。

接收相位校准使用同源单音。先在循环收发例程中保存相位差，再用 `coeff_calc.py` 在同一频点生成系数，通过 `config_coeff.py` 选择对应的文件并应用。重新运行循环收发例程，比较各路相位差。跨频点使用时按机型规定重新测量。

<a name="73-测试截图"></a>

## 4. 查看结果与测试截图

以下截图来自 YunSDR 配套 Python 开发指南的原测试。图中波形和读数对应原测试配置。用 `venv311` 和 Spyder 运行时，可按相应图窗检查相关峰、星座分布、频谱主峰及通道相位。实测记录应注明设备、采样率、中心频率和参考时钟。

### 离线 OFDM

运行 `test_cofdm.py` 后检查相关峰、解调星座图和占用频带。关闭图窗后查看终端的 EVM、频偏等统计。脚本会在当前目录写入或覆盖 `rf_data.bin`。EVM 反映解调符号偏离理想星座点的程度，频偏是估计的载波频率误差。

![离线 OFDM 例程的相关峰、波形、星座图和频谱](assets/python-tests/ofdm-offline.png)

### 单音和宽带收发

单音测试查看 I/Q 轨迹和频谱主峰，并与设定的单音偏移核对。FFT 图中主峰通常以接收中心频率为基准显示，换算到射频频点时加上 RX 中心频率。

![单音收发的时域、I/Q 轨迹、功率谱和幅值](assets/python-tests/tone-loopback.png)

宽带测试检查同步峰、解调星座分布、占用频带及控制台的频偏和 EVM 输出。

![宽带收发的相关峰、信道响应、星座图和频谱](assets/python-tests/wideband-loopback.png)

### 相位校准后的结果

单音测试用同源输入比较各通道主峰处的相位读数。应用补偿后再次采集，按项目允许的残余相位差验收。

![单音相位校准后的多通道功率谱、幅值和控制台相位读数](assets/python-tests/tone-phase-aligned.png)

宽带测试检查各路解调结果，并结合通道相位、频偏与 EVM 记录校准后的表现。

![宽带相位校准后的同步峰、信道响应、星座图、频谱和 EVM 读数](assets/python-tests/wideband-phase-aligned.png)

## 5. API 与 IQ 数据

| 调用 | 行为 |
| --- | --- |
| `yunsdr_open_device(url)` / `yunsdr_close_device(dev)` | 打开成功返回设备句柄，失败返回 `None`。应用在 `finally` 中关闭有效句柄 |
| `yunsdr_get_model_version(dev)`、`yunsdr_get_firmware_version(dev)` | 解包为 `rc, value`。固件值的低 16 位是 FPGA，高 16 位是 ARM |
| `yunsdr_read_timestamp(dev, dev_id)` | 解包为 `rc, tick`。时间基准由当前设备配置决定 |
| `yunsdr_read_samples_multiport_Python(dev, buf, count, mask, 0)` | 解包为 `nread, tick`，I/Q 写入 `buf`。最后一个参数是时间戳的输入初值，常规接收用 `0` |
| `yunsdr_write_samples_multiport_Python(dev, buf, count, mask, tick, flags)` | 返回写入点数或负值，普通示例使用 `flags=0`。使用定时发射时，`tick` 取设备域的调度时间 |

查询接口有独立的 SWIG 签名，例如该版的 `yunsdr_get_device_configuration(dev, OUTPUT)` 仍需要 `DEV_CFG` 指针参数。以本次生成的 `yunsdr_ss_api.py` 的声明为准。频率、采样率、掩码和样点数传普通 Python `int`，例如 `int(30.72e6)`。

普通 IQ16 缓冲区使用 C 连续的 `np.int16` 数组，形状为 `(K, N, 2)`，其中 `K` 是掩码置位数，`N` 是传给 API 的每路复数样点数。最后一维依次是 I、Q。通道按掩码位升序紧密排列，例如 `0x5` 对应本地第 1、3 路，数组的第 0、1 行分别对应这两路。每路需要 `4N` 字节。RX 数组必须可写。用户需检查缓冲区长度、连续性和格式，当前包装层将 Python 缓冲区的地址直接传给 C。

本版 buffer typemap 取得 `Py_buffer` 后未调用 `PyBuffer_Release`。需要长期连续采集时，先在对应 SDK 版本处理包装层的缓冲区生命周期问题并验证内存占用。

例程中的频率以 Hz、采样率以样点/秒传给 API，TX 衰减以 mdB 表示。通道映射和支持的循环模式按机型及固件核对。设备返回的 tick 用于定位采样块的起点，换算时间使用实际计数器速率。[C API 函数参考](c-api.md#4-函数参考)

<a name="8-常见问题"></a>

## 6. 常见问题

| 现象 | 排查方法 |
| --- | --- |
| `No module named 'yunsdr_ss_api'` | 检查是否使用例程虚拟环境。确认 `yunsdr_ss_api.py` 和对应的 `.pyd` 或 `.so` 都在脚本目录中 |
| Windows `DLL load failed` 或 Linux `cannot open shared object file` | 检查 CPython 主次版本、系统架构和扩展旁的同版 `libyunsdr_ss`。USB3 检查 libusb 动态库。Linux 在测试终端用 `ldd` 核对 |
| Spyder 中的解释器或 SDK 路径与终端不同 | Windows 使用脚本目录的 `.venv-sdk`，Linux 使用 `venv311`。联机脚本还需核对同目录的 SDK 文件，Linux 需设置 `LD_LIBRARY_PATH`。用 `sys.executable` 和 `api.__file__` 检查实际路径，调整解释器后重启内核 |
| Linux 的 Spyder 图窗打不开 | 检查当前会话是否有图形桌面，再核对 Qt 图形后端选择。若启动终端提示 Qt 平台插件加载失败，按报错检查发行版的系统图形依赖 |
| `None` 句柄或设备打开失败 | 核对地址前缀、SDK 已启用的后端、主机驱动和访问权限。先用 [基础 C 测试](c-api.md#33-基础测试程序) 验证同一设备 |
| 样点数异常、通道错位 | 检查掩码、数组的 `int16` 类型与连续性，以及每路点数。`0x5` 需要两个连续的通道块，按掩码置位顺序存放 |
| 频谱频点或相位不符 | 确认 RX 实际采样率、I/Q 顺序、中心频率、参考时钟和同源回环。检查信号是否过载或输入太弱 |
