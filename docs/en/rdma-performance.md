# Linux RDMA CPU affinity and performance tuning

[简体中文](../rdma-performance.md) · **English** | [Documentation home](../../README.md) · [RDMA operation](rdma.md) · [Measured results](devices/y750s.md)

## 1. Estimate throughput and buffering

Each IQ16 complex sample occupies four bytes. For four channels multiply the per-channel sample rate by 4 × 4. Check TX and RX separately in full duplex. The figures below exclude protocol headers and control traffic.

| MS/s per channel | Payload Gbit/s per direction | MiB/s per direction | 61440 samples per write | 47 occupied slots in steady state |
| ---: | ---: | ---: | ---: | ---: |
| 245.76 | 31.457 | 3750 | 250 µs | 733.33–749.93 µs |
| 491.52 | 62.915 | 7500 | 125 µs | 366.67–374.97 µs |

R5h provides 47 credits after negotiating 48 slots. At the default TX MTU, 61440 samples plus a 64-byte META header occupy 16 slots. The last slot holds only 16 samples. A full window can include two or three such tails. Startup may have only 16 slots prefilled, leaving less time. Separate queued host data, in-flight transfers and playable samples on the board.

## 2. Select CPUs

```bash
lscpu -e=CPU,CORE,SOCKET,NODE,ONLINE
grep Cpus_allowed_list /proc/self/status
cat /sys/class/infiniband/mlx5_0/device/numa_node
cat /sys/class/infiniband/mlx5_0/device/local_cpulist
grep -i mlx5 /proc/interrupts
ulimit -l
ulimit -e
```

Prefer distinct physical cores on the NIC's NUMA node. Check PCIe topology if `numa_node=-1`. Inspect the allowed CPU set, container restrictions and SMT siblings. Adapt these assignments from the 32-logical-CPU validation host to your own topology.

| Thread | Example CPU | How to set it |
| --- | --- | --- |
| SDK TX / RX / FB | 10 / 12 / 11 | `YUNSDR_UC_POLL_CPUS` in that order |
| SDK monitor and heartbeat | 9 | `YUNSDR_UC_MONITOR_CPU` |
| Application main / writer / reader | 5 / 6 / 14 | Assigned by role in the validation harness |
| Control packet capture | 15 | Run capture separately with `taskset -c 15` |

## 3. Configure SDK threads

Set these before opening the device. Check CPU IDs and nice privileges first. If privileges are insufficient, unset `YUNSDR_UC_WORKER_NICE` and start with a low-rate functional test.

```bash
export YUNSDR_UC_SPLIT_FB=1
export YUNSDR_UC_POLL_CPUS=10,12,11
export YUNSDR_UC_MONITOR_CPU=9
export YUNSDR_UC_WORKER_NICE=16
export YUNSDR_UC_FB_BUSY_US=25
export YUNSDR_UC_BIND_TRACE=1
```

- `YUNSDR_UC_SPLIT_FB=1` runs a dedicated feedback thread. For comparison, combine feedback with TX using `YUNSDR_UC_SPLIT_FB=0` and `YUNSDR_UC_POLL_CPUS=10,12`. Use distinct CPU IDs. An unset list leaves the polling threads without explicit SDK pinning.
- `YUNSDR_UC_WORKER_NICE` accepts 0–19. A value of 16 requests nice −16. Zero leaves the priority unchanged. Check `uc_sched` for the result. The process needs a sufficient RLIMIT_NICE or scheduling privilege. Check the monitor separately. Real-time scheduling for the entire application is unnecessary.
- `YUNSDR_UC_FB_BUSY_US=25` requests SO_BUSY_POLL for 25 µs on the feedback socket. UC10.3 defaults to zero. Kernel and driver support varies. Successful open does not confirm the option took effect. Compare CPU usage and the longest feedback intervals.
- `YUC_CTRL_PORT` defaults to 0 for automatic allocation. A fixed feedback port helps inspect RSS, but queue mapping can change between hosts. Review `uc_bind stage=workers`, `uc_worker`, `uc_poll`, `uc_sched` and `uc_bind stage=tx_setup` for actual thread roles, CPUs, scheduling and window size.

**Configure application threads separately.** Only the validation harness interprets `YUNSDR_UC_TEST_CPUS`. The distributed `rate` and `multiport` programs ignore it. Custom applications can call `pthread_setaffinity_np` at thread initialization and verify placement with `pthread_getaffinity_np`. A process-wide CPU set does not guarantee one core per role.

## 4. Investigate intermittent stalls

In another terminal set `PID` to the target process ID and `IFACE` to the data interface associated with the GID. Compare NIC counters before and after the run.

```bash
ps -L -p "$PID" -o pid,tid,psr,cls,rtprio,ni,comm
for t in /proc/"$PID"/task/*; do taskset -pc "$(basename "$t")"; done
ethtool -c "$IFACE"
ethtool -x "$IFACE"
ethtool -S "$IFACE" | grep -Ei 'pause|discard|drop|error|miss|out_of_buffer'
```

| Symptom | Check first |
| --- | --- |
| TX queue gradually empties | Compare application production and playback consumption over equal intervals. Separate lock waits, slot reuse, copying and publication. Avoid logging or allocating on every write. |
| Host still has many queued writes | Correlate FB sequence, kernel receive time, user receive time, credit update, post and CQ completion. Capture timestamps can differ from wire times. |
| Several threads stall together | Inspect scheduling, wakeups, IRQ, NAPI, page faults, compaction and NUMA migration. Check the monitor and background services for CPU contention. |
| PAUSE counters increase | Consider duration, drops, queue depth and underflow together. A PAUSE count alone cannot establish a stream failure. |
| Counters increase only at shutdown | Check `UC_TX_DRAIN`, the last valid sample, STOP target, TRACK, FENCE, STAT7/8 and CLOSE. Preserve real shutdown events. |

Establish a baseline and change one setting at a time. Save original values and consider other services before changing port-wide coalescing, RSS, IRQ affinity or global memory policies. The validation run left these system settings unchanged.
