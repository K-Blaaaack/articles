---
title: "自编译 CachyOS 内核：BORE + ThinLTO + x86-64-v3 + 关闭 Intel 无线 LAR"
date: "2026-09-26T15:00:00+08:00"
draft: false
tags: ["内核", "CachyOS", "Arch Linux", "BORE", "ThinLTO", "编译"]
categories: ["技术笔记"]
summary: "基于 CachyOS 官方内核源码自编译专属内核，组合 BORE + Clang ThinLTO + x86-64-v3，并关掉 Intel 无线 LAR。记录定制清单、构建流程、踩坑记录与部署回退方法。"
---

Arch 系想换个性能向的内核，最省事的就是直接装 CachyOS 官方包。但官方成品就两个组合：主配方的 EEVDF + ThinLTO，以及 BORE 变体的 BORE + 无 LTO（GCC）。我想要的 **BORE + Clang ThinLTO + x86-64-v3 + 关闭 Intel 无线 LAR** 凑不到一块儿，官方仓库里翻遍也没有。

干脆自己编。基于 CachyOS 官方内核源码改，项目代号 **`KBkernel-cachy`**。

这篇把完整配方、构建步骤、部署方法和踩过的坑都记下来。主要写给以后接手的人、未来的我自己，还有来帮忙维护的 AI 助手看，争取五分钟内能照着上手，不用再去翻旧脚本和聊天记录重新摸一遍。

## 一句话总览

> **BORE + Clang ThinLTO + x86-64-v3 + 关闭 Intel 无线 LAR + K-Black 品牌**

## 内核身份卡

| 项目 | 值 |
|---|---|
| 内核全名（`uname -r`） | `7.2.9-2-KBkernel-cachy` |
| 包 | `linux-kbkernel-cachy` 7.2.9-2 + `-headers` 7.2.9-2 |
| 源码 | CachyOS/linux release `cachyos-7.2.9-2`（Linux 7.2.9） |
| 编译器 | clang 23.1.1 + ld.lld（ThinLTO） |
| 构建 | 编译服务器 R730（Docker 容器内，`-j40`，约 35 分钟） |
| 构建日期 | 2026-10-09 |
| 发布 | GitHub `K-Blaaaack/KBkernel-cachy`（Release `v7.2.9-2`） |

版本号后半截由 localversion 的两段文件拼出来：

```
-2                          # pkgrel（随上游 tagrel 同步）
-KBkernel-cachy             # pkgbase 后缀
```

构建身份里写死了 `KBUILD_BUILD_USER=kb`、`KBUILD_BUILD_HOST=R730`，时间戳取真实北京时间，所以 `cat` 一下 `/proc/version` 括号里显示的是 `(kb@R730)`。想确认当前机器跑的是哪个内核，看 `uname -r` 尾巴有没有 `-KBkernel-cachy` 最直观。

## 定制清单（相对官方）

跟官方包相比，真正改动的就下面这几项：

| # | 项目 | 官方值 | 我们的值 | 实现位置 |
|---|---|---|---|---|
| 1 | 调度器 | 主:EEVDF / BORE变体:BORE | **BORE** | PKGBUILD `_cpusched:=bore` |
| 2 | LTO | 主:ThinLTO / BORE变体:无 | **ThinLTO** | `_use_llvm_lto:=thin` |
| 3 | CPU 指令集 | native（跟随编译机） | **generic_v3** | `_processor_opt:=generic_v3` |
| 4 | Intel 无线 LAR | 启用 | **关闭**（`lar_disable=1`） | 补丁补回 `lar_disable` 参数 + 包内 `/usr/lib/modprobe.d/iwlwifi-lar.conf` |
| 5 | 包名后缀 | cachyos | `-KBkernel-cachy` | `_pkgsuffix` |
| 6 | 构建身份 | cachyos | `kb` / `R730`（时间戳北京时间） | `export KBUILD_BUILD_*` |
| 7 | 下载源 | GitHub 直连 | **ghfast.top 加速** | `_patchsource`、`source` |
| 8 | nvidia 版本变量 | 615.71.09 | 610.57.04（未启用，无影响） | `_nv_ver` |

