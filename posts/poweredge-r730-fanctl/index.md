---
title: "Dell PowerEdge R730 风扇手动控制脚本 — 原理与使用"
date: "2026-08-14T12:00:00+08:00"
draft: false
tags: ["PowerEdge", "R730", "IPMI", "iDRAC", "ipmitool", "风扇", "脚本"]
categories: ["技术笔记"]
summary: "用 ipmitool 的 raw 命令接管 R730 风扇转速，按百分比调速，Ctrl+C 中断时自动交还给 iDRAC，附 fanctl.sh 完整源码。"
---

Dell PowerEdge R730 默认让 iDRAC 盯着 CPU 和内存温度自动调风扇，放在机房或者常年高负载的环境里，这套策略挺省心。搬回家用或者平时负载不高就不太友好了，风扇常年维持在一个偏高的转速，声音直往耳朵里钻。

这台机器能用 `ipmitool` 给 iDRAC 发 IPMI `raw` 命令，把风扇控制权从自动策略里拿过来。我写了个小脚本 `fanctl.sh` 干这事，这篇记一下它怎么用、写的时候考虑了哪些坑，完整源码在文末。

## 调速靠哪几条命令

PowerEdge 上的 iDRAC 自带 IPMI（Intelligent Platform Management Interface）带外管理，不用进操作系统，跟机器上装什么系统也没关系。走 IPMI Over LAN（也就是 `lanplus` 接口）在局域网里就能直接给 BMC 下指令。iDRAC 开放了一组 `raw` 入口给厂商私有 OEM 命令用，风扇的手动接管和转速设置就对应这三条。

| 用途 | raw 命令 | 说明 |
|---|---|---|
| 切到手动模式 | `raw 0x30 0x30 0x01 0x00` | 末尾的 `0x00` 表示关掉自动调速，由你接管风扇 |
| 恢复自动模式 | `raw 0x30 0x30 0x01 0x01` | `0x01` 表示交还给 BIOS/iDRAC 自己管 |
| 设置转速 | `raw 0x30 0x30 0x02 0xff 0xXX` | `0xff` 后面跟一个字节，写目标百分比的十六进制值 |

真发起来的时候按这个顺序走就行。

1. 用 `ipmitool -I lanplus` 连上 iDRAC；
2. 发 `0x30 0x30 0x01 0x00` 切到手动模式；
3. 发 `0x30 0x30 0x02 0xff 0xXX` 设目标转速，`0xXX` 是十六进制表示的百分比。

## 脚本拆开看

源码在 [下载 fanctl.sh](./fanctl.sh)，跟文末贴出来的那份完全一致。

### 1. 连接参数

```bash
IP="192.168.31.92"
USER="root"
PASS="calvin"
```

IP、用户名和密码集中放在脚本最上面这三行。`calvin` 是 Dell 服务器的出厂默认密码，第一次用记得改掉。

连接动作我包进了 `ipmi()` 这个函数里。

```bash
ipmi() {
    ipmitool -I lanplus -H "$IP" -U "$USER" -P "$PASS" "$@"
}
```

后面发指令全走它。换机器或者改密码，只用动脚本顶部那一处，不用挨个改命令行。

### 2. 百分比与十六进制的换算

IPMI raw 命令里转速占一个字节（0x00-0xFF），手敲十六进制太别扭，平时想调 35% 就直接输 35，换算交给 `pct2hex`。

```bash
pct2hex() {
    local pct=$1
    local hex
    hex=$(printf '%x' "$pct")
    if (( pct < 16 )); then
        echo "0x0${hex}"
    else
        echo "0x${hex}"
    fi
}
```

它把十进制百分比转成两位十六进制，`35` 变成 `0x23`，`8` 补个前导零变成 `0x08`，保证发给 BMC 的格式整齐。另外还写了个反着算的 `hex2pct`，主流程里其实没调用，留着跟它凑个对称。

### 3. 模式切换与调速

```bash
set_manual() { ipmi $MANUAL_CMD; }   # 切手动
set_auto()   { ipmi $AUTO_CMD; }     # 恢复自动
set_speed()  { ipmi $SPEED_CMD_PREFIX "$hex"; }  # 设转速
```

上面是三个动作最精简的样子，完整脚本里还会顺手打印状态提示。真正发转速的 `set_speed` 带了范围检查，非法输入（`< 1` 或 `> 100`）直接报错返回 1，免得把转速设成 0% 或者超过 100%。

```bash
if (( pct < 1 || pct > 100 )); then
    _ speed_err
    return 1
fi
```

### 4. 用 trap 接住 Ctrl+C

