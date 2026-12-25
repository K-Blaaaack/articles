---
title: "ThinkPad T480 定制精简内核：按用途裁剪与一次 NAT 误裁修正"
date: "2026-09-27T10:00:00+08:00"
draft: false
tags: ["内核", "CachyOS", "ThinkPad", "T480", "NAT", "精简内核", "编译"]
categories: ["技术笔记"]
summary: "ThinkPad T480 用的定制精简内核，按这台机器的实际用途裁剪，换用 CachyOS 官方配方重编后把早先误裁的 NAT 模块补了回来，透明代理恢复可用。附 docker -it 卡死大坑。"
---

我给 ThinkPad T480 用的是自己裁的**定制精简内核**，只留这台机器日常要用的东西，跟发行版通用内核的路子不一样。精简完确实干净，包也小，麻烦的是裁掉的每一项都得自己心里有数。

我就在这上面栽过跟头。早期精简配置的时候手快，把 NAT 相关的模块也一起勾掉了，当时完全没察觉。直到后来有天发现 [homevpn](/posts/homevpn/) 那条家里宽带出口不好使了，那条链路靠 `iptables` 的 `nat` 表做 TCP `REDIRECT` 转发。脚本一个字没动，规则列表里看也好好挂着，可流量就是不往隧道里走。

后来干脆换 CachyOS 官方配方重编了一遍。内核还是只伺候 T480 这一台机器，驱动和功能照样按用途精简，只是配置底子换成 CachyOS 调好的那套，编之前把 NAT 相关的选项逐个核对了一遍，确认全部保留。这么一换顺带把想要的性能组合也拿齐了：官方预编译包给的是 EEVDF + ThinLTO，BORE 变体又没开 LTO，凑不齐 **BORE + ThinLTO**，自己编就有了。

PKGBUILD 跟我那个[通用定制内核](/posts/custom-cachyos-kernel/)用的是同一套，改改选项和包名后缀就能出包。

## 一句话总览

> **BORE + Clang ThinLTO + x86-64-v3 + -O3 + HZ 1000 + full PREEMPT + BBR/BBR3 + IBT + BTF + zstd**

工程目录 `linux-cachyos-t480`，产物包 `linux-cachyos-t480`。

## 内核身份卡

| 项目 | 值 |
|---|---|
| 内核全名（`uname -r`） | `7.2.6-1-cachyos-T480-PE-KBkernel-cachy` |
| `uname -v` | `#1 SMP PREEMPT_DYNAMIC Wed, 23 Sep 2026 05:47:47 +0000` |
| 源码 | CachyOS/linux `cachyos-7.2.6-1`（Linux 7.2.6） |
| 编译器 | **clang 22.1.8 + LLD 22.1.8**（ThinLTO） |
| 构建身份 | `kb@R730`（`uname -v` 可见） |
| 构建机 | 编译服务器 R730（Docker 容器内构建） |
| 包 | `linux-cachyos-t480` 7.2.6-1 + `linux-cachyos-t480-headers` 7.2.6-1 |
| 产物 | `linux-cachyos-t480-7.2.6-1-x86_64.pkg.tar.zst`（≈29 MB）<br>`linux-cachyos-t480-headers-7.2.6-1-x86_64.pkg.tar.zst`（≈38 MB） |
| 产物位置 | 编译服务器 `/home/KBkernel-cachy/pkgs/`；工程 `/home/KBkernel-cachy/work/linux-cachyos-t480/` |
| 安装 | T480 于 2026-09-23 14:19（`pacman -U`），重启后为默认启动项 |

版本号还是 localversion 三段拼出来的。

```
-1                                      # pkgrel
-cachyos                                # pkgname
-T480-PE-KBkernel-cachy   # 自定义后缀（localversion.30-custom）
```

## 为什么专门给 T480 定制