这些都对应 PKGBUILD 顶部的选项行，以后想调参数，改这几行就行：

```bash
: "${_cpusched:=bore}"
: "${_processor_opt:=generic_v3}"
: "${_use_llvm_lto:=thin}"
: "${_use_lto_suffix:=no}"
: "${_use_gcc_suffix:=yes}"
```

第 3 项 CPU 指令集得解释一下。官方的 `native` 跟着编译机的 CPU 走，而我的编译机是一台服务器，`native` 编出来的二进制拿到别的机器上未必能跑。锁成 `generic_v3`（x86-64-v3）以后，只要是 Haswell 之后的机器都能用，编出来的包可以随便拷到别的机器装，往云服务器上推同一套包也不用担心指令集问题。

## 关闭 Intel 无线 LAR

**目的**：把 iwlwifi 的 **LAR（Location Aware Regulatory，定位感知法规域）** 关掉，让无线驱动直接采用网卡固件/EEPROM 里的法规域，不跟着位置动态调整。

**踩坑**：一开始我以为这事很简单，只在包里放了个 modprobe 配置文件：

```
/usr/lib/modprobe.d/iwlwifi-lar.conf
    options iwlwifi lar_disable=1
```

装完重启一看，**根本没生效**。去翻上游源码才发现，iwlwifi 早就把这个 `lar_disable` 参数**删掉了**。`options iwlwifi lar_disable=1` 传给驱动，驱动只报一句未知参数警告，然后直接忽略。

**解决办法就是打补丁，把参数补回内核源码**。补丁打在 `prepare()` 里，动三处地方：

- `iwlwifi/iwl-modparams.h`：往 `struct iwl_mod_params` 里加回 `bool lar_disable;`
- `iwlwifi/iwl-drv.c`：重新注册 `module_param_named(lar_disable, iwlwifi_mod_params.lar_disable, …)`
- `iwlwifi/mvm/mvm.h`：在 `iwl_mvm_is_lar_supported()` 里加一句 `if (iwlwifi_mod_params.lar_disable) return false;`，注意放在变量声明之后，躲开内核的 `-Wdeclaration-after-statement` 警告

把这三处补上，modprobe.d 里的 `lar_disable=1` 才真正有人接收。补丁本身写进了重放式合并脚本里，每次合并上游 PKGBUILD 时自动注入 `prepare()`，上游再怎么更新也不会把补丁弄丢。

编译完可以用这两条命令验证：

```bash
modinfo iwlwifi | grep lar_disable
# 期望：parm: lar_disable:disable LAR functionality (default: N) (bool)
tar -xOf linux-kbkernel-cachy-<ver>-x86_64.pkg.tar.zst usr/lib/modprobe.d/iwlwifi-lar.conf
# 期望：options iwlwifi lar_disable=1
```

> ⚠️ 硬件边界：这套办法只对 **mvm 路径（WiFi6 及更早）** 管用。WiFi7 新卡走的是 **mld 驱动**，里面的 `iwl_mld_hw_verify_preconditions()` 硬性要求 LAR 开启（`WARN_ON(!lar_enabled)`），这个参数对它没效果。

## 这些全是官方默认配置，别记成定制项

下面这些经常被误当成我们的定制，其实全是 CachyOS 官方默认就开的：

`-O3`、`HZ=1000`、full tickless（`NO_HZ_FULL`）、`PREEMPT full`、`THP always`、BBR/BBR3、sched-ext（`SCHED_CLASS_EXT=y`）、IBT、BTF、模块签名、zstd 模块压缩、`MIN_BASE_SLICE_NS=1600000`。

我们用的 `config` 文件跟官方 BORE 变体 config **逐字节一致**。构建时脚本往里写 `SCHED_BORE=y` 和 `X86_64_VERSION=3`，是 PKGBUILD 里那些选项自动带出来的结果，没有手改过 config。

