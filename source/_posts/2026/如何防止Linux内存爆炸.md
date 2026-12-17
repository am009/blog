---
title: 如何防止Linux内存爆炸
date: 2026/08/20 11:11:12
categories:
- Dev
tags:
- Linux
---

如何防止Linux内存爆炸

<!-- more -->

### TL;DR

用 cgroup v2 和 systemd slice，把所有用户会话和 Docker 容器纳入同一个 user.slice 统一管控：默认把 user.slice 的 MemoryMax 设为物理内存减去预留，把 MemorySwapMax 设为 0，把 TasksMax 设为 100000；预留默认取「物理内存的 10%」和「4G 下限」中的较大值，再受 64G 上限约束；通过 user-.slice.d 给每个用户单独设 TasksMax=50000，system.slice 只设 MemoryMin=预留，不给系统服务设任务数上限，因为 Docker 迁移后那里只剩守护进程，把 Docker 的 cgroup-parent 设为 user.slice，并把 native.cgroupdriver=systemd 固定写入 daemon.json，让容器和用户共用同一份额度，配置写入 /etc/systemd/system/ 下的 drop-in，执行 systemctl daemon-reload 并用 set-property --runtime 让配置立即生效；另外，把任务上限调到 150000。任务上限的配置是为了防止进程数过多，比如fork bomb造成的卡顿。

## 核心参数与基础知识

### kernel

- vm.min_free_kbytes 这个参数定义了内存的“绝对底线”，即 min 水位线。它定义了系统为“原子性”内存分配等关键操作所强制保留的最低空闲内存量（KB）。这部分内存是普通进程无法占用的“安全线”。默认值：由系统根据总内存动态计算。
- vm.watermark_scale_factor: min、low、high 三个内存水位线中，这是调控 low 和 high 值的核心,直接决定了 kswapd 的启动时机。 
- vm.panic_on_oom 应急处置。不杀进程，直接触发 Kernel Panic 导致系统重启。设置 2 可在 OOM 发生时强制重启，虽然粗暴但能彻底避免卡死。1 是有条件的恐慌，体现在对 NUMA（非统一内存访问）架构只有某个特定内存节点耗尽了，此时不会重启
- vm.oom_kill_allocating_task 设置为 1 可让系统在内存紧张时直接杀死触发此次 OOM 的进程，可以避免昂贵的全局进程扫描，但可能杀死并非内存占用最多的进程。
    - /proc/[pid]/oom_adj 或 /proc/[pid]/oom_score_adj：用于调整单个进程的 OOM 得分，影响其被 OOM Killer 选中的优先级。
- vm.overcommit_memory：源头的“准入”机制，决定了是否批准一个内存申请。
    - 默认0，启发式使用，允许一定程度的过量使用
    - 1 (总是过量使用)，直到物理内存和交换空间真正耗尽，极易触发OOM。
    - 设置 2 时,内核将总承诺内存（Committed_AS） 与一个硬性限制 CommitLimit 进行比较，只有在不超过限制时才允许分配。
        - CommitLimit = 交换分区总大小 + (vm.overcommit_ratio / 100) * 物理内存总量。
        - 也可通过 vm.overcommit_kbytes 直接以 KB 为单位设置。
        - vm.overcommit_ratio：当 overcommit_memory=2 时生效，定义物理内存的百分比。
        - vm.overcommit_kbytes：当 overcommit_memory=2 时生效，定义物理内存的绝对值（KB）。
        - /proc/meminfo 中的 CommitLimit 与 Committed_AS：前者是当前允许的超用上限，后者是系统目前已承诺的内存量。

### systemd

新的参数大多依赖于 cgroup v2（统一层级）cgroup v1 的 MemoryLimit= 参数已被 MemoryMax= 取代。

- MemoryMin：硬性内存保护。它定义了 cgroup 的“内存下限”。当 cgroup 内存使用低于此值时，内核绝不会回收其内存。这为关键服务提供了强力的内存保障。
- MemoryLow：软性内存保护。它定义了 cgroup 的“内存低水位”。当内存使用低于此值时，内核会尽量不回收其内存；只有在所有“未受保护”的 cgroup 内存都被回收后，才可能回收此内存。它提供的是尽力而为的保护。
    - DefaultMemoryMin= / DefaultMemoryLow=：这两个参数分别与 MemoryMin= 和 MemoryLow= 语义相同，但作用是为其子单元设置默认的内存保护值。若子单元未显式设置，将继承此默认值。
- MemoryHigh=：内存节流阈值。这是 cgroup v2 引入的“内存高水位”。当内存使用超过此值时，内核会积极尝试回收并强力限制（throttle）该 cgroup 内进程的内存分配。它像一个“软限制”，允许短时超过，但会施加压力迫使其降下来。
- MemoryMax=：内存绝对硬限制。这是 cgroup 的“内存上限”。一旦 cgroup 总内存使用达到此值，内核将立即触发 OOM（内存不足） Killer 来终止该 cgroup 内的进程以释放内存。这是一个绝不能逾越的红线，是 MemoryLimit= 的替代者。
- MemorySwapMax=：交换空间硬性限制。它限制了该 cgroup 可以使用交换空间（swap） 的最大值。达到此限制后，将无法再使用交换空间。
- MemoryAccounting=：内存使用量统计开关。设为 true 时，会开启 cgroup 的内存使用统计。这是许多其他内存限制参数生效的前提。

#### systemd 的 Slice 层次结构

slice 是 systemd 用来对进程进行层次化资源管理的单位。其树形结构的根是 -.slice。在它之下，主要有三个默认的顶级 slice：