1. **按 T480 实际用途精简**：只保留这台机器要用的驱动和功能，砍掉用不上的部分，不像官方通用内核那样什么都往里塞。
2. **修掉早先误裁的 NAT**：之前精简把 NAT 模块裁没了，透明代理和网关跟着瘫痪（homevpn `link home` 依赖 `nat` 表 REDIRECT）。这次换 CachyOS 配方重编，逐个确认 `nf_nat` / `iptable_nat` / `nft_nat` / `xt_nat` 和它们的依赖都在。
3. **拿到想要的性能组合**：跟着 CachyOS 配方用上 BORE 调度器 + ThinLTO + x86-64-v3 + `-O3`，官方现成的包里没有 **BORE + ThinLTO** 这一档。
4. **好维护**：跟通用定制内核共用一套 PKGBUILD，以后升版本不用维护两套脚本。

真正促使我返工的就是第 2 条，教训记在后文 **一次误裁的教训** 那一节。

## 关键配置（以构建后 `.config` 实证为准）

| 类别 | 关键项 | 值/说明 |
|---|---|---|
| 调度器 | `CONFIG_SCHED_BORE=y` | BORE，来自 PKGBUILD `_cpusched=bore` |
| LTO | `CONFIG_LTO_CLANG_THIN=y` | Clang ThinLTO，来自 `_use_llvm_lto=thin` |
| 微架构 | `CONFIG_X86_64_VERSION=3` | x86-64-v3，来自 `_processor_opt=generic_v3` |
| 优化等级 | `CONFIG_CC_OPTIMIZE_FOR_PERFORMANCE_O3=y` | `-O3`（CachyOS 默认体系） |
| 时钟 | `CONFIG_HZ=1000` | 1000Hz |
| 抢占 | `CONFIG_PREEMPT=y`（运行显示 PREEMPT_DYNAMIC） | full preempt |
| 拥塞控制 | `CONFIG_TCP_CONG_BBR=m`、`CONFIG_TCP_CONG_BBR3=m` | BBR + BBR3 |
| BTF | `CONFIG_DEBUG_INFO_BTF=y`（+`_MODULES=y`） | eBPF/bpftrace |
| 压缩 | `CONFIG_KERNEL_ZSTD=y`、`CONFIG_MODULE_COMPRESS_ZSTD=y`（ALL） | zstd 内核/模块 |
| NAT 相关模块 | `CONFIG_NF_NAT=m`、`CONFIG_NFT_NAT=m`、`CONFIG_NFT_MASQ=m`、`CONFIG_IP_NF_NAT=m`、`CONFIG_IP_NF_TARGET_MASQUERADE=m`、`CONFIG_NETFILTER_XT_NAT=m`、`CONFIG_NF_NAT_MASQUERADE=y`、`CONFIG_NF_NAT_REDIRECT=y`、`CONFIG_IP6_NF_NAT=m` 等 | 早期精简误裁，本次（CachyOS 配方）已修正保留 |
| Intel 无线 LAR | 补丁补回 iwlwifi `lar_disable` 参数 + 包内 `/usr/lib/modprobe.d/iwlwifi-lar.conf`（`options iwlwifi lar_disable=1`）| 承袭同套配方；无需按位置调整法规域 |

> 注：仓库里静态的 `config` 文件用的是 CachyOS 官方 BORE 基线；`SCHED_BORE` / `X86_64_VERSION=3` / ThinLTO 这几项是构建时 PKGBUILD 脚本写进最终配置里的，静态配置文件本身没手动改。

`CONFIG_NF_NAT_REDIRECT=y` 这一项直接关系到 homevpn 能不能通，`iptables -t nat` 里的 `REDIRECT --to-ports 12345` 全靠它撑着。少了它，`ss-redir` 那边一个包都收不到，`link home` 命令照常返回成功，代理却完全没动静。早期精简踩的就是这个坑（详见文末 **一次误裁的教训** 一节）。

## 构建工程与流程

工程放在编译服务器 `192.xxx.xxx.237`（走隧道过去）上的 `/home/KBkernel-cachy/work/linux-cachyos-t480/`。

```
work/linux-cachyos-t480/
├── PKGBUILD        # 选项：_cpusched=bore, _processor_opt=generic_v3, _use_llvm_lto=thin
├── config          # 官方 BORE 基线 config
├── src/            # cachyos-7.2.6-1 源码（构建后 .config 在此）
└── pkg/            # 构建中间产物
```

PKGBUILD 里要改的就下面这几行。

