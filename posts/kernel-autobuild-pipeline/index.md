---
title: "内核自动构建流水线：从计划任务到自动发布"
date: "2026-10-09T02:00:00+08:00"
draft: false
tags: ["内核", "自动化", "CachyOS", "Docker", "Shell", "CI"]
categories: ["技术笔记"]
summary: "把每次人工同步源码、编译内核的活交给定时任务自动跑。1Panel 计划任务触发，检查上游版本、下载验签、重放式合并 PKGBUILD、容器内编译、产物校验，再把配方推上 GitHub 发 Release，再发微信通知。按服务器上的实际脚本过一遍全链路。"
---

[定制内核](/posts/custom-cachyos-kernel/)这种事，自己编一两回还觉得挺新鲜，跟过十几次上游版本以后就只剩烦了。上游每发一个新 release，我都得重复同一串动作：查 release、下源码、验签、改 PKGBUILD 版本变量、重算 b2sums、清 `src/`、编译，编完再检查产物。

麻烦的是这串动作没一步能偷懒，人却总会累。白天忘了清 `src/`，多半当场报个错重来；半夜两点脑子发木忘了清，容易撞上一堆莫名其妙的补丁冲突，白白折腾一晚上。

后来干脆全交给脚本。定时任务到点把主脚本叫醒，后面的检查上游、下载同步、编译、推 GitHub Release、发微信通知都由它接着跑。下面把这条流水线从 1Panel 触发，到内核包躺进 `pkgs/` 再传上 GitHub Release 的过程按脚本过一遍，顺便记下几个设计取舍和踩过的坑。

## 全景链路

```
1Panel 计划任务（每天北京时间 22:00，spec = 0 22 * * *）
        │
        ▼
kbkernel-autobuild.sh  ← ~890 行 · 总指挥（root 自动降权为 kb）
        │
        ├─ 前置检查（flock 锁 / 工作目录 / docker / 网络）
        ├─ 版本检查（GitHub releases，API → atom 兜底）
        ├─ 阶段 3-6   下载（直连优先，过慢自动换 ghfast，断点续传）→ 验签 → 补丁 → 重放式合并上游 PKGBUILD
        ├─ 阶段 7     版本变量（pkgrel 随 tagrel 同步）+ 重算 b2sums
        ├─ 阶段 8     makepkg -o：解包 + prepare()
        ├─ 阶段 9     NEXT-STEP.sh → docker + makepkg -e   ★ 真正编译
        └─ 阶段 10-11 产物校验 → 收尾 → 【发布】推配方 + 建 Release → Server酱通知
        │
        ▼
pkgs/linux-kbkernel-cachy-<ver>-x86_64.pkg.tar.zst（约 120M）
     …-headers-…pkg.tar.zst（约 79M）
     KBkernel-cachy-<ver>-src.tar.zst（对应源码配方包）
```

整条链路里 1Panel 只负责到点叫醒，剩下的活全由 `kbkernel-autobuild.sh` 自己干。每个阶段开始会在输出里打一行 `▶ 阶段 N/11 …`，跑完再打 `✔ …：详情`。盯着终端或者事后翻日志，跑到哪一步、卡在哪一步都很清楚。

## 触发层：1Panel 计划任务

1Panel 的计划任务在面板里手动建一次就行，以后服务器重装、流水线重建再补建：

| 字段 | 值 | 说明 |
|---|---|---|
| `spec` | `0 22 * * *` | cron 五位表达式按分、时、日、月、周顺序填；**服务器系统时区已是 Asia/Shanghai** ⇒ 每天北京时间 22:00 |
| 类型 | Shell 脚本 | |
| `script` | `/home/KBkernel-cachy/kbkernel-autobuild.sh` | 只填脚本路径 |
| `user` | `root` | 1Panel 以 root 调起，脚本内部再自动降权为 kb |
| `timeout` | `14400`（秒）= 4 小时 | 给长编译留足时间，免得面板中途掐断 |
| `retry_times` | `0` | 不做面板级重试，重试交给脚本管，免得一晚把超时额度全烧完 |
| `retain_copies` | `30` | 执行记录保留 30 份 |

