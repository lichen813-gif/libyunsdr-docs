# 27.01.00.3 RDMA 接口与使用说明

**简体中文** · [English](en/rdma.md) | [文档首页](../README.md) · [构建安装](build-27.md) · [主机调优](rdma-performance.md) · [Y750S 验证](devices/y750s.md)

适用 Linux x86-64 RDMA 版、Y750S R5h FULL SR128。标准收发使用 `yunsdr_api_ss.h`。板型查询、数字回环选择和预绑定使用可选的 `yunsdr_uc.h`。

> **默认 `YUC_TAP=0` 连接真实射频。** 本页联机例程只用于 TAP1 数字回环。先独占设备，确认镜像、接线、输出保护和空闲状态。R5h 在 TAP1 将外部 DAC 数据置零。数字回环结果不能证明模拟端口完全隔离。

## 1. 检查链路和 GID

将 `SDK` 设为安装根目录的绝对路径。本版使用 `mlx5_0` 端口 1，板端地址 `192.168.100.20`，控制 UDP 49000，数据 RoCEv2 UDP 4791。`rdma:0` 选择该后端。`YUC_GID=3` 是示例和默认值，必须按实际表项核对。

```bash
: "${SDK:?Set SDK to the absolute installation path}"
export YUC_GID=3
port=/sys/class/infiniband/mlx5_0/ports/1
rdma link show
ibv_devices
ibv_devinfo -d mlx5_0 -i 1
cat "$port/state" "$port/rate" "$port/link_layer"
for g in "$port"/gids/*; do
    i=$(basename "$g")
    printf '%s %s %s %s\n' "$i" "$(cat "$g")" "$(cat "$port/gid_attrs/types/$i")" "$(cat "$port/gid_attrs/ndevs/$i")"
done
ip -br addr
ip route get 192.168.100.20
ulimit -l
ldd "$SDK/lib/libyunsdr_ss.so"
```

端口应为 ACTIVE、Ethernet，`ibv_devinfo` 显示 `active_mtu: 4096`。选用 IPv4 映射的 RoCE v2 GID，核对 GID 所属网口、源地址和路由。以太网路径要能承载相应帧长。检查用户对 `/dev/infiniband/uverbs*` 的权限和锁页额度。

## 2. 配置 mlx5 provider

Ubuntu 22.04 可使用 `rdma-core ibverbs-providers ibverbs-utils libibverbs1 libusb-1.0-0`。优先配套安装系统的 verbs 库与 provider，避免混用另一套 OFED。若 `rdma link` 可见但 `ibv_devices` 枚举为空，设备可能在第一条板端命令之前就返回 `ENODEV`。

```bash
ldconfig -p | grep -E 'libibverbs|libmlx5'
ls /etc/libibverbs.d/
dpkg -L ibverbs-providers | grep -E 'mlx5.*(driver|so)'
ibv_devices
```

**仅适用于匹配的私有运行库。** 验收环境没有 `/etc/libibverbs.d`。确认本机 libibverbs 要求 `libmlx5-rdmav34.so`，且同套 `libmlx5.so.1` 就是可注册的 provider 后，可在独立 shell 设置 `DEPS` 为这两项库所在的绝对目录。其他 ABI 应安装对应 provider，不要通过改后缀强制加载。

```bash
: "${DEPS:?Set DEPS to the matched verbs directory}"
test -r "$DEPS/libibverbs.so.1" && test -r "$DEPS/libmlx5.so.1" || exit 1
provider=$(mktemp -d) || exit 1
ln -s "$DEPS/libmlx5.so.1" "$provider/libmlx5-rdmav34.so" || exit 1
export IBV_DRIVERS=mlx5
export LD_LIBRARY_PATH="$provider:$SDK/lib:$DEPS"
ibv_devices
ibv_devinfo -d mlx5_0 -i 1
```

验证 `mlx5_0` 可枚举并能查询端口。仍失败时先查实际库版本和加载路径。该方案只在当前 shell 生效，结束后退出即可。若使用系统 provider，跳过该临时配置。

## 3. 设备串和 API

| 参数或调用 | 约定 |
| --- | --- |
| `rdma:0,nsamples_recv_frame:7680` | 兼容 `uc:0`。RX MTU 以每路复点计，正数、16 的倍数且在板端范围内。每次 read 的点数为 RX MTU 的正整数倍。 |
| `,txmtu:30720` | 别名 `,nsamples_send_frame:30720`。二选一。范围 64～65504 点，协商变长后默认 65504。SDK 对超长写入分帧。 |
| `yunsdr_uc_capabilities`、`yunsdr_uc_board` | 分别查询板型及通道能力、当前采样率和 TAP 等状态。 |
| `yunsdr_uc_set_tap(dev, 1)` | 在建流前选数字回环，或打开前设置 `YUC_TAP=1`。已建流时先停止和关闭再换模式。 |
| `yunsdr_read_samples_multiport(dev, buf, n, mask, &ts)` | 每路一个缓冲区，返回本次首个样点的时标。读得过快时等待新数据，停读后检查 GAP 和时标连续性。 |
| `yunsdr_write_samples_multiport(dev, buf, n, mask, ts, flags)` | 每路 n 点，时间戳单位为样点。常用 IQ16 每点 4 字节。读写成功都应返回 n，短读写须处理。 |
| `yunsdr_uc_prepare_burst(dev, tx_mask, rx_mask)` | 可选。配置与时间戳操作成功后、业务前预绑定时突发资源，不自动 START。方向掩码为 0 则省略该方向，失败后关闭句柄。 |