拉一张表跟官方两个变体对比一下更清楚：

| 项目 | 官方主配方 | 官方 BORE 变体 | 我们的 |
|---|---|---|---|
| 调度器 | EEVDF | BORE | **BORE** |
| LTO | ThinLTO | 无（GCC） | **ThinLTO** |
| CPU | native | native | **v3** |
| Intel 无线 LAR | 开 | 开 | **关闭** |
| 配置基线 | — | 官方 BORE config | **同官方 BORE config** |

## 构建环境

编译机是 `R730`（192.xxx.xxx.237/24，静态 IP，netplan 配网），日常使用账号 `kb`。

构建根目录在 `/home/KBkernel-cachy/`（就在系统盘，脚本也搁这儿）：

- `NEXT-STEP.sh`：编译入口脚本
- `pkgs/`：编好的包输出到这里
- `srcs/`：源码 tarball、补丁和签名文件
- `work/linux-kbkernel-cachy/`：放 `PKGBUILD` 和 `config` 的工作目录

Docker 镜像叫 `kbkernel-cachy-kbuild:latest`，里面配好了这些：

- 用户 `kb`（uid 1000），WorkDir 设为 `/build/work/linux-kbkernel-cachy`
- `/home/builder/.makepkg.conf` 里写了 `PACKAGER="K-Black <aa1231951@outlook.com>"`、`PKGDEST=/build/pkgs`、`SRCDEST=/build/srcs`

上游补丁源走 ghfast 加速，地址是 `https://ghfast.top/https://raw.githubusercontent.com/cachyos/kernel-patches/master/7.2/`，主要拉两个补丁：

- `sched/0001-bore-cachy.patch`，BORE 调度器本体
- `misc/dkms-clang.patch`，让 LTO 内核能兼容 DKMS

PGP 验签认两把公钥：`E18447AC…4B8B63C4`（Eric Naim）和 `E8B9AA39…57F654FE`（Peter Jung）。

> ⚠️ 工作目录在系统盘上，动手前先确认目录存在且可写。以前独立数据盘挂载失败，直接把系统带进过 Emergency Mode，所以现在流水线的最前面加了前置检查，确认工作目录存在、可写、剩余空间 ≥ 20 GiB 才往下跑。

## 构建命令

新版本第一次完整构建用下面这条，下载、解包、打补丁、prepare、编译全自动跑完：

```bash
cd /home/KBkernel-cachy/work/linux-kbkernel-cachy
docker run --rm -it -w /build/work/linux-kbkernel-cachy -e MAKEFLAGS=-j40 \
  -v /home/KBkernel-cachy:/build kbkernel-cachy-kbuild:latest makepkg -s --noconfirm
```

源码树已经 prepare 过了，只想接着编就用增量方式，等价于直接跑 `NEXT-STEP.sh`：

```bash
bash /home/KBkernel-cachy/NEXT-STEP.sh     # 内部 = makepkg -e -s --noconfirm
```

日志里看到 `Killed` 或者 `cc1: out of memory` 就是内存顶不住了，把并行度和 CPU 集合降下来再续：

```bash
JOBS=8 CPUSET=0-7 bash /home/KBkernel-cachy/NEXT-STEP.sh
```

> `makepkg -e` 能跑的前提是源码树已经 prepare 过。新版本第一次构建，要么直接跑完整的 `makepkg -s`，要么先 `makepkg -o` 做一遍 prepare 再加 `-e`。

## 版本升级标准流程（例：升到 7.2.7-1）

下面这套是手动升级时的标准步骤，照着做一遍就明白每一步在防什么：