### 时区说明

1Panel 前端拼 cron 的方式很直接，选了每天几点几分，就直接拼出 `每天 → ${minute} ${hour} * * *`，不拿浏览器时区做换算，填什么就按服务器本地时间跑什么。早先那台编译机系统时区是 UTC，想卡北京时间 22:00 就得填 `14:00`；**现在这台系统时区直接就是 Asia/Shanghai，填 `22:00` 即可**。

`retry_times=0` 是我故意这么设的。面板层重试不讲条件，失败就重跑，一晚上能把 4 小时超时跑满好几轮。跨天重试、每次重试单独发通知、设重试次数上限，这些事情交给脚本自己判断合理得多。

## 脚本清单（职责矩阵）

| 脚本/文件 | 行数 | 位置 | 角色 |
|---|---|---|---|
| `kbkernel-autobuild.sh` | ~890 | `编译服务器:/home/KBkernel-cachy/` | 总指挥，管检查、更新、编译、发布、通知和状态记录 |
| `kbkernel-autobuild.env` | 35 | 同上（权限 600） | 配置文件：SendKey、通知级别、重试/并行/清理参数 |
| `kbkernel-merge-upstream.py` | ~150 | 同上 | 上游配方的重放式合并 |
| `NEXT-STEP.sh` | 31 | 同上 | 编译入口，起 docker 跑 makepkg |
| `PKGBUILD` | ~850 | `…/work/linux-kbkernel-cachy/` | 内核配方，决定编译参数与打包方式 |
| `config` | — | 同上 | 种子内核配置，与 CachyOS 官方一致 |
| `Dockerfile` | ~50 | `/home/KBkernel-cachy/autobuild/` | 编译容器镜像定义 |

## `kbkernel-autobuild.sh` 逐段解析

脚本快 900 行，按功能拆开看就清楚了：