- system.slice：放置所有系统级服务，如 sshd.service、cron.service 等。
- user.slice：放置所有用户会话（由 systemd-logind 管理）。
- machine.slice：放置虚拟机和容器（由 systemd-machined 管理）。

```
-.slice (根)
├─ system.slice
│  ├─ sshd.service
│  ├─ crond.service
│  └─ ...
├─ user.slice
│  ├─ user-1000.slice
│  │  ├─ session-1.scope
│  │  └─ user@1000.service
│  └─ user-1001.slice
└─ machine.slice
   └─ ...
```

用户会话的归属，关键在于其登录会话和用户服务是放在 user.slice 下的。

- 会话与用户服务：当用户通过 SSH 登录时，systemd-logind 会为其创建一个 scope 单元（如 session-1.scope）和一个用户服务（如 user@1000.service），它们都位于 user-{UID}.slice 下。
- sshd 守护进程 vs. 用户会话：
    - sshd 主进程：作为系统服务，始终位于 system.slice/sshd.service 下。
    - 用户登录 Shell：sshd 为处理用户登录而创建的子进程（如 bash），则会被移动到 user.slice 下对应的会话 scope 中。在较新版本的 systemd（从 v205 开始）中，会被放入一个专属子 slice：system-sshd.slice。

- 查看所有 cgroup 树：`systemd-cgtop`
- 查看特定服务：`systemctl status sshd` 或 `cat /proc/self/cgroup`
- 查看用户会话：`loginctl` 和 `loginctl show-user <用户名>`

### 其他

对内存进行压力测试：
```
stress --vm 1 --vm-bytes 90%
```

## 测试配置（失败）

设置vm.oom_kill_allocating_task=1，vm.overcommit_memory=2，设置vm.overcommit_ratio等于85%，内存爆炸时，会出现以下情况：

```
root123@a100:~/server-management$ htop
-bash: fork: Cannot allocate memory
root123@a100:~/server-management$ btop
-bash: fork: Cannot allocate memory
root123@a100:~/server-management$ ps
-bash: fork: Cannot allocate memory
root123@a100:~/server-management$ htop
-bash: fork: Cannot allocate memory
```

无法知道该kill谁，不让fork，甚至无法kill。

## earlyoom 配置（失败）

apt 安装earlyoom

```
sudo apt install earlyoom
```
编辑配置文件 `/etc/default/earlyoom`
```
EARLYOOM_ARGS="-r 3600 -M 3145728,2097152 -s 100,100"
```
其中 `-r 3600` 表示每小时打印内存报告。其中`-M 3145728,2097152` 表示在剩下3GB内存时开始sigterm，剩下2GB内存的时候开始sigkill杀进程。`-s 100,100`表示忽略swap的阈值。

在我们实验室的服务器实测下，还是经常出现内存爆炸、服务器无响应、长时间不可用的情况。

## 最终成功的思路

如果 OOM 在内核默认的时候触发，那个时候已经来不及了，其实就是让 OOM 尽早触发就行了。Memory max其实走的还是oom的逻辑，因此采取这个memory max的思路。服务器我们组一般都是512G及以上，服务器持续可用才是痛点。一旦服务器没有响应，就需要手动处理，甚至线下去机房，极其耗费时间精力，而且也会中断现有的任务。为了让服务器能够及时从内存爆炸中恢复，预留个比如16~32G内存是绝对非常值的。

思路就是在内存还剩下 16~32G 的时候，直接通过 memory max 的限制触发 OOM。因此只需要把这个限制设置到user.slice里就行了。

> 用 cgroup v2 和 systemd slice，把所有用户会话和 Docker 容器纳入同一个 user.slice 统一管控：默认把 user.slice 的 MemoryMax 设为物理内存减去预留，把 MemorySwapMax 设为 0，把 TasksMax 设为 100000；预留默认取「物理内存的 10%」和「4G 下限」中的较大值，再受 64G 上限约束；通过 user-.slice.d 给每个用户单独设 TasksMax=50000，system.slice 只设 MemoryMin=预留，不给系统服务设任务数上限，因为 Docker 迁移后那里只剩守护进程，把 Docker 的 cgroup-parent 设为 user.slice，并把 native.cgroupdriver=systemd 固定写入 daemon.json，让容器和用户共用同一份额度，配置写入 /etc/systemd/system/ 下的 drop-in，执行 systemctl daemon-reload 并用 set-property --runtime 让配置立即生效；另外，把任务上限调到 150000。任务上限的配置是为了防止进程数过多，比如fork bomb造成的卡顿。

从源头防止单个用户或容器把整机内存吃光而触发全局 OOM、系统卡死以及 SSH 连不上。`MemoryMax` 是硬性上限，超出时内核会在对应 cgroup 内回收内存或杀掉进程，不会拖垮整台机器；不限制 swap 会导致匿名页被换出到磁盘、I/O 被占满，而设成 0 可以避免这种抖动。给 `system.slice` 设 `MemoryMin` 能保证 sshd、journald、dockerd 这些守护进程的内存不被回收，用户侧再忙也能登录处理。`TasksMax` 的“每用户 + 总量”双层限制则能挡住 fork 容器或线程数量爆炸，避免 PID 和调度资源被耗尽。Docker 容器并入 `user.slice` 后，容器和用户共享同一份可回收额度，不再存在“容器把预留吃光后无人兜底”的缺口；同时把 cgroup driver 固定成 systemd 能防止将来默认值变化导致 `cgroup-parent` 悄悄失效。由于 `MemoryMax` 是上限而非分区，空闲额度系统仍可正常使用，不会浪费内存；三台机器又是按实测占用留了余量，因此不会一上来就误触发。