1. 查最新 release：`curl -s "https://api.github.com/repos/CachyOS/linux/releases?per_page=5" | grep tag_name`
2. 下载源码包和签名文件（镜像链会自动换源）：

   ```bash
   cd /home/KBkernel-cachy/srcs
   curl -fL -o cachyos-7.2.7-1.tar.gz "https://ghfast.top/https://github.com/CachyOS/linux/releases/download/cachyos-7.2.7-1/cachyos-7.2.7-1.tar.gz"
   curl -fL -o cachyos-7.2.7-1.tar.gz.asc "https://ghfast.top/https://github.com/CachyOS/linux/releases/download/cachyos-7.2.7-1/cachyos-7.2.7-1.tar.gz.asc"
   gpg --verify cachyos-7.2.7-1.tar.gz.asc cachyos-7.2.7-1.tar.gz
   ```

3. 改 PKGBUILD 里的版本变量：`_major=7.2`、`_minor=7`、`_tagrel=1`（改之前先备份一份 PKGBUILD）
4. 重算校验和：在容器里跑 `docker run --rm -w /build/work/linux-kbkernel-cachy -v /home/KBkernel-cachy:/build kbkernel-cachy-kbuild:latest makepkg -g`，把输出替换掉 PKGBUILD 末尾的 `b2sums=(...)`
5. **把 `src/` 清干净**（`rm -rf src/*`，这步千万别省）
6. 建或更新 `src/` 下的符号链接（可选，方便 makepkg 直接找到本地源码包）
7. 按上面的完整构建跑一遍，编好的包在 `pkgs/` 里
8. 预检产物：日志里搜不到 ERROR，用 `file` 看 vmlinuz 版本串对不对；不放心就先跑一遍 `makepkg -o` 验证 prepare
9. 把包拉回本机部署

现在这套流程已经不用我手动敲了。定时任务每晚查上游，自己重放定制、编译、发微信通知，大版本才停下来等我。流水线的具体实现写在[《内核自动构建流水线：从计划任务到自动发布》](/posts/kernel-autobuild-pipeline/)里。

## 踩坑记录（血泪史）

这几个坑都是真踩过的，按症状查就行：

| 症状 | 原因 | 解决 |
|---|---|---|
| `b2sums ... FAILED` | 换版本后没更新 PKGBUILD 校验和 | 跑 `makepkg -g` 重新生成并替换 |
| `bore.h already exists / patch 冲突` | `src/` 里残留了旧源码树 | 清空 `src/` 从干净树重来 |
| 编译 OOM / Killed | `-j40` 内存峰值太高 | 用 `JOBS=8 CPUSET=0-7` 降级续编 |
| 系统崩溃进 Emergency Mode | `/home/KBkernel-cachy` 挂载失败（fstab 没写 nofail） | fstab 改成 `nofail,x-systemd.device-timeout=30s`，并解除 `home-data2.mount` 的 mask |
| 内核装了没生效 | 没重启 | 重启；或者检查 UKI 的时间戳 |

表里 OOM 那条单独多说两句。在这台机器上，`CPUSET` 限内存峰值比 `-j` 管用得多。ThinLTO 链接时的后端线程是 `ld.lld` 自己按 `sched_getaffinity` 拉起来的，完全不吃 `make -j` 那一套。想真正把内存尖峰压下去，得用 `--cpuset-cpus` 限制整个容器能看到的 CPU 数量。

## 部署

### 本机 PotatoPC（Arch + systemd-boot + UKI）

1. 把包拉回本机，核对校验和：

   ```bash
   cd /home/kb/cachy-pkgs
   sftp kb@192.xxx.xxx.237   # get /home/KBkernel-cachy/pkgs/linux-cachyos-<VER>-x86_64.pkg.tar.zst 及 headers
   sha256sum *.pkg.tar.zst  # 与服务器比对
   ```

2. 安装（同版本重装也没问题）：

   ```bash
   sudo pacman -U linux-cachyos-<VER>-x86_64.pkg.tar.zst linux-cachyos-headers-<VER>-x86_64.pkg.tar.zst
   ```

