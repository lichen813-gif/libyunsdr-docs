# Linux RDMA 绑核与性能优化

**简体中文** · [English](en/rdma-performance.md) | [文档首页](../README.md) · [RDMA 使用](rdma.md) · [实测数据](devices/y750s.md)

## 1. 先算吞吐和缓存余量

按 IQ16，每个复点 4 字节。四通道单方向吞吐为每路采样率 × 4 × 4。全双工分别核对 TX、RX。下表仅含有效载荷，网络还要传输协议头和控制报文。

| 每路 MS/s | 每向有效 Gbit/s | 每向 MiB/s | 每次写 61440 点 | 47 槽稳态满窗 |
| ---: | ---: | ---: | ---: | ---: |
| 245.76 | 31.457 | 3750 | 250 µs | 733.33～749.93 µs |
| 491.52 | 62.915 | 7500 | 125 µs | 366.67～374.97 µs |

R5h 协商 48 槽后使用 47 个信用。默认 TX MTU 下，61440 点加 64 字节 META 占 16 槽，最后一槽只有 16 点。满窗可能含两至三个这样的短尾。首次预装可能只有 16 槽，起播余量会更小。主机待投、网络在途与板端可播放的数据要分开统计。

## 2. 选择 CPU

```bash
lscpu -e=CPU,CORE,SOCKET,NODE,ONLINE
grep Cpus_allowed_list /proc/self/status
cat /sys/class/infiniband/mlx5_0/device/numa_node
cat /sys/class/infiniband/mlx5_0/device/local_cpulist
grep -i mlx5 /proc/interrupts
ulimit -l
ulimit -e
```

优先选择网卡所在 NUMA 节点的不同物理核。`numa_node=-1` 时结合 PCIe 拓扑判断。检查允许的 CPU 集合、容器限制及 SMT 兄弟核。下面是 32 逻辑 CPU 验收机上的放置示例，其他主机按实际拓扑更换。

| 线程 | 示例 CPU | 设置方式 |
| --- | --- | --- |
| SDK TX / RX / FB | 10 / 12 / 11 | `YUNSDR_UC_POLL_CPUS`，按此顺序 |
| SDK 监控及心跳 | 9 | `YUNSDR_UC_MONITOR_CPU` |
| 应用主线程 / 写 / 读 | 5 / 6 / 14 | 验收辅助工具按线程角色指定 |
| 控制报文抓包 | 15 | 采集进程单独使用 `taskset -c 15` |

## 3. 设置 SDK 线程

开设备前设置。先核实 CPU 编号和 nice 权限。若权限不足，取消 `YUNSDR_UC_WORKER_NICE` 后先做低速功能检查。

```bash
export YUNSDR_UC_SPLIT_FB=1
export YUNSDR_UC_POLL_CPUS=10,12,11
export YUNSDR_UC_MONITOR_CPU=9
export YUNSDR_UC_WORKER_NICE=16
export YUNSDR_UC_FB_BUSY_US=25
export YUNSDR_UC_BIND_TRACE=1
```

- `YUNSDR_UC_SPLIT_FB=1` 使用独立反馈线程。合并对照可改为 `YUNSDR_UC_SPLIT_FB=0` 和 `YUNSDR_UC_POLL_CPUS=10,12`。不要重复 CPU 编号。未指定列表时 SDK 不显式固定这些轮询核。
- `YUNSDR_UC_WORKER_NICE` 接受 0～19。16 表示请求 nice −16，0 不改变优先级。用 `uc_sched` 核实返回值。需要进程具备相应的 RLIMIT_NICE 或调度权限。监控线程单独核对。无需为此把应用整体切换到实时调度。
- `YUNSDR_UC_FB_BUSY_US=25` 向反馈 socket 请求 25 µs 的 SO_BUSY_POLL。UC10.3 默认 0。驱动和内核支持情况不同，打开成功不代表设置生效。对比 CPU 占用和最长反馈间隔。
- `YUC_CTRL_PORT` 默认 0，由系统分配。固定反馈端口便于复查 RSS，换机后队列归属可能改变。查 `uc_bind stage=workers`、`uc_worker`、`uc_poll`、`uc_sched` 与 `uc_bind stage=tx_setup`，核实实际角色、核号、策略和窗口。

**应用线程另行设置。** `YUNSDR_UC_TEST_CPUS` 仅由验收辅助工具读取，发布版 `rate` 和 `multiport` 不解析它。自建应用可在线程初始化时使用 `pthread_setaffinity_np` 并以 `pthread_getaffinity_np` 回读。进程级 CPU 集合无法保证每个角色各占一个核。

## 4. 定位偶发停顿

在另一终端设置 `PID` 为待查进程号、`IFACE` 为 GID 对应的数据网口。对比测试前后的网卡计数。

```bash
ps -L -p "$PID" -o pid,tid,psr,cls,rtprio,ni,comm
for t in /proc/"$PID"/task/*; do taskset -pc "$(basename "$t")"; done
ethtool -c "$IFACE"
ethtool -x "$IFACE"
ethtool -S "$IFACE" | grep -Ei 'pause|discard|drop|error|miss|out_of_buffer'
```

| 现象 | 优先检查 |
| --- | --- |
| TX 队列逐渐耗尽 | 按窗口比较应用写入量和播放消耗，分开记录等锁、等可复用槽、复制和发布耗时。避免热路径打印和重复申请内存。 |
| 主机仍有大量待投数据 | 对齐 FB 序号、内核到包、应用取包、信用应用、post 与 CQ。抓包时标不等于线上时刻。 |
| 多线程同期停顿 | 查调度切出、唤醒、IRQ、NAPI、缺页、内存规整和 NUMA 迁移。注意监控线程与后台服务争核。 |
| PAUSE 计数增长 | 联合持续时间、丢包、队列水位与欠载分析。避免只根据 PAUSE 帧数判断业务失败。 |
| 仅退出时计数增加 | 核实 `UC_TX_DRAIN`、最后有效点、STOP 目标、TRACK、FENCE、STAT7/8 和 CLOSE。保留真实收尾事件。 |

先建立基线，每次只改一项。调整整口中断合并、RSS、IRQ 亲和性或系统内存策略前保存原值，评估同机其他服务。此次验收没有更改这些全局设置。