| 段落 | 内容 |
|---|---|
| 环境 | 固定 PATH；`_use_debug_info` 开关默认 `no` |
| **降权** | root 启动时用 `runuser -u kb -- kbkernel-autobuild.sh` 重跑（1Panel 以 root 执行；makepkg/docker 需要 kb 身份和目录权限）。被复制到别处执行时回退规范安装路径 |
| 定位 | 开了 `set -u`；`SELF_DIR/SCRIPT_DIR` 回退逻辑；加载 `kbkernel-autobuild.env` |
| 参数 | SENDKEY、NOTIFY_STAGES、NOTIFY_NOIP、NOTIFY_NOOP、MAX_RETRY、MAJOR_REMIND_DAYS、JOBS_DEFAULT=40、JOBS_FALLBACK=8、CPUSET_FALLBACK=0-7、KEEP_TARBALLS=2、LOG_KEEP_DAYS=30 |
| 常量 | ROOT/WORK/PKGBUILD/SRCS/PKGS/AUTODIR/STATE/LAST-RESULT/UPDIR/TMPD；`MIRROR_CHAIN`；GitHub API |
| 参数解析 | `--check-only / --dry-run / --simulate-remote / --force / --yes-major / --test-notify / --self-test` |
| 日志与状态 | 统一用北京时间戳；`log()` 同时写终端和运行日志；`state_get/state_set` 读写状态；`write_last` 写结果摘要 |
| **阶段模型** | 11 阶段数组（从前置检查到收尾）＋ `set_stage` 逐阶段打印 `▶/✔/⚠/✖` ＋ 表格渲染函数（供通知正文用） |
| **通知** | `notify()` 往 Server酱 发 POST（title/short/desp）；空正文自动填占位文字并打 `NOTIFY-WARN`；失败重试 3 次；通知报错绝不影响主流程 |
| 版本工具 | `local_version`（读 PKGBUILD 三变量）；`ver_gt/series_gt`；`fetch_remote` 查 GitHub API（gzip/per_page=30），失败换 atom feed 兜底，聚合出当前系列最新版和最新稳定大版本；`has_products` 检查产物是否在本地 |
| 消息模板 | 开始、编译开始、成功、失败、需人工、大版本、OOM、巡检回执（带发布链接） |
| 失败处理 | `fail_stage`：当前阶段标 ❌、attempts+1、记 last_fail、发失败通知、写 LAST-RESULT、exit 1 |
| **阶段3 下载** | `dl_fetch` 按 `MIRROR_CHAIN` 依次换源（直连 → ghfast → gh-proxy）；平均速率连续 30s 低于 **512KB/s** 就中止换源；每 15s 打一行已下载进度；`-C -` 断点续传 |
| **阶段4 验签** | 跑 `gpg --verify`；缺公钥时自动 `--recv-keys`（Eric Naim / Peter Jung）再重试 |
| **阶段5 补丁** | 从 `kernel-patches/master/<_major>/` 拉 bore 与 dkms-clang 补丁，对比 md5 标出新增、未变、已更新 |
| **阶段6 合并** | 拉上游 master PKGBUILD 跟快照 diff（差异留档到 `drift-*.diff`）→ 调 `kbkernel-merge-upstream.py` 重放 → 过三重校验（断言 + `bash -n` + 容器内 `makepkg --printsrcinfo`）→ 全过才替换（旧文件备份成 `PKGBUILD.premerge-*.bak`），出错则**自动回退**旧配方 |
| **阶段7 PKGBUILD** | 版本变量逐个比对后才用 `sed` 改（**含 `pkgrel` 随 `_tagrel` 同步**）；容器内跑 `makepkg -g` 重算 b2sums，**内容不变就不写文件**，保住 mtime，重试时就能跳过 prepare |
| **阶段8 prepare** | `rm -rf src/*` → 容器内跑 `makepkg -o`（解包＋prepare()）→ 检查日志有 `Prepared…`、`version` 文件含 `KBkernel-cachy` |
| **阶段9 编译** | 调 `NEXT-STEP.sh`；失败且日志里有 OOM 特征（Killed/signal 9）就发通知，自动降级 `JOBS=8 CPUSET=0-7` 续编一次；检查 `Finished making` |
| **阶段10 校验** | 找产物、核对文件大小、记录 sha256 前 12 位 |
| **阶段11 收尾与发布** | 状态复位、清理（源码包留最近 2 个、日志留 30 天）；跑 `publish_release` 把当前配方打包、push 到 GitHub 仓库、打 tag、建 Release（传产物＋配方包）；写 LAST-RESULT；发编译成功通知并附上 Release 链接 |
| 自检 | `--self-test` 渲染全部消息模板，专门抓未定义变量 |

表里有几处细节值得单独展开：

- **降权**：1Panel 用 root 跑任务，但 `makepkg` 碰到 root 会直接拒绝执行，产物也得落到 kb 拥有的目录里。所以脚本第一件事就是判断身份，用 `runuser` 降成 kb 重新跑一遍。
- **通知失败不能拖垮编译**：`notify()` 里所有报错都被吞掉了。Server酱 接口抖一下、网络卡一下都没关系，总不能因为微信通道出问题，把一次已经编成功的内核判成失败。
- **内容不变不写文件**：makepkg 看 PKGBUILD 的 mtime 决定要不要重新 prepare。重试路径下保住 mtime，就能直接跳去增量续编，省下重复解包打补丁的时间。
- **pkgrel 跟着 tagrel 走**：上游 release tag 格式是 `cachyos-X.Y.Z-N`，里面的 `N` 既进 `_tagrel`，也得是包版本里的 `pkgrel`。只改其中一个，产物文件名就会跟脚本期望的版本号对不上，搞出明明编完了、脚本却检测不到产物的乌龙。阶段 7 现在把两者绑在一起同步。

