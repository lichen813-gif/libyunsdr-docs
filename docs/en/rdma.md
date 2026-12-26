# RDMA API and operation in 27.01.00.3

[简体中文](../rdma.md) · **English** | [Documentation home](../../README.md) · [Installation](build-27.md) · [Host tuning](rdma-performance.md) · [Y750S validation](devices/y750s.md)

This guide covers Linux x86-64 RDMA and Y750S R5h FULL SR128. Use `yunsdr_api_ss.h` for standard streaming. The optional `yunsdr_uc.h` provides board queries, digital loopback selection and prebinding.

> **The default `YUC_TAP=0` connects the physical RF path.** The hardware examples here use TAP1 digital loopback only. Obtain exclusive access and verify the image, cabling, output protection and idle state. R5h drives the external DAC data to zero in TAP1. Digital tests cannot establish complete analog isolation.

## 1. Check the link and GID

Set `SDK` to the absolute installation root. This build uses `mlx5_0` port 1 and board address `192.168.100.20`, with UDP 49000 for control and RoCEv2 UDP 4791 for data. `rdma:0` selects this backend. The example uses the default `YUC_GID=3`. Verify the actual index.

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

Check for ACTIVE, Ethernet and `active_mtu: 4096` in `ibv_devinfo`. Select an IPv4-mapped RoCE v2 GID. Check the associated network interface, source address and route. The Ethernet path must carry the corresponding frame size. Check permission to access `/dev/infiniband/uverbs*` and the locked-memory limit.

## 2. Configure the mlx5 provider

On Ubuntu 22.04, relevant packages include `rdma-core ibverbs-providers ibverbs-utils libibverbs1 libusb-1.0-0`. Prefer a matched distribution verbs stack and provider. Avoid mixing in a second OFED installation. When `rdma link` sees the NIC but `ibv_devices` lists none, opening the device can fail with `ENODEV` before the first board command.

```bash
ldconfig -p | grep -E 'libibverbs|libmlx5'
ls /etc/libibverbs.d/
dpkg -L ibverbs-providers | grep -E 'mlx5.*(driver|so)'
ibv_devices
```

**Only for a matching private runtime.** The validation environment lacked `/etc/libibverbs.d`. First confirm that libibverbs expects `libmlx5-rdmav34.so` and that the matching `libmlx5.so.1` implements the provider registration. In a separate shell set `DEPS` to the absolute directory containing both libraries. For other ABIs install the corresponding provider. Never rename an incompatible driver to force it to load.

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

Verify that `mlx5_0` appears and the port query succeeds. If enumeration still fails, check the library versions and actual loader paths. Exit the shell to discard the environment. Skip this temporary setup when the system provider works.

## 3. Device strings and API

| Parameter or call | Contract |
| --- | --- |
| `rdma:0,nsamples_recv_frame:7680` | `uc:0` is an alias. RX MTU counts complex samples per channel. Use a positive multiple of 16 supported by the board. Request a positive multiple of the RX MTU per read. |
| `,txmtu:30720` | Alias `,nsamples_send_frame:30720`. Use only one. Range 64–65504 samples, default 65504 with variable-length support. The SDK splits larger writes into frames. |
| `yunsdr_uc_capabilities` and `yunsdr_uc_board` | Query the model and channel capabilities, then settings such as the sample rate and TAP. |
| `yunsdr_uc_set_tap(dev, 1)` | Select digital loopback before binding, or set `YUC_TAP=1` before opening. Stop and close active sessions before changing mode. |
| `yunsdr_read_samples_multiport(dev, buf, n, mask, &ts)` | Supply one buffer per channel. The timestamp identifies the first sample. Reads wait for fresh data. Check GAP and timestamp continuity after a pause in reading. |
| `yunsdr_write_samples_multiport(dev, buf, n, mask, ts, flags)` | Pass n samples per channel. Timestamps count samples. IQ16 uses four bytes per complex sample. Both read and write must return n for a complete transfer. Handle short transfers. |
| `yunsdr_uc_prepare_burst(dev, tx_mask, rx_mask)` | Optional prebinding after configuration and timestamp setup, before data traffic. It does not issue START. A zero mask omits that direction. Close the handle on failure. |

Directions bind on demand. A one-way application can omit the unused call and does not need a BOTH setting. Use one data thread per direction. Bit 0 selects the first channel. `-c 0x3 -C 0x1` selects 1T2R and `-c 0xf -C 0xf` selects 4T4R. The NIC MTU is 4096 **bytes**. Each TX frame has one 64-byte META header and can span multiple WRITEs of up to 16384 bytes. The last fragment is padded to 64 bytes. Padding does not count as samples.

With `YUC_TAP=1`, this C function opens, queries and closes the device without streaming. When starting the stream, also verify OPEN W6 bit 15 and BEGIN W14 bit 0 for each selected direction. Both must be 1. The accepted capability mask alone cannot identify the active mode.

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

## 4. Three ways to transmit

- **Continuous streaming.** A first ordinary write with `ts=0, flags=0` selects STREAM. Subsequent zero timestamps continue playback. Starvation inserts zeros and increments the underflow count. Playback resumes when data arrives. In a finite single-device run, `rate` calls `yunsdr_tx_cyclic_enable(dev, 0, 0)` once after the final complete write to drain TX while RX may continue. Do not load the old `lastwrite.so`.
- **Timed bursts.** Align the first nonzero absolute timestamp to four samples. Allow at least 500 µs plus cold-start setup time. Subsequent absolute timestamps can use single-sample precision only after negotiating TX_SUB4 and successfully starting BURST in the same generation. The next adjacent write may start at the previous start plus its valid sample count. Avoid overlap, late submissions and 64-bit addition overflow.
- **Host cyclic playback.** Set `yunsdr_tx_cyclic_enable` to 1, load the waveform and initial timestamp, then set 3. Changing 3→1 pauses and retains the buffer. Reset and re-enable timestamps as required, then set 3 to restart from the beginning. Set 0 to clear and 1 to reload. End the existing session before switching the mode of a direction.

## 5. TAP1 examples

Set `SRC` to the extracted **SDK source** root containing `tools/make_iq.py`. Set `SDK`, verify the GID and confirm local feedback port 46692 is free. The example creates a fresh working directory. On this specific pairing, `-G 65 -g 0` means 25 dB TX attenuation, K=32768 and 0 dB RX gain. Do not reuse those settings on a live RF path.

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

With `-i` the file's complex sample count overrides `-N`. `-T 100` starts 100 samples early with zeros and submits 30820 samples. The payload starts 153600 samples after the start of read 9, exactly at frame 14. `cmp` checks each captured channel. Test `-T 0` and `-T 500` in separate directories. For the built-in tone, omit `-i` and skip the file-based `cmp` check.

After [tuning the host](rdma-performance.md), start with a short test in the same shell.

```bash
"$APP/yunsdr_ss_rate" -a "$ADDR" -s 491520000 -N 61440 \
  -c 0xf -C 0xf -r 2 -n 3 -T 0 -G 65 -g 0 -i stream.iq >rate3.log 2>&1
grep -E 'uc_bind stage=open|uc_stat[78]|uc_rx_summary|UC_TX_DRAIN|uc_close' rate3.log
```

`-r 0/1/2` selects TX only, RX only or simultaneous TX/RX. `-n` counts rounds. After the short test passes, use `-n 121` and then repeat at `-s 245760000` with separate log names. Expect one `UC_TX_DRAIN` with `rc=0`. Check final underflow, late, overflow, GAP and close status. On failure preserve the first error and original evidence and stop further tests. The examples omit the laboratory protection tools. Verify and restore the low-output settings for your device.