手动模式下风扇归你管，iDRAC 不会帮你根据温度往上拉转速。这时候直接按 `Ctrl+C` 把脚本强退掉，风扇就会一直停在刚才设的那个低转速上，接着跑高负载就有过热风险。

处理办法是挂一个 `trap`。

```bash
toggle_manual_trap() {
    _ trap_msg
    set_auto
    exit 0
}

trap toggle_manual_trap SIGINT SIGTERM
```

收到 `SIGINT` 或 `SIGTERM` 信号时，先执行恢复自动模式再退出。交互模式下正常输命令退出，也会先走一遍恢复自动的逻辑。

有个边界得说清楚，trap 只管这两个信号。完整脚本开头开了 set -e，交互模式下要是输了越界数字触发上面那个返回 1，或者按 Ctrl+D 让 read 读到文件尾，脚本会因为报错直接退出，信号 trap 并不会触发，风扇还留在手动模式。真碰上了，重新跑一下带 auto 参数的命令就能交回去。

### 5. 中英双语输出

脚本启动时读 `$LANG` 和 `$LANGUAGE` 环境变量判断语言，里面带 `zh` 或 `cn`（大小写各匹配了一遍）就用中文，否则用英文。所有提示文案统一塞在 `_()` 函数里用 case 查表，想改哪句提示直接去那一个函数里找就行。进了交互模式也能随时敲 `lang zh` 或 `lang en` 切换。

### 6. 两种使用方式

**交互模式**（不带参数直接运行）

```bash
./fanctl.sh
```

跑起来进入 `fanctl>` 提示符，能敲的东西都在下面。

- 输 `1-100` 里的数字直接按百分比调速；
- 输 `auto` 会先恢复一次自动模式，紧接着再切回手动，相当于把手动接管状态重置一遍；
- 输 `status` 查看当前的 IP、用户名和运行模式；
- 输 `lang zh|en` 切换中英文提示；
- 输 `exit`、`quit` 或 `q` 退出，退出前会先恢复自动模式；
- 直接按 `Ctrl+C` 也一样，恢复自动后退出。

**单命令模式**（带一个参数）

```bash
./fanctl.sh 35        # 一键把风扇调到 35%
./fanctl.sh auto      # 恢复自动控制
./fanctl.sh status    # 查看状态
./fanctl.sh help      # 查看帮助
```

适合塞进开机脚本、cron 或者一键脚本里调用。比如开机自动降噪，直接写 `fanctl.sh 25`。

单命令模式跑完调速命令退出时不会自动切回自动模式，转速会留在你刚设的值上，不然定时任务就没法用了（传 `auto` 参数本身就是要切回自动，除外）。只有跑命令中途被打断、收到中断信号时，才会触发 trap 交还控制权。

## 使用前提

- 本机装有 `ipmitool`（Arch 下用 `pacman -S ipmitool` 安装）；
- 局域网能通到 iDRAC 的 IPMI 端口（623/UDP），并且 iDRAC 设置里启用了 LAN 上的 IPMI；
- 脚本用的是 lanplus 网络协议跟 BMC 通信，不依赖本机的 IPMI 内核驱动模块，不过一般发行版也都自带。

## 注意事项

- **温度保护归你管了**。手动模式取消了 iDRAC 按温度自动调速的保护，转速压太低，碰上高温高负载可能过热甚至关机。建议平时下限放在 20% 以上，跑重活的时候留只眼睛看温度。
- 脚本一启动就会先测连接并切到手动模式。交互模式退出和收到中断信号时会恢复自动；单命令模式跑完调速命令正常结束时会保留当前手动转速，这点跟单纯敲一条一次性 raw 命令要区分清楚。
- iDRAC 的 `raw 命令` 属于厂商私有 OEM 指令，不同代际、不同型号可能对不上。这份脚本针对 R730（iDRAC8）验证过，换别的机器用之前先查清楚命令。
- 默认密码 `calvin` 要是还没改，局域网里别的机器也能连上来控制你的风扇，甚至远程开关机。务必先改密码再长期用。

## 完整源码