## `kbkernel-merge-upstream.py`：上游配方重放式合并

上游 PKGBUILD 一直在改。如果我 fork 一份放那儿手工维护，用不了多久就会跟上游越岔越远，想合并回来全是冲突。所以我把思路反过来：不养 fork，直接拿上游 master 的 PKGBUILD 当基座，用 `re.subn` 把我们的定制一项项重放上去。哪个锚点没匹配上，整个合并立刻判失败，触发回退旧配方。

目前重放的定制项一共 8 个：

| # | 定制项 | 目标值 |
|---|---|---|
| 1 | 调度器 | `_cpusched:=bore` |
| 2 | CPU 基线 | `_processor_opt:=generic_v3`（x86-64-v3） |
| 3 | LTO | `_use_llvm_lto:=thin`（clang ThinLTO） |
| 4 | 包名后缀 | `_use_lto_suffix:=no`、`_use_gcc_suffix:=yes`，包名固定为 `linux-kbkernel-cachy` |
| 5 | 镜像 | `_patchsource` 与 release URL 加 `ghfast.top` 前缀（做了幂等处理，重复跑不会重复加前缀） |
| 6 | NVIDIA 模块锁版 | `_nv_ver=610.57.04` |
| 7 | 构建身份 | `KBUILD_BUILD_HOST=R730`、`KBUILD_BUILD_USER=kb`、时间戳取真实北京时间 |
| 8 | 定制与合规 | 补丁补回 iwlwifi `lar_disable` 参数，包内写入 `/usr/lib/modprobe.d/iwlwifi-lar.conf`（关 Intel 无线 LAR），再补上 `COPYING` 许可文本和派生声明 |

脚本末尾还会跑一组存在性断言，全部通过才输出 `merge-ok`。

这套逻辑里最要紧的就是缺锚点直接整体失败。上游改掉某一行写法导致 `re.subn` 匹配不到时，脚本会直接报错退出，绝不悄悄生成一份弄丢定制的 PKGBUILD 拿去编。宁可让它回退旧配方编一个版本稍旧但确定无误的内核，也不要一个版本号看着很新、跑起来才发现定制丢了的内核。

## `NEXT-STEP.sh`：编译入口

```bash
JOBS="${JOBS:-40}"        # 并行度；OOM 就调小
CPUSET="${CPUSET:-}"      # 例 0-11：同时限住 make -j 与 ld.lld 的 ThinLTO 后端线程
ROOT=/home/KBkernel-cachy
LOG="$ROOT/build-$(date +%m%d-%H%M).log"

docker run --rm "${TTY[@]}" ${CPUSET:+--cpuset-cpus="$CPUSET"} \
  -e MAKEFLAGS="-j$JOBS" -e _use_debug_info="${_use_debug_info:-}" -v "$ROOT":/build \
  kbkernel-cachy-kbuild:latest \
  makepkg -e -s --noconfirm 2>&1 | tee "$LOG"
rc=${PIPESTATUS[0]}
```

这个脚本只有 31 行，里面有两点得看仔细：

- `-e`（`--noextract`）告诉 makepkg 跳过解包和 prepare，直接用阶段 8 已经验证好的源码树。中断之后能增量续编，靠的就是这个参数。
- 想压住内存峰值，调 `CPUSET` 比调 `-j` 管用。`ld.lld` 跑 ThinLTO 时的后端线程数按 `sched_getaffinity` 查到的可用 CPU 数来定，根本不看 `make -j`。要限制链接阶段的内存尖峰，得用 CPUSET 卡住容器能看到的 CPU 集合。