```bash
: "${_cpusched:=bore}"
: "${_processor_opt:=generic_v3}"
: "${_use_llvm_lto:=thin}"
: "${_use_lto_suffix:=no}"
: "${_use_gcc_suffix:=yes}"
...
echo "-T480-PE-KBkernel-cachy" > localversion.30-custom
export KBUILD_BUILD_USER=kb
export KBUILD_BUILD_HOST=R730
```

### 构建命令行与一个大坑

在 Docker 容器里跑 `makepkg`，开 `-j40` 并行，一次大概编 1 小时。

```bash
docker run --rm -w /build/work/linux-cachyos-t480 -e MAKEFLAGS=-j40 \
  -v /home/KBkernel-cachy:/build kbkernel-cachy-kbuild:latest makepkg -s --noconfirm
```

> ⚠️ **跑 makepkg 别加 `docker run -it`**，踩一次能坑你几个小时。

这个坑我得单独拎出来说。带上 `-it` 以后，容器里多了个交互式 TTY，`conf --syncconfig` 碰到新冒出来的配置符号（`(NEW)`）就会停下来等人敲回车。它也不报错，日志就定在那儿不动，我干瞪眼等过一两个小时，后台其实一直卡着。把 `-it` 去掉之后，stdin 落到 `/dev/null`，读到 EOF 自动取默认值，一口气就编完了。

构建日志放在 `/home/KBkernel-cachy/build-t480-0923-*.log`，编出来的包拷进 `pkgs/`。

## 安装与验证（T480 实测）

```bash
# 1. 安装（两包一起，hook 自动部署）
sudo pacman -U linux-cachyos-t480-7.2.6-1-x86_64.pkg.tar.zst \
               linux-cachyos-t480-headers-7.2.6-1-x86_64.pkg.tar.zst
#    → 包自带 hook 自动写 /boot/vmlinuz-linux-cachyos-t480 + initramfs + preset

# 2. 设为 GRUB 默认启动项
#    /etc/default/grub:
#    GRUB_TOP_LEVEL="/boot/vmlinuz-linux-cachyos-t480"
sudo grub-mkconfig -o /boot/grub/grub.cfg

# 3. 重启后验证
uname -r                                     # → 7.2.6-1-cachyos-T480-PE-KBkernel-cachy
cat /proc/version                            # → (kb@R730) (clang version 22.1.8, LLD 22.1.8)
iptables -t nat -L                           # → nat 表正常列出（NAT 框架可用）
ls /usr/lib/modules/$(uname -r)/kernel/net/netfilter/ | grep -E 'nf_nat|nft_nat|xt_nat'
ls /usr/lib/modules/$(uname -r)/kernel/net/ipv4/netfilter/ | grep iptable_nat
lsmod | grep nf_nat                          # → 已加载（xt_REDIRECT/nft_chain_nat 等在用）
```

2026-09-23 在 T480 上实测的结果：`uname -r` 对得上；`nf_nat` / `nft_nat` / `iptable_nat` / `xt_nat` / `nf_conntrack` 这几个 `.ko.zst` 都在；`nf_nat` 正常加载；`iptables -t nat` 能列出规则；homevpn 透明代理走 nat REDIRECT 跑了一遍，确实能用。

## 回滚方案

1. **改回启动项**：删掉 `GRUB_TOP_LEVEL`，或者把它指回 `/boot/vmlinuz-linux`（Arch 官方内核 `linux 7.2.6.arch2-1` 一直并存装着），再跑 `sudo grub-mkconfig -o /boot/grub/grub.cfg`
2. **卸载定制包**：`sudo pacman -R linux-cachyos-t480 linux-cachyos-t480-headers`
3. 想再装回来也方便，编译服务器 `pkgs/` 目录里一直留着打好的包

跟通用内核那边一样，官方内核我从来不删，出问题随时能退回去。

## 重新构建（未来改动后）

1. 上编译服务器改 `work/linux-cachyos-t480/PKGBUILD` 里的选项或 localversion，要调内核选项就改 `config`
2. 进 Docker 跑 `makepkg`（再提醒一遍，别加 `-it`）
3. 从 `pkgs/linux-cachyos-t480-*.pkg.tar.zst` 里拿出两个包，传到 T480
4. T480 上执行 `sudo pacman -U` 一起装这两个包，hook 会自己更新 initramfs，重启就生效（`GRUB_TOP_LEVEL` 指的还是原来那个路径，不用再动）

