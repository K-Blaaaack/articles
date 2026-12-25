---
title: "Hyps Hub：给 Hyps CLI 套一层 GUI，但不碰它的工作区"
date: "2026-10-17T15:00:00+08:00"
draft: false
tags: ["Linux", "Qt", "QML", "Arch", "Hyps", "游戏启动器"]
categories: ["技术笔记"]
summary: "Hyps 本身是一套 Bash 脚本。给它写 GUI 最怕把上游的配置、组件和 Git 工作区搅乱。这篇记录 Hyps Hub 怎么隔离运行环境，组件单独克隆、注入四个目录变量、所有调用走参数数组、更新只准 ff-only，顺便聊聊为什么有些功能我故意不做。"
---

[Hyps](https://github.com/MoYingJi/Hyps) 是一个 Bash 脚本集合，用来在 Linux 上跑几款游戏，比如崩坏三、原神、星穹铁道、绝区零、鸣潮、明日方舟 PC、终末地。作者自己在 README 里自嘲铲屎山中，说当初没想到屎山会堆这么高，正在计划重构。话说到这份上很实在，上游自己都准备动大手术，想给它套界面的人，自然得先想好怎么跟它相处。

它的日常用法是这样的。去 `config/games/` 找 `_common.example.conf`，复制成 `_common.conf`，改一堆路径；再挑一个 `<game>.example.conf`，复制、改名、填 `game.exe`、选 `runner.name`、按需打开 MangoHud / GameMode / Overlay / taskset；接着跑 `scripts/<Game>.sh`。跑起来之后，日志、退出码、报错全在终端里往上滚。

这套流程我用了很久，脚本能不能把游戏跑起来，我倒没怎么操心。真正烦人的是每改一次配置都得提心吊胆。键名得现查，路径里带个空格就可能炸，手一滑把注释删了，想知道哪个开关开着还得从头翻文件。

所以有了 [Hyps Hub](https://github.com/K-Blaaaack/Hyps-Hub)，一个 Qt 6 / QML 的原生 Linux 客户端，把这套操作搬到图形界面里。

先交代一句，这个项目的代码是 AI 写的，这篇稿子也是它整理的。我负责给任务书、划边界、看截图验收、决定发布。过程写在[另一篇](/posts/ai-dev-brief/)里，这篇只聊项目本身。

![首次初始化向导](screenshots/onboarding.webp)

*首次启动进入独立的初始化向导，检查 Git、Bash、数据目录与网络，异步克隆上游组件，实时显示进度。*

## 上游只有脚本，没有现成的接口

动手前先啃了一遍上游源码，看完基本就知道这界面该怎么搭了。

- **没有机器接口。** 没有 JSON 输出，也没有 `--format` 参数，`init.sh --check` 算是最规整、唯一能放心解析的输出。
- **没有 `game start` 这种统一命令。** 想启动游戏，入口只有 `scripts/<Game>.sh`，脚本内部靠 `GAME_NAME` 判断该跑哪个。
- **日志走 stderr，数据走 stdout。** 颜色只在 stderr 是 TTY 时才输出（`use_color()` 检查 `-t 2`），所以用管道调它，拿到的是纯文本。
- **周边能力很薄。** 游戏库扫描、自动下载游戏或 Proton、版本管理，一概没有。上游自己也明说只是启动脚本，远达不到启动器的要求。

看完这些，思路就定了：**千万别自己去重写启动逻辑**。umu、Proton、prefix、overlay、DXVK 缓存、注册表补丁、Hosts 这些坑，上游早就一个个趟过来了。GUI 守好外圈这几件事就行，检查环境、调脚本、展示输出、改配置。

## 先划边界

Hyps Hub 只做四件事。

1. 判断环境够不够跑（Git、Bash、网络、依赖）。
2. 把上游组件装到一个隔离的位置，并保持它可以安全更新。
3. 调用上游的脚本，把 stdout / stderr / 退出码如实搬进界面。
4. 把 `.conf` 变成表单，写回磁盘的仍然是人能看懂、能 git diff、也能接着手改的原文。

不做的事也得提前说死。游戏库不装，Proton 下载不装，任意命令执行器也不给；至于直接把 `~/Hyps` 拿来当组件跑这种图省事的隐式行为，更是一律不留。面对一个随时可能重构的上游，功能少做一点顶多被吐槽两句，做歪了或者把用户环境搞脏了才是真麻烦。能明确砍掉的功能，我先砍为敬。

![游戏配置页](screenshots/games.webp)

*游戏页，左侧是 `CONFIG_DIR/games/*.conf` 里的已配置游戏，右侧把 `game.exe`、`runner.name`、`game.args` 变成表单。只有配置完整且已保存，启动游戏按钮才可用。*

## 三条硬约束

这部分大概最费脑子。README 第一段就把目标写死了，GUI 与 CLI 解耦、运行环境独立、数据隔离。落到代码上，就是下面这三件事。

### 组件独立

上游组件克隆在 Hyps Hub 自己的 XDG 数据目录里，跟你家目录下那个自己手改过的 `~/Hyps` 完全分开。

```
$XDG_DATA_HOME/hyps-hub/runtime/Hyps
```

首次初始化时先检查 `git` / `bash`，用 `git ls-remote` 做只读的网络探测（20 秒超时），然后克隆到 `runtime/.Hyps.clone-<pid>-<时间戳>` 这样的临时目录，解析进度，成功后再原子改名成 `Hyps`。任何一步失败只清理本次创建的临时目录；目标已存在时先校验，绝不覆盖。

这么干图的就是个干净。组件目录里全是从上游拉下来的代码，不会混进你三个月前随手改的补丁，后面跑更新也才推得动。

### 环境注入，四个变量

上游 `lib/config.sh` 里有这么四行。

```bash
config_read_realpath_prefer_env path.config CONFIG_DIR "${XDG_CONFIG_HOME:-$HOME/.config}/hypsc"
config_read_realpath_prefer_env path.cache  CACHE_DIR  "${XDG_CACHE_HOME:-$HOME/.cache}/hypsc"
config_read_realpath_prefer_env path.data   DATA_DIR   "${XDG_DATA_HOME:-$HOME/.local/share}/hypsc"
config_read_realpath_prefer_env path.temp   TEMP_DIR   "/tmp/hypsc"
```

关键就在这个函数的逻辑，**目标变量已非空时直接采用该值**。也就是说，只要在拉起子进程时把这四个变量塞进去，Hyps 的配置、缓存、prefix、overlay、时长记录和临时目录全都会改道，完全不写组件工作区，也不会跟你自己的 `~/.config/hypsc` 搅在一起。

所以每次调 CLI 都固定带上这一套隔离环境。

```bash
CONFIG_DIR="$XDG_CONFIG_HOME/hyps-hub/hyps"
CACHE_DIR="$XDG_DATA_HOME/hyps-hub/cache/hyps"
DATA_DIR="$XDG_DATA_HOME/hyps-hub/hyps-data"
TEMP_DIR="$XDG_DATA_HOME/hyps-hub/cache/hyps-tmp"
NO_COLOR=1
```

`NO_COLOR=1` 是双保险，反正管道下本来就不出颜色。

这四个目录变量的优先级、`runner.exe` 可以省略、`runner.protonpath` 能推导出默认值，这些规矩都写进了适配层的契约里，轮不到 GUI 自己拍脑袋定。上游哪天改了规矩，字段校验和调用方式就得跟着改。把耦合收口在适配层里，要动也就只动这一处。

### 配置分离

GUI 自己的配置和 Hyps 的配置是两套东西，物理上分开。

| 路径 | 内容 |
| --- | --- |
| `$XDG_DATA_HOME/hyps-hub/runtime/Hyps` | 独立 Hyps 组件（Git 仓库） |
| `$XDG_CONFIG_HOME/hyps-hub/config.json` | GUI 自身配置，含主题、窗口、偏好 |
| `$XDG_CONFIG_HOME/hyps-hub/hyps/games/*.conf` | 注入给 CLI 的 `CONFIG_DIR` |
| `$XDG_STATE_HOME/hyps-hub/tasks.jsonl` | 任务历史，最多 200 条 |

卸载应用不会删组件、配置和日志。这是故意这么干的，一个好不容易跑起来的游戏环境，点一下卸载就给删没了，这谁受得了。真想彻底清理就手动删目录，README 里把路径清单都列好了。

## 安全边界得靠代码兜底

不经过 shell 这句话说起来容易，代码结构上要是留了缝，迟早有人图省事拼一个字符串进去。所以界面上我干脆没留任何命令输入框，所有外部调用都收口在两个对象上。

- `HypsAdapter` 负责调用 CLI 和启动游戏。
- `RuntimeManager` 负责所有 Git 操作。

`ProcessRunner` 里只有 `setProgram` + `setArguments`，没有 `shell=true` 这个选项。能执行的动作全列在这张白名单表里。

| 动作 | 程序 | 参数 |
| --- | --- | --- |
| CLI 自检 | `bash` | `<runtime>/scripts/_Hyps --help` |
| 环境检测 | `bash` | `<runtime>/init.sh --check` |
| 初始化配置 | `bash` | `<runtime>/init.sh --no-game` |
| 创建游戏配置 | `bash` | `<runtime>/init.sh <slug>` |
| 启动游戏 | `bash` | `<runtime>/scripts/<Game>.sh` |
| 诊断命令 | `bash` | `game list` / `proton list` / `time list` / `--help` |

诊断页也只开放这四条只读命令，自定义命令之类的口子一律不留。

## 四个真正花时间的细节

界面本身写得比想象中快，麻烦都在边上。

### 1. 写回配置不能丢注释

`.conf` 是行式 INI 风格，上游的解析器支持注释、空行、`[section]`、引号、行内注释、多行的 `[ ]` / `( )` 数组。要是图省事把它读成键值对、改一个值再整个序列化回去，注释和顺序当场就没了。偏偏注释里还写着 `这个开关默认关，需要时打开` 这类提醒，丢了用户去哪查去。

所以 `ConfigFile` 的写回是**只重写目标行**，其余每一行按原文保留。保存流程是先写 `.bak.<时间戳>`（最多留 10 个），再用 `QSaveFile` 原子替换；未识别的键原样保留，只折叠在 `原始编辑器` 里。高级模式允许直接改全文，但应用前会完整解析一遍，解析不过就不落盘。

![大窗口原始编辑器](screenshots/editor.webp)

*原始编辑器是独立大窗口，双向滚动、`Ctrl+S` 保存。`应用` 只进内存，`应用并保存` 才校验、备份、落盘。*

### 2. 不要硬编码启动脚本名

上游的启动脚本放在 `scripts/*.sh` 下，但文件名跟配置里的 slug 不一定对得上。稳妥的做法是解析脚本里的 `GAME_NAME="<slug>"`，跟上游 `init_find_launcher_script` 用同一套规则。这样上游哪天改了文件名，GUI 也不会跟着抓瞎。

### 3. 取消游戏光杀父进程不够

`umu-run` 会 fork 出 Proton、wine server 和游戏本体。光杀父进程，留下的是没退干净的 wine 进程和下一次启动时的报错。所以 `ProcessRunner` 在 Unix 下用 `setChildProcessModifier` 调 `setpgid(0, 0)` 建立独立进程组，取消时先 `SIGTERM` 整个进程组，1.5 秒后再 `SIGKILL`。窗口关闭和 `aboutToQuit` 走同一条路径，最多等 3 秒。

日志采集也是一样，stdout / stderr 分通道，用 `QStringDecoder` 增量解码 UTF-8，不假设固定行格式。上游的报错里既有中文也有 ANSI 转义。

![任务与日志](screenshots/tasks.webp)

*任务页，左侧状态、耗时、退出码，右侧实时输出。取消按进程组终止，历史最多 200 条，每个任务的完整日志落在 `logs/tasks/`。*

### 4. 更新只做快进合并

一个会自己更新的 GUI，最容易干出来的蠢事就是顺手把用户本地的改动给清了。所以这块的规矩定得很死。

1. `git status --porcelain` 非空 → 直接拒绝更新，并说明原因。
2. `git fetch --prune origin`，只更新远程引用。
3. 展示当前提交 / 上游提交 / 提交主题，等用户确认。
4. `git merge --ff-only origin/<branch>`。

从头到尾都不碰 `reset --hard`、`clean`，也不会拿 `checkout` 去覆盖用户的修改。更新前后的提交记录会写进 `update-history.jsonl` 和运行日志；真失败了，界面上给的是能照着做的恢复建议，光甩一句更新失败有什么用。

![诊断](screenshots/diagnostics.webp)

*诊断页，前置检查、真实环境报表、组件更新状态、白名单命令，以及脱敏诊断包导出。*

## 界面只借设计语言

视觉上参考的是明日方舟那套界面语法，近黑墨底、单一青色信号、0 圆角、1px 细线、45° 切角、`NN` 索引、噪点与警戒线纹理。左侧导航用两位数字编号，右侧内容区按 `01 / 02` 分组，标题配一行极小的等宽副标题。

借归借，鹰角网络的商标、logo、立绘、图标表和字体文件一个都没往里塞。字体只用系统本地的，logo 和导航图标是自绘的，纹理由脚本跑出来。项目文档里也专门写明了这条线，视觉风格可以学，人家的美术资产不能碰。

![首页](screenshots/home.webp)

*首页，四张状态卡、真实 `init.sh --check` 报表、最近任务、组件提交与 CLI 入口。*

主题默认跟着系统的 `QStyleHints::colorScheme` 走，也能手动锁定深色或浅色，怎么切都守着同一套令牌和 0 圆角。

技术栈选 Qt 6，没选 Electron / Tauri，理由很实在。`QProcess` 的进程组、分通道读取、环境变量注入都是现成的，CMake + Ninja + Arch 打包也是熟路；反过来，为了套个壳背上一整套浏览器运行时，跑到 Wayland 的游戏环境里只会平白多一层坑。

## 测试

GUI 项目做测试，最容易糊弄成自己上手点一遍看看。这里能写成自动化的都尽量写了，`ctest` 9/9 通过。

- `tst_apppaths`，验证 XDG 解析与测试用环境覆盖。
- `tst_configfile`，拿上游示例配置当 fixture，测解析、往返、编辑、备份、损坏输入。
- `tst_environmentreport`，喂真实 `--check` 输出，加上 ANSI 与异常变体。
- `tst_processrunner`，覆盖 stdout / stderr、退出码、超时、取消、路径带空格、非 UTF-8、参数不经 shell。
- `tst_runtimemanager`，注入假 `git`，验证克隆失败清理、目标存在不覆盖、脏工作区拒绝更新、ff-only 更新。
- `tst_hypsadapter`，用假 Hyps 组件（bash 脚本模拟 CLI）校验参数数组与环境注入。
- `tst_gamecatalog` 和 `tst_diagnostics`，一个测游戏状态判定，一个测诊断包脱敏。
- `tst_smoke`，offscreen 下真实加载全部 QML，验证无警告、能退出。

网络端到端测试默认禁用，设 `HYPS_HUB_RUN_NETWORK_TESTS=1` 才会真的从 GitHub 克隆、跑 `init.sh --no-game` 和 `init.sh --check`。跑通时必需项 10/10，用的全是临时目录，不碰真实配置。

至于能不能真把游戏跑起来，自动化测不了，我也没打算装模作样地测。测试里跑的都是假组件和假 `git`，真机启动全靠人工验证。

## 构建与安装

Arch 上依赖很少。

```bash
sudo pacman -S --needed base-devel cmake ninja qt6-base qt6-declarative qt6-svg
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON
cmake --build build && ctest --test-dir build --output-on-failure
./build/hyps-hub
```

本地安装不用 root（`./scripts/install-local.sh`），或者用 `packaging/PKGBUILD` 打个包，成品约 378 KiB，安装后约 832 KiB。GitHub Actions 每次提交跑构建与测试，推一个 tag 就自动发 Release。框架是 C++20 + Qt 6 / Qt Quick Controls 2 自定义主题，没有拉 KDE Frameworks 或 Kirigami，GNOME、KDE、niri 下行为一致。

## 明确不做

- **不做 Flatpak / AppImage。** 沙箱对宿主机 GPU 和游戏运行环境有实际限制，没验证过的包我不往出发。
- **不做任意命令执行器。** 只给白名单里的诊断命令。
- **不编造上游没有的功能。** 游戏库、自动安装、Proton 下载，上游本身没有，GUI 里也不会假装有。
- **不做多运行环境模板、配置导入导出。** 在上游重构之前做这些，等于给一栋要拆的房子加阁楼。

现在的版本是 v0.1.7，GPL-3.0-only。上游也是 GPL-3.0-only，但这个项目不含它的源码。运行时由你自己机器上的独立组件提供。

## 结尾聊两句

项目做到现在，回头想想，要说有什么技术含量，多半都在怎么管住手上。别去碰用户自己的 `~/Hyps`，调脚本别偷懒拼 shell 命令，更新和写配置都别干破坏性的事，上游没有的本事更别硬吹。都是些笨功夫，但少踩一个坑是一个。

上游正在计划重构，README 上已经挂着可能有较多的 breaking changes 了。给人家的项目做客户端，迟早都会撞上这种事，上游你管不着。能做的就是尽量收窄耦合面，把跟上游打交道的逻辑全塞进适配层。哪天真变了，咱们只改这一处，总好过满界面找地方打补丁。

如果你也在用 Hyps，欢迎试试；文档在 [`docs/`](https://github.com/K-Blaaaack/Hyps-Hub/tree/main/docs)，从架构、适配层契约到验收记录都写了。

特别鸣谢上游作者 [MoYingJi](https://github.com/MoYingJi)。CLI、初始化逻辑、配置格式和游戏启动的一切都是他踩出来的。这个项目只是在他垒好的东西外面，加了一层能点的壳。