日志写到 `build-MMDD-HHMM.log`，退出码通过 `PIPESTATUS` 传出来。命令中间接了管道和 `tee`，直接看 `$?` 拿到的是 `tee` 的退出状态，掩盖 `makepkg` 的真实成败。

## 容器 `kbkernel-cachy-kbuild:latest`

| 要点 | 内容 |
|---|---|
| 基础 | `FROM archlinux:base-devel`；pacman 源配 **USTC 主 + 上交大(SJTUG) 备**，开 `ParallelDownloads=10` |
| 工具链 | base-devel + bc/cpio/gettext/libelf/elfutils/openssl/flex/bison/pahole/perl/python/rust/rust-bindgen/rust-src/xxhash/zlib/zstd，加上 **clang/llvm/lld** |
| 用户 | `kb`（uid/gid 1000 对齐宿主），免密 sudo，默认 `USER kb`（makepkg 拒绝 root） |
| 公钥 | 预导入两把 CachyOS 公钥，并断言恰好 2 把（关掉 keyboxd 防止残留锁文件） |
| makepkg.conf | 设 `PACKAGER`、`PKGDEST=/build/pkgs`、`SRCDEST=/build/srcs`、`COMPRESSZST=(zstd -c -T0 -8 -)`；**故意不设 MAKEFLAGS**，让外部 `docker run -e` 传进来的值生效 |
| WorkDir | `/build/work/linux-kbkernel-cachy` |

镜像构建时断言恰好 2 把公钥这一步很管用。万一 `gpg --import` 因为 keyboxd 锁残留只导进去一把，构建镜像照样能过，等到编译阶段验签才会莫名其妙失败。放在构建镜像时直接卡住，问题在源头就暴露了。

## `PKGBUILD` 与内核编译

### 构建选项（生效值）

| 变量 | 值 |
|---|---|
| `_cpusched` | **bore**（`-e SCHED_BORE`） |
| `_processor_opt` | **generic_v3**（`-e GENERIC_CPU --set-val X86_64_VERSION 3`） |
| `_use_llvm_lto` | **thin**（`-e LTO_CLANG_THIN` + dkms-clang 补丁） |
| `_cc_harder` | yes（`-O3`） |
| `_HZ_ticks` / `_tickrate` | 1000 / full（`NO_HZ_FULL`） |
| `_preempt` | full |
| `_hugepage` | always（THP） |
| `_cachy_config` | yes（`-e CACHY`） |
| `_use_debug_info` | **no**（默认关闭 `DEBUG_INFO`/`BTF`；需要时可切 yes） |
| 其余（zfs/nvidia/r8125/debug/autofdo/propeller） | 均不启用，只出 2 个包 |

### `prepare()`：把官方种子配置改成这套内核

`prepare()` 里按顺序做这几件事：

1. 写 `localversion.10-pkgrel / .20-pkgname`，决定 `uname -r` 的后缀
2. 用 `patch -Np1` 打补丁（bore、dkms-clang）
3. 执行 `cp ../config .config` 拷入种子 config（与 CachyOS 官方一致）
4. 用 `scripts/config` 按上面表格逐项写入编译选项
5. 跑 `make LLVM=1 prepare`，接着 `yes "" | make LLVM=1 config` 迁移旧配置并补齐新符号，diff 留档
6. 用 `make -s kernelrelease > version` 写出版本串，同时保存最终 config 快照

### `build()`：真正开编

```bash
make CC=clang LD=ld.lld LLVM=1 LLVM_IAS=1 -j$(nproc) all
make -C tools/bpf/bpftool vmlinux.h feature-clang-bpf-co-re=1
```

`-j` 后面取的是容器里 `nproc` 的结果，容器能看到多少核由 `--cpuset-cpus` 说了算。

### 打包与产物命名