读写按需建立，单向不必调用另一方向，也不用指定 BOTH。每个方向同时只用一个数据线程。掩码 bit0 对应第一路。`-c 0x3 -C 0x1` 为 1T2R，`-c 0xf -C 0xf` 为 4T4R。应用 MTU 与网卡的 4096 **字节**不同。一个 TX 帧有一个 64 字节 META，可分多个最多 16384 字节的 WRITE，末段按 64 字节补齐，填充不计为有效点。

在 `YUC_TAP=1` 下，以下 C 函数只打开、查询和关闭，不启动收发。正式建流时还要核实 OPEN W6 bit15 与所用方向 BEGIN W14 bit0 均为 1。仅看 accepted 能力位无法判断运行模式。

```c
#include <stdint.h>
#include "yunsdr_api_ss.h"
#include "yunsdr_uc.h"

int check_tap1(void)
{
    YUNSDR_DESCRIPTOR *dev =
        yunsdr_open_device("rdma:0,nsamples_recv_frame:7680");
    if (!dev) return -1;
    yuc_capabilities cap = {0};
    yuc_board board = {0};
    int rc = yunsdr_uc_capabilities(dev, &cap);
    if (rc == 0) rc = yunsdr_uc_board(dev, &board);
    if (rc == 0 && (cap.model != 0x7505 || cap.channels != 4 ||
                    board.tap != 1)) rc = -1;
    int close_rc = yunsdr_close_device(dev);
    return rc ? rc : close_rc;
}
```

## 4. 三种发送流程

- **连续发送**。首次普通写入 `ts=0, flags=0` 选择 STREAM，后续零时标连续播。断供时补零并记欠载，恢复后继续。单设备有限轮次的 `rate` 在最后一次满长写后立即调用一次 `yunsdr_tx_cyclic_enable(dev, 0, 0)` 排空 TX，RX 可继续。不要加载旧的 `lastwrite.so`。
- **定时突发**。首次非零绝对时标需 4 点对齐，至少预留 500 µs，冷启动还需建流余量。仅已协商 TX_SUB4 且同代 BURST 首次 START 成功后，后续绝对时标可精确到单点。相邻写入可从上笔起点加有效长度开始，避免重叠、迟到及 64 位加法溢出。
- **主机循环发送**。将 `yunsdr_tx_cyclic_enable` 置 1，写波形和首时标，再置 3。3→1 暂停并保留缓存，按应用要求复位并重新启用时间戳，再置 3 从头重播。置 0 清空，重新置 1 可换装。同一方向的模式切换应先结束原会话。

## 5. TAP1 运行示例

将 `SRC` 设为 **SDK 源码包**解压根目录，包含 `tools/make_iq.py`。设置 `SDK`、核对 GID 和端口，确保本地反馈端口 46692 空闲。程序在新工作目录生成文件。`-G 65 -g 0` 在本配对中对应 TX 衰减 25 dB、K=32768 和 RX 增益 0 dB，切勿套用到实际射频。

```bash
set -eu
: "${SRC:?Set SRC to the root of the SDK source archive}"
: "${SDK:?Set SDK to the absolute installation path}"
export YUC_TAP=1 YUNSDR_UC_BIND_TRACE=1
export YUC_CTRL_PORT=46692
export YUNSDR_UC_FB_BUSY_US=25
APP="$SDK/tests/yunsdr_ss"
ADDR='rdma:0,nsamples_recv_frame:7680'
work=$(mktemp -d)
cd "$work"
python3 "$SRC/tools/make_iq.py" 30720 burst.iq
python3 "$SRC/tools/make_iq.py" 61440 stream.iq
"$APP/yunsdr_ss_txrx_multiport" -a "$ADDR" -s 30720000 -N 30720 \
  -c 0xf -C 0xf -T 100 -G 65 -g 0 -i burst.iq >mp100.log 2>&1
for ch in 0 1 2 3; do cmp burst.iq "rx_iq_samples_ch${ch}.dat"; done
```

指定 `-i` 时文件完整复点数覆盖 `-N`。`-T 100` 提前 100 点发零，提交 30820 点。有效波形从第 9 次读的首时标加 153600 点开始，正好落在第 14 帧。`cmp` 逐路检查落盘结果。可换成 `-T 0`、`-T 500`，每场独立保存文件。去掉 `-i` 改用单音时不要执行文件波形的 `cmp`。

完成[性能配置](rdma-performance.md)后，在同一 shell 中先执行短测。

```bash
"$APP/yunsdr_ss_rate" -a "$ADDR" -s 491520000 -N 61440 \
  -c 0xf -C 0xf -r 2 -n 3 -T 0 -G 65 -g 0 -i stream.iq >rate3.log 2>&1
grep -E 'uc_bind stage=open|uc_stat[78]|uc_rx_summary|UC_TX_DRAIN|uc_close' rate3.log
```

`-r 0/1/2` 分别为只发、只收、双向。`-n` 是轮数。短测通过后才改用 `-n 121`，另测 `-s 245760000`，每场使用新日志名。确认仅一次 `UC_TX_DRAIN` 且 `rc=0`，再核对最终欠载、迟到、溢出、GAP 和关闭状态。异常时保存首错与原始证据，停止后续测试。示例未加载实验室保护工具，操作者应按设备要求复核并恢复低输出。