3. 后面的事安装钩子会自动干：把内核拷到 `/boot/vmlinuz-linux-cachyos`、重建 initramfs、把 UKI 重建到 `/boot/EFI/Linux/linux-cachyos.efi`（默认启动项），再给新内核重编 DKMS 模块。
4. 重启生效。启动菜单顺序是：`linux-cachyos.efi`（默认）→ `arch-linux.efi`（官方内核，留着回退）→ `Windows Boot Manager` → 固件设置。
5. 万一出问题要回退：开机进菜单选 `arch-linux.efi`；或者进系统执行 `sudo pacman -U /var/cache/pacman/pkg/linux-cachyos-<旧VER>-x86_64.pkg.tar.zst` 装回旧版再重建。

几个关键文件的位置记在这儿：

- preset 文件：`/etc/mkinitcpio.d/linux-cachyos.preset`（里面是 `default_uki=/boot/EFI/Linux/linux-cachyos.efi`）
- 内核启动参数：`/etc/kernel/cmdline`（内容是 `root=PARTUUID=... zswap.enabled=0 rw rootfstype=ext4`）
- 内核三件套备份：`/root/boot-backup-7.2.6/`（存了官方版的 vmlinuz、initramfs 和 UKI）

**Windows 双启动**：Windows 装在 `sda` 上，有自己独立的 ESP。我把 `sda1` 里的 `EFI/Microsoft`（150 个文件，33MB 左右）复制到了 Linux ESP 的 `/boot/EFI/Microsoft` 下，sd-boot 会自动识别出一个 `auto-windows` 条目。它的位置排在 Linux 后面，不会抢默认第一项。固件里的启动顺序是 `0001`(Linux) → `0000`(Windows) → `0002`(兜底)。Windows 大版本更新后要是菜单项不好使了，重新复制一遍 `EFI/Microsoft` 就行；不想留了，删掉这个目录菜单项也就没了。

### 云服务器（Debian 13 + GRUB，拆包部署）

云服务器跑的是 Debian 13，不能直接装 Arch 的 pacman 包，我都是从编译好的包里把内核拆出来用：

1. 把包传上去解包：`vmlinuz` 放到 `/boot/vmlinuz-cachyos-<VER>`；模块树放到 `/lib/modules/<完整内核名>/`
2. 生成 initramfs：跑 `update-initramfs -c -k <完整内核名>`（用 dracut 也行）
3. 改 GRUB 菜单：往 `/etc/grub.d/40_custom` 里写菜单项，linux 和 initrd 指向上面的文件路径，跑 `update-grub`
4. 把 `GRUB_DEFAULT` 指到 CachyOS 菜单项，同时**一定保留原来的 Debian 内核当回退**
5. 远程动系统前先给在线终端发广播说明：`for t in /dev/pts/[0-9]*; do printf "\n[AI运维助手] ...\n" > "$t" 2>/dev/null; done`（用中文写清楚、署上名；第一次连上去先自报身份）

这台云服务器目前还跑着 7.2.2，升级到 7.2.6/7.2.7 还压在待办里。

### 回退矩阵

| 位置 | 回退路径 |
|---|---|
| 本机 | 启动菜单选 `arch-linux.efi`；或者进系统用 pacman 装回官方旧版 |
| 本机（终极兜底） | 从 `/root/boot-backup-7.2.6/` 恢复三件套 |
| 云服务器 | 进 GRUB 选原来的 Debian 6.12.95 内核 |

**永远保留一个能回退的内核**，在我们这儿这是死规矩，没有例外。

## 验证清单

装完重启进系统后，照下面这几条过一遍就能确认没问题：

```bash
uname -r     # 期望：7.2.9-2-KBkernel-cachy
uname -v     # 期望含 `kb@R730` 构建信息（见 /proc/version 括号）

# 配置抽查（本机，headers 包里有 .config）：
CFG=/usr/lib/modules/<完整内核名>/build/.config
grep -E "SCHED_BORE|X86_64_VERSION|LTO_CLANG_THIN|CC_OPTIMIZE_FOR_PERFORMANCE_O3|^CONFIG_HZ=|NO_HZ_FULL|^CONFIG_PREEMPT=|TRANSPARENT_HUGEPAGE_ALWAYS" "$CFG"
# 期望：SCHED_BORE=y / X86_64_VERSION=3 / LTO_CLANG_THIN=y / O3=y / HZ=1000 / NO_HZ_FULL=y / PREEMPT=y / THP_ALWAYS=y

# 启动项（本机）：
sudo bootctl list
sudo efibootmgr
ls -la /boot/EFI/Microsoft/Boot/bootmgfw.efi   # Windows 菜单副本存在

# 构建机产物检查：
ls -lh /home/KBkernel-cachy/pkgs/
file <解出的 vmlinuz>   # 版本串校验
```