- 内核包：`vmlinuz` 放进 `/usr/lib/modules/<release>/`；模块安装执行 `ZSTD_CLEVEL=19 make modules_install INSTALL_MOD_STRIP=1`
- headers 包：安装 build 树并 strip、删掉 `.o` 文件、建好 `/usr/src/linux-kbkernel-cachy` 软链接
- 命名：按 `pkgbase=linux-kbkernel-cachy`、`pkgver=7.2.9`、`pkgrel=2` 拼出 `linux-kbkernel-cachy-7.2.9-2-x86_64.pkg.tar.zst`；内核版本串为 `7.2.9-2-KBkernel-cachy`

## 发布到 GitHub（后加的一环）

早期编完，包只留在编译服务器本地，想找对应的配方还得自己翻目录。现在编译成功以后，脚本接着把产物和对应源码配方一起发出去，具体三步：

1. 把当前 `PKGBUILD`、`config`、`.SRCINFO` 打成配方包 `KBkernel-cachy-<ver>-src.tar.zst`
2. 把配方 commit 并 push 到 GitHub 仓库 `K-Blaaaack/KBkernel-cachy`，打上对应 tag
3. 执行 `gh release create`，上传内核包、headers 包和配方包

这样每个内核包都对应一个公开 Release，配方和源码能往回查。发布这一步失败了也不会把构建判失败，脚本只会在通知里标出来提醒。

## 两条运行路径与容错设计

脚本跑起来分两条路，取决于上游有没有新版本、本地缺不缺产物：

| | 全流程（有新版本） | 重试路径（无新版但缺产物） |
|---|---|---|
| 阶段 3-6 | 下载→验签→补丁→合并 | 全部跳过，沿用已就绪的文件，通知里标注重试构建（带 ♻️ 图标） |
| 阶段 7 | 版本变量 + b2sums（通常会写文件） | 内容不变 ⇒ 不写文件 |
| 阶段 8 | 跑 `makepkg -o` 全新解包 + prepare | 源码树已就绪 ⇒ 跳过 |
| 阶段 9 | 编译 | 用 `makepkg -e` 复用已有 `.o` ⇒ 增量续编 |

容错和安全网目前做了这些：

- flock 独占锁防并发；发现已有构建容器在跑就跳过并回执
- 前置检查工作目录存在、可写，剩余空间 ≥ 20 GiB
- 失败自动重试 ≤3 次（跨天执行，每次单独通知）；超过次数发需人工介入通知并暂停
- 碰到 OOM 自动降级成 `JOBS=8 CPUSET=0-7` 增量续编一次
- 跨大版本（如 7.2→7.3）只通知并中断；手动运行时提示 y/N 确认，默认 N
- 上游合并失败自动回退旧配方继续编译，同时发告警；差异和快照留档在 `upstream/`
- 网络或端点故障有兜底：API 挂了换 atom；补丁下载失败可沿用旧文件；源码和签名支持多源切换

大版本只通知、不自动升，是我刻意留的刹车。小版本升级变动小，让它晚上自动跑完就好；跨 series 的大版本容易带 Kconfig 变动和补丁路径调整，自动化脚本判断不了这些坑，决定权还是留在我手里。

## 产物 / 状态 / 通知 / 清理

| 类别 | 位置/内容 |
|---|---|
| 产物 | `pkgs/linux-kbkernel-cachy-<ver>-*.pkg.tar.zst` ＋ `…-headers-…` ＋ 配方包（sha256 记在通知和 LAST-RESULT 里） |
| 状态 | `autobuild/state`（pending/attempts/target_ver/last_ok_ver/last_fail/…） |
| 结果 | `autobuild/LAST-RESULT.txt` |
| 日志 | `autobuild/logs/` 放各阶段日志和运行日志，留 30 天；根目录 `build-*.log` 是 makepkg 完整日志 |
| 上游留档 | `autobuild/upstream/`（PKGBUILD.snapshot / .incoming / .merged / drift-*.diff） |
| 通知 | Server酱 Turbo；默认 `NOTIFY_STAGES=key`，平时只推开始、编译开始、结果三类；巡检回执、失败、需人工、大版本、OOM、工作目录异常、已有构建跳过、网络失败、远端查询失败等按各自条件触发 |
| 清理 | 源码包留最近 2 个；日志保留 30 天 |