## 验证清单（一分钟快检）

```bash
uname -r                                   # 版本串含 T480-PE-KBkernel-cachy
zcat /proc/config.gz | grep -E 'SCHED_BORE|LTO_CLANG_THIN|X86_64_VERSION|HZ=1000'   # 若 IKCONFIG 开了
grep -E 'SCHED_BORE|LTO_CLANG_THIN|X86_64_VERSION|PREEMPT=|HZ=' \
     /home/KBkernel-cachy/work/linux-cachyos-t480/src/cachyos-7.2.6-1/.config   # 编译服务器上
sudo iptables -t nat -L >/dev/null && echo "NAT 框架 OK"
lsmod | grep -E 'nf_nat|nf_conntrack'
dmesg | grep -iE 'error|firmware' | tail   # 有无缺固件
```

## 一次误裁的教训

这次返工的起因完整记一遍，这个坑实在太容易重踩了。

**起因**：早先给 T480 精简内核时，我看着一批网络模块平时好像用不上，顺手全关了，NAT 相关的几个模块也在里面。

**症状**：homevpn 的 `link home`（家里宽带透明代理）悄没声地坏了，而且坏得很有迷惑性。

- `homevpn link home` 跑完返回成功，连个警告都没有
- `iptables -t nat -L HOMEVPN` 能看到规则确实挂进去了
- `ss-redir` 进程也活着，一直在跑
- 可浏览器查出口 IP，出来的还是家里宽带，压根没走隧道

脚本、规则、进程，单层拆开看样样正常。查了半天才发现，内核里连 `REDIRECT` 这个 target 都没编进去。

缺了对应模块，netfilter 挂规则时照样不吭声，只是数据包来了永远匹配不上。

**排查路径**：当时绕了远路，事后复盘其实三条命令就能定位。

```bash
sudo iptables -t nat -L >/dev/null && echo "NAT 框架 OK"   # 第一步就够定位
lsmod | grep -E 'nf_nat|nf_conntrack'
ls /usr/lib/modules/$(uname -r)/kernel/net/netfilter/ | grep -E 'nf_nat|nft_nat|xt_nat'
```

**修正**：换成 CachyOS 官方配方重编，编完逐项核对 NAT 相关的 `nf_nat` / `iptable_nat` / `nft_nat` / `xt_nat` 和依赖项都在，装上机器再实测一遍。

**教训**：

1. **精简内核时别顺手砍网络模块。** 网络栈里的依赖藏得深，`xt_*` / `nf_*` 这类看着不起眼的模块，说不定就顶着某个常用功能。
2. **命令返回成功，功能照样可能没生效。** netfilter 挂规则那一层不帮你检查模块在不在，规则列表好看没用，得看流量走没走。
3. **换内核固定跑一遍回归清单。** 我现在清单里必带 `iptables -t nat -L` 和 `lsmod | grep nf_nat`，敲一下两秒的事，省得半夜对着没反应的代理干瞪眼。

## 变更记录

| 日期 | 变更 |
|---|---|
| 2026-09-23 | 基于 CachyOS 配方构建 T480 精简内核（R730，clang 22.1.8 ThinLTO）、安装到 T480、重启验证通过（NAT 相关模块确认保留）；踩坑记录：docker `-it` 导致 syncconfig 卡死，去 `-it` 解决 |
| 2026-09-27 | 表述修正：内核定位写清为 **T480 定制精简内核（CachyOS 配方）**；NAT 相关表述写清为 **历史误裁，本次换 CachyOS 重编修正** |

T480 现在就跑着这个内核，`uname -r` 里那串后缀一直在，`iptables -t nat -L` 也正常。换完内核先花两秒跑下那两条检查，这习惯是拿一次深夜排查换回来的。

顺带提一句，这次编译能这么顺，多亏了编译服务器上那台 R730 和容器化的构建环境。那套环境后来又加了自动化，细节写在[《内核自动构建流水线：从计划任务到自动发布》](/posts/kernel-autobuild-pipeline/)里了。