## FAQ

**Q：内核名里的 `-KBkernel-cachy` 是什么？**
A：localversion 两段拼出来的（`pkgrel` 加 `pkgbase` 后缀），后缀纯粹是品牌标识。

**Q：怎么确认当前跑的是定制内核？**
A：看 `uname -r` 尾部，带着 `KBkernel-cachy` 就是。

**Q：为什么不直接装官方的 `linux-cachyos`？**
A：官方没有 BORE + ThinLTO + v3 + 关闭 LAR 这个组合，又懒得每次手动改配置编。

**Q：编译机上的 7.2.2 旧包要删吗？**
A：留着当历史对照挺好（都在 `pkgs/` 里），除非磁盘真紧张了再清。

**Q：云服务器和本机用的是同一套配方吗？**
A：是同一套源码和配置编出来的（7.2.2 版）。云服务器目前还没升级，后面可以直接升到 7.2.6 跟本机对齐版本。

## 版本历史

| 日期 | 版本 | 事件 |
|---|---|---|
| 2026-08-31 | 7.2.2-1 | 首次构建成功（`build-0831-1153.log`） |
| 2026-09-10 | 7.2.4-1 | 构建尝试；踩了 b2sums 和源码树污染的坑，又被系统 Emergency Mode 打断 |
| 2026-09-20 | 7.2.6-1 | 重新同步源码构建成功；部署到本机并重建 UKI；包拉回本地；把 Windows 菜单项加了进去 |
| 2026-09-23 | — | 修编译服务器的 fstab 和 mask；本机重启验证通过，新内核正常跑起来 |
| 2026-09-23 | 7.2.7-1 | 自动化构建与通知上线，首次自动构建 7.2.6→7.2.7 成功（66 分钟） |
| 2026-09-24 | — | 修自动化的几个健壮性问题：重试通知空正文、重试改增量续编、加巡检回执和异常回执 |
| 2026-09-26 | — | 补了配套的《内核自动构建流水线 · 全链路解析》文档 |
| 2026-10-09 | 7.2.9-2 | 编译服务器重装后重建流水线：改名 `KBkernel-cachy`、关闭 Intel 无线 LAR、加 GitHub 配方仓库与自动发布；首次自动构建成功（约 35 分钟，无 OOM） |
| 2026-10-09 | 7.2.9-2 | 包名统一改成小写（`linux-kbkernel-cachy`）；顺手把 LAR 的真问题修了，上游已无 `lar_disable` 参数，改成打补丁补回（原来只放 modprobe.d 纯属空操作）；两台机器内核重建，T480 也一并换装 |

## 写在后面

自己编内核，编过一回就知道编译本身没多神秘，`makepkg` 跑起来等着就行。真正磨人的是跟着上游版本演进做维护。上游改一处 Kconfig、挪一下补丁路径、校验和对不上，或者编译机重启后数据盘忘了挂，随便哪一样冒出来，都够你半夜对着一台进不去系统的机器折腾半天。

折腾到现在，关 Intel 无线 LAR 的定制已经能跟着包稳定生效，上游 PKGBUILD 也有重放合并脚本自动跟版本，这两块算是稳了。没做好的地方也明摆着：回退内核到现在还是手动，真出问题得自己进启动菜单挑 `arch-linux.efi`。自动探测回退这个想法我一直有，代码还没写。云服务器那边的内核也还停在 7.2.2，得找个时间排上日程。