**防止收到哑消息**：`--self-test` 会把全部消息模板渲染一遍，能提前抓出未定义变量；`notify()` 碰到空正文会自动填上占位内容并打 `NOTIFY-WARN`。一个是上线前查模板，一个是运行时兜底线。

## 常用命令

```bash
bash /home/KBkernel-cachy/kbkernel-autobuild.sh --check-only      # 只检查
bash /home/KBkernel-cachy/kbkernel-autobuild.sh --dry-run         # 演练（验证上游合并，不改动）
bash /home/KBkernel-cachy/kbkernel-autobuild.sh --self-test       # 自检全部消息模板
bash /home/KBkernel-cachy/kbkernel-autobuild.sh --test-notify     # 测试通知
bash /home/KBkernel-cachy/kbkernel-autobuild.sh --force           # 重置重试计数
bash /home/KBkernel-cachy/kbkernel-autobuild.sh --simulate-remote 7.2.9-2   # 模拟远端版本
```

## 关键文件位置

| 文件 | 位置 |
|---|---|
| 主脚本 / 合并脚本 / 配置 / 编译入口 | `编译服务器:/home/KBkernel-cachy/` |
| PKGBUILD / config / 构建树 | `编译服务器:/home/KBkernel-cachy/work/linux-kbkernel-cachy/` |
| 镜像定义 | `编译服务器:/home/KBkernel-cachy/autobuild/Dockerfile` |
| 产物 / 源码 / 日志 / 状态 | `编译服务器:/home/KBkernel-cachy/{pkgs,srcs,autobuild}/` |

## 验证记录

| 日期 | 项目 | 结果 |
|---|---|---|
| 2026-09-23 | `--test-notify` / `--check-only` / `--dry-run` | ✅ 通道正常 / 版本识别 / 合并校验 |
| 2026-09-23 | 首次真实构建 | ✅ 7.2.6→7.2.7（66 分钟） |
| 2026-09-24 | 定时任务触发 | ✅ 准点执行 |
| 2026-10-09 | 流水线重建后首次真实构建 | ✅ **7.2.8→7.2.9-2**，`-j40` **34 分 53 秒**，无 OOM；产物＋配方自动发布到 GitHub Release `v7.2.9-2` |

## 还没自动化的部分

大版本升级还是得我自己上。脚本检测到跨 series 的新版本只会发条微信通知，然后停在那儿等我处理。7.2 升 7.3 这种跨越经常带着 Kconfig 变更和补丁路径调整，我不敢让脚本替我做这个主。

现在日常维护基本就是早上看一眼手机推送，确认昨晚跑没跑成。搁以前纯手动的时候，每跟一次版本，光在终端前敲命令、盯进度就得一个小时左右，中间全是琐碎步骤。

## 变更记录

| 日期 | 版本 | 内容 |
|---|---|---|
| 2026-09-26 | v1.0 | 首版：基于全链路脚本逐行阅读整理 |
| 2026-10-09 | v2.0 | 流水线重建后重写：改名 `kbkernel-*`、路径 `/home/KBkernel-cachy`、关 Intel 无线 LAR、下载换源阈值 512KB/s·30s、逐阶段进度显示、新增 GitHub 配方仓库与自动发布、1Panel 周期改 `0 22`（服务器已北京时间） |
| 2026-10-09 | v2.1 | 包名改小写（`linux-kbkernel-cachy`，合规）；修正 LAR 实现，上游已删 `lar_disable` 参数，改由 `prepare()` 补丁补回（原先只放 modprobe.d 实际是空操作） |

---

*本文按服务器上的实际脚本整理；后面改脚本时记得同步修订对应章节。*