```bash
#!/bin/bash
set -e

IP="192.168.31.92"
USER="root"
PASS="calvin"

MANUAL_CMD="raw 0x30 0x30 0x01 0x00"
AUTO_CMD="raw 0x30 0x30 0x01 0x01"
SPEED_CMD_PREFIX="raw 0x30 0x30 0x02 0xff"

detect_lang() {
    local lang="${LANG:-}${LANGUAGE:-}"
    if [[ "$lang" == *zh* || "$lang" == *ZH* || "$lang" == *cn* || "$lang" == *CN* ]]; then
        CURRENT_LANG="zh"
    else
        CURRENT_LANG="en"
    fi
}
detect_lang

_() {
    local key="$1"; shift
    case "$key" in
        test_conn)    [[ "$CURRENT_LANG" == "zh" ]] && echo -n "正在测试 IPMI 连接到 ${IP}... "        || echo -n "Testing IPMI connection to ${IP}... " ;;
        ok)           [[ "$CURRENT_LANG" == "zh" ]] && echo "成功"                                     || echo "OK" ;;
        failed)       [[ "$CURRENT_LANG" == "zh" ]] && echo "失败"                                     || echo "FAILED" ;;
        manual_on)    [[ "$CURRENT_LANG" == "zh" ]] && echo -n "切换到手动风扇控制... "                || echo -n "Switching to manual fan control... " ;;
        auto_on)      [[ "$CURRENT_LANG" == "zh" ]] && echo -n "恢复到自动风扇控制... "                || echo -n "Restoring automatic fan control... " ;;
        done)         [[ "$CURRENT_LANG" == "zh" ]] && echo "完成"                                     || echo "Done" ;;
        speed_err)    [[ "$CURRENT_LANG" == "zh" ]] && echo "错误: 百分比必须在 1-100 之间"            || echo "ERROR: percentage must be 1-100" ;;
        set_speed)    [[ "$CURRENT_LANG" == "zh" ]] && echo -n "设置风扇速度为 $1% ($2)... "          || echo -n "Setting fan speed to $1% ($2)... " ;;
        re_manual)    [[ "$CURRENT_LANG" == "zh" ]] && echo "重新启用手动模式..."                       || echo "Re-enabling manual mode..." ;;
        trap_msg)     [[ "$CURRENT_LANG" == "zh" ]] && echo "检测到中断信号，恢复自动模式并退出..."    || echo "Caught interrupt, restoring auto mode and exiting..." ;;
        exit_msg)     [[ "$CURRENT_LANG" == "zh" ]] && echo "恢复自动模式并退出..."                     || echo "Restoring auto mode and exiting..." ;;
        title)        [[ "$CURRENT_LANG" == "zh" ]] && echo "IPMI 风扇控制 - 交互模式"                  || echo "IPMI Fan Control - Interactive Mode" ;;
        info)        [[ "$CURRENT_LANG" == "zh" ]] && echo "Power By K-Black"                  || echo "Power By K-Black" ;;
        prompt_text)  [[ "$CURRENT_LANG" == "zh" ]] && echo "输入风扇速度 (1-100), 'auto', 'status', 'exit', 'lang zh|en'"     || echo "Enter fan speed (1-100), 'auto', 'status', 'exit', 'lang zh|en'" ;;
        ctrlc_note)   [[ "$CURRENT_LANG" == "zh" ]] && echo "Ctrl+C 恢复自动模式并退出。"              || echo "Ctrl+C restores auto and exits." ;;
        invalid)      [[ "$CURRENT_LANG" == "zh" ]] && echo "无效输入: 请输入 1-100, 'auto', 'status', 'exit', 'lang zh|en'"  || echo "Invalid input: enter 1-100, 'auto', 'status', 'exit', 'lang zh|en'" ;;
        lang_sw)      [[ "$CURRENT_LANG" == "zh" ]] && echo "语言已切换为: 中文"                        || echo "Language switched to: English" ;;
        lang_usage)   [[ "$CURRENT_LANG" == "zh" ]] && echo "用法: lang zh|en    当前语言: ${CURRENT_LANG}" || echo "Usage: lang zh|en    Current: ${CURRENT_LANG}" ;;
        status_header) [[ "$CURRENT_LANG" == "zh" ]] && echo "--- 当前状态 ---"                          || echo "--- Current Status ---" ;;
        status_ip)    [[ "$CURRENT_LANG" == "zh" ]] && echo "IP:    ${IP}"                               || echo "IP:    ${IP}" ;;
        status_user)  [[ "$CURRENT_LANG" == "zh" ]] && echo "用户:  ${USER}"                             || echo "User:  ${USER}" ;;
        status_mode)  [[ "$CURRENT_LANG" == "zh" ]] && echo "模式:  手动"                                || echo "Mode:  manual" ;;
        help_usage)   [[ "$CURRENT_LANG" == "zh" ]] && echo "用法:"                                     || echo "Usage:" ;;
        help_fan)     [[ "$CURRENT_LANG" == "zh" ]] && echo "  fan               按百分比设置速度 (1-100)，自动转换为十六进制" || echo "  fan               set speed by percentage (1-100), converts to hex automatically" ;;
        help_auto)    [[ "$CURRENT_LANG" == "zh" ]] && echo "  auto              恢复自动风扇控制"      || echo "  auto              restore automatic fan control" ;;
        help_status)  [[ "$CURRENT_LANG" == "zh" ]] && echo "  status            显示当前设置"          || echo "  status            show current settings" ;;
        help_lang)    [[ "$CURRENT_LANG" == "zh" ]] && echo "  lang zh|en        切换语言"               || echo "  lang zh|en        switch language" ;;
        help_exit)    [[ "$CURRENT_LANG" == "zh" ]] && echo "  exit / quit / q   退出脚本"             || echo "  exit / quit / q   exit script" ;;
        separator)    echo "===================================" ;;
    esac
}

ipmi() {
    ipmitool -I lanplus -H "$IP" -U "$USER" -P "$PASS" "$@"
}

pct2hex() {
    local pct=$1
    local hex
    hex=$(printf '%x' "$pct")
    if (( pct < 16 )); then
        echo "0x0${hex}"
    else
        echo "0x${hex}"
    fi
}

hex2pct() {
    local hex=$1
    printf '%d' "$hex"
}

test_conn() {
    _ test_conn
    if ipmi mc info &>/dev/null; then
        _ ok
    else
        _ failed
        exit 1
    fi
}

set_manual() {
    _ manual_on
    ipmi $MANUAL_CMD
    _ done
}

set_auto() {
    _ auto_on
    ipmi $AUTO_CMD
    _ done
}

set_speed() {
    local pct=$1
    if (( pct < 1 || pct > 100 )); then
        _ speed_err
        return 1
    fi
    local hex
    hex=$(pct2hex "$pct")
    _ set_speed "$pct" "$hex"
    ipmi $SPEED_CMD_PREFIX "$hex"
    _ done
}

cmd_status() {
    _ status_header
    _ status_ip
    _ status_user
    _ status_mode
}

cmd_help() {
    _ help_usage
    _ help_fan
    _ help_auto
    _ help_status
    _ help_lang
    _ help_exit
}

toggle_manual_trap() {
    echo ""
    _ trap_msg
    set_auto
    exit 0
}

trap toggle_manual_trap SIGINT SIGTERM

test_conn
set_manual

run_cmd() {
    case "$1" in
        auto)
            set_auto
            ;;
        status)
            cmd_status
            ;;
        help|'?'|h|--help|-h)
            cmd_help
            echo ""
            _ prompt_text
            exit 0
            ;;
        lang|lang\ *)
            arg="${1#lang}"
            arg="${arg# }"
            case "$arg" in
                zh|cn|中文) CURRENT_LANG="zh" ;;
                en)         CURRENT_LANG="en" ;;
            esac
            ;;
        ''|*[!0-9]*)
            _ invalid
            exit 1
            ;;
        *)
            set_speed "$1"
            ;;
    esac
}

if [[ $# -gt 0 ]]; then
    test_conn
    trap toggle_manual_trap SIGINT SIGTERM
    run_cmd "$1"
    exit 0
fi

echo ""
_ title
_ separator
_ info
_ separator
cmd_help
echo ""
_ ctrlc_note
echo ""

while true; do
    read -r -p "fanctl> " input
    case "$input" in
        exit|quit|q)
            _ exit_msg
            set_auto
            exit 0
            ;;
        auto)
            set_auto
            _ re_manual
            set_manual
            ;;
        status)
            cmd_status
            ;;
        help|'?'|h)
            cmd_help
            ;;
        lang|lang\ *)
            arg="${input#lang}"
            arg="${arg# }"
            case "$arg" in
                zh|cn|中文)
                    CURRENT_LANG="zh"
                    _ lang_sw
                    ;;
                en)
                    CURRENT_LANG="en"
                    _ lang_sw
                    ;;
                '')
                    _ lang_usage
                    ;;
                *)
                    _ lang_usage
                    ;;
            esac
            ;;
        ''|*[!0-9]*)
            _ invalid
            ;;
        *)
            set_speed "$input"
            ;;
    esac
done
```

下载在 [fanctl.sh](./fanctl.sh)，记得把里面的 IP 和密码换成你自己的。

脚本本身没什么玄机。真被 `Ctrl+C` 打断的时候，顶用的是那个 `trap`。

它到现在也不会自己看温度，转速设多少全靠你手上的判断。所以 `auto` 别嫌麻烦，编译、压测、夏天最热的那几天，先交回 iDRAC 再说。

至于噪音，别指望 R730 能安静到放进卧室。默认策略跟手动 20% 之间的差距，是耳朵一听就知道的那种，我觉得够了。
