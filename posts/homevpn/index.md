---
title: "homevpn：异地组网 + 三地出口切换"
date: "2026-09-23T20:00:00+08:00"
draft: false
tags: ["VPN", "OpenVPN", "Shadowsocks", "组网", "透明代理", "iptables", "脚本"]
categories: ["技术笔记"]
summary: "用一台广州云服务器做 OpenVPN 枢纽，把家里的机器、本地主力机和随行的 ThinkPad 组进同一张网，再用一个自己写的 bash 脚本切换 local、home、gzhou 三地出口。"
---

家里放着一台 `potatoserver`（家宽网关），本地有我的主力机 PotatoPC，身边随身带一台 ThinkPad T480。三台机器散在三个地方，平时就想让它们跟待在同一个局域网里一样互相访问，公网出口也能按心情换。想走家里宽带就走家里宽带，想借广州机房出去也行。

后来拿一台广州阿里云服务器当 OpenVPN 枢纽，自己写了个 bash 脚本 `homevpn` 专门管出口切换。下面把拓扑、跑通的原理、踩过的坑和日常运维方法都记一下。

## 一句话总览

`homevpn` 就干两件事，把设备接进**广州阿里云 OpenVPN 枢纽**做异地组网，再按需要切公网出口。

- **组网**，设备之间走 `10.xxx.xxx.0/24` 互访，跨隧道也能摸到家里内网的 `192.xxx.xxx.0/24`（默认直连 potatoserver）
- **出口（egress）三选一**
  - `local`，走本机自己接的宽带
  - `home`，走**家里宽带透明代理**（本机 TCP → 隧道 → 家里 potatoserver 的 ss-server → 家宽出口）
  - `gzhou`，从广州阿里云机房出去（经 `10.xxx.xxx.1` 服务器 NAT）
- **家网路径（path）**，`direct` 走 `10.xxx.xxx.2` 直连 potatoserver ／ `relay` 走 `10.xxx.xxx.1` 广州中继

> ⚠️ **homevpn 跟 FlClash（代理客户端）完全是两码事，别混着开。** FlClash 一旦跑起来，它的路由表就会把 `10.xxx.xxx.x` / `192.xxx.xxx.x` 的流量劫走。用 homevpn 之前记得先关 FlClash（脚本里有 `warn_clash` 检测提醒）。

## 拓扑

```
                        广州阿里云 <公网 IP>
        OpenVPN hub 1145/udp · tls-crypt 纯证书 · tun0=10.xxx.xxx.1
        服务器 NAT: 10.xxx.xxx.0/24 → eth0（gzhou 出口在此）
                                 │
 ┌──────────────────────────────┼──────────────────────────────┐
 │                              │                              │
 potatoserver                 PotatoPC                       T480
 10.xxx.xxx.2                 10.xxx.xxx.3                   10.xxx.xxx.6
```

| 节点 | 隧道 IP | 所在地 / 角色 |
|---|---|---|
| `potatoserver` | `10.xxx.xxx.2` | 家里 · 家宽网关（局域网 `192.xxx.xxx.131`），跑 ss-server，home 出口的终点就在这儿 |
| `PotatoPC` | `10.xxx.xxx.3` | 本地，主力机 |
| `T480` | `10.xxx.xxx.6` | 本地（随行），局域网 `192.xxx.xxx.43` |

- 隧道按 hub-spoke 分流，默认路由照样走本机宽带，只有 `10.xxx.xxx.0/24` 和 `192.xxx.xxx.0/24` 这两段进隧道
- 去家网的路由备了两条，客户端 conf 里写死直连（metric 50）优先，服务器 push 下来的中继路由（metric 100）兜底

当初特意没做成全局代理。隧道只接管设备互访和去家网的流量，别的流量照常走本机宽带。所以执行 `homevpn on` 之后网速基本不受影响，单纯多了一张内网。

## 组件清单

### 服务器（广州阿里云）

| 组件 | 说明 |
|---|---|
| `openvpn@server.service` + `iptables-openvpn.service` | OpenVPN 服务端，1145/udp，纯证书 + tls-crypt（easy-rsa），顺带管防火墙规则 |
| tun0=10.xxx.xxx.1/24 | 服务器当 hub；开了 `ip_forward=1` |
| NAT masquerade | `10.xxx.xxx.0/24 → eth0`（gzhou 出口的 NAT 在这做） |
| push 家网路由 | `route 192.xxx.xxx.0 255.255.255.0`（不带网关，2.x/3.x 客户端都认，统一走 10.xxx.xxx.1 中继） |
| 客户端档案 | `potato_pc_me=10.xxx.xxx.3`、`tpt480_me=10.xxx.xxx.6`、`phone_pkg110_me`、`phone_ace5_me`、`potato_server_home=10.xxx.xxx.2` 等 |

### potatoserver（家里，10.xxx.xxx.2 / 192.xxx.xxx.131）

| 组件 | 说明 |
|---|---|
| `shadowsocks-libev-server@homepipe` | ss-server 绑在 `10.xxx.xxx.2:8388`，aes-256-gcm，**home 出口的服务端** |
| `/etc/shadowsocks-libev/homepipe.json` | 配置文件；drop-in `bind.conf` 里用 `-s 10.xxx.xxx.2` 强绑地址，再加 `After=openvpn-client@potato_server_home`（等 tun0 起来再启动，免得回退绑到回环地址上） |
| 权限坑 | 模板默认 `DynamicUser`，读不了 600 权限的文件，把配置改成 644 才解决 |
| UFW | `allow in on tun0 to any port 8388 proto tcp`（只放行从隧道进来的连接，不对 LAN 暴露） |
| `/etc/ufw/before.rules` | `POSTROUTING -s 10.xxx.xxx.0/24 -o <家宽网卡> -j MASQUERADE`（做出家宽的 NAT） |
| dante SOCKS（手机备用） | `socks5://10.xxx.xxx.2:1080`（账号密码存在 potatoserver 本地） |
| ss 密码源 | potatoserver 上一个 600 权限的文件，两端共用 |

### 客户端（PotatoPC / T480）

两台机器的客户端配置结构是一样的。

| 组件 | 说明 |
|---|---|
| OpenVPN 服务 | `openvpn-client@potato_pc_me`（PotatoPC）、`openvpn-client@potato_tpt480_me`（T480），都设了 enabled 开机自连 |
| 隧道 IP | PotatoPC 是 `10.xxx.xxx.3`，T480 是 `10.xxx.xxx.6` |
| 客户端 conf | `/etc/openvpn/client/<档案名>.conf` 加同名 `.pw`（存私钥密码） |
| conf 家网路由行 | `route 192.xxx.xxx.0 255.255.255.0 10.xxx.xxx.2 50` 配上 `route-metric 100`（直连 metric 50 优先，push 下来的中继 100 兜底） |
| homevpn 脚本 | 放在 `/usr/local/bin/homevpn`，每台机器唯一要改的就是 `SVC=openvpn-client@<档案名>` 这一行 |
| ss-redir 配置 | `/etc/shadowsocks/homepipe.json`，里面写 `server 10.xxx.xxx.2:8388`、本地监听 `127.0.0.1:12345`、aes-256-gcm、`mode: tcp_only` |
| ss-redir 服务 | `shadowsocks-libev-redir@homepipe`（**不开机自启**，只在 home 模式拉起来） |
| ss-redir 包 | 用的 AUR `shadowsocks-libev-static` 3.3.6-1（官方 shadowsocks-rust 没有 redir 子命令才选它）。T480 上的 `/usr/bin/ss-redir` 是个**孤文件（无 pacman 包属主）**，当时从 PotatoPC 直接拷过来的；要重装就用同一个 AUR 包 |
| 状态文件 | `/run/homevpn/{mode,localgw}` |

两份脚本除了 `SVC` 那行和开头注释不一样，剩下的完全相同，改完要用 `diff` 核对一遍。

## 命令语义

```
homevpn                    # 无参数 + 终端 → 进入交互菜单（1状态/2开/3关/4local/5home/6gzhou/7direct/8relay/0退出）
homevpn on | off | status  # 隧道开关 / 状态汇总
homevpn link local|home|gzhou   # 切出口
homevpn path direct|relay       # 切家网走向（现已冗余）
homevpn menu                    # 强制进入菜单
```

脚本里写死的常量（两台机器一致，只有 `SVC` 不同）。

| 变量 | 值 | 含义 |
|---|---|---|
| `SVC` | `openvpn-client@potato_pc_me` / `openvpn-client@potato_tpt480_me` | 隧道服务名 |
| `STATE` | `/run/homevpn` | 状态目录（重启就清空） |
| `VPNIP` | 隧道外层对端 IP | 给 `pin_transport` 用 |
| `GW_HOME` / `GW_GZ` | `10.xxx.xxx.2` / `10.xxx.xxx.1` | 家宽网关 / 广州服务器 |
| `HOME_NET` / `HOME_HOST` | `192.xxx.xxx.0/24` / `192.xxx.xxx.131` | 家网段 / 家网探活设备 |
| `SS_SVC` / `SS_PORT` | `shadowsocks-libev-redir@homepipe` / `12345` | 透明代理客户端 |

脚本跑起来时有几个关键动作得知道。

- **启动检查**，一开头就跑 `sudo -n true || sudo true` 拿 sudo 权限（没有 tty 的远程调用可以用 `echo '<密码>' | sudo -S homevpn ...`）
- **`on`**，先把隧道拉起来，等 tun0 就绪（最多 15s），接着 `pin_transport`，再按 `mode` 里存的记录恢复上次出口（home 就挂链加起 ss-redir，gzhou 就加 tun0 默认路由）
- **`off`**，停隧道，顺手清 HOMEVPN 链、停 ss-redir、删掉 tun0 默认路由，把网络还给本机宽带，mode 改成 local
- **`pin_transport`**，把外层对端 IP 钉成 `via 本机网关 dev 本机网卡`（免得外层 UDP 1145 被隧道自己的路由吞进去，绕成回环）
- **状态文件**，`/run/homevpn/mode` 记当前模式（local/home/gzhou），`localgw` 记本机网关加网卡（比如 `192.xxx.xxx.1 wlan0`）

`pin_transport` 这段最容易被人忽略，也最容易出事。隧道里的**内层**流量走 tun0，可隧道的**外层** UDP 包得走本机物理网卡出公网。要是切完默认路由，外层包也跟着钻进 tun0，就成了自己套自己的死循环。给对端 IP 单独钉一条 `/32` 主机路由，省事，也最稳。

## 家里宽带透明代理原理（home 出口）★

home 模式怎么让流量从家宽出去，看下面这条链路就清楚了。

```
应用 TCP 出站
  → iptables -t nat OUTPUT → HOMEVPN 链
      ├─ 目的在豁免段（见下）→ RETURN（直走原路由）
      └─ 其余 TCP → REDIRECT --to-ports 12345
  → ss-redir（127.0.0.1:12345）加密
  → 走 tun0 到 10.xxx.xxx.2:8388（目的在 10/8 豁免段，不会被二次 REDIRECT → 天然防环）
  → potatoserver 的 ss-server 解密
  → 走家宽出公网（出口 = 家里宽带）
```

- **HOMEVPN 链规则**（在 `iptables -t nat` 里），豁免 `0.0.0.0/8, 10.0.0.0/8, 127.0.0.0/8, 169.254.0.0/16, 172.16.0.0/12, 192.168.0.0/16, 224.0.0.0/4, 240.0.0.0/4`，剩下的 TCP 走 `-p tcp -j REDIRECT --to-ports 12345`
- 往 `OUTPUT` 挂链时先用 `-C` 判重再 `-A`，重复执行也不会挂多份
- **只覆盖 TCP**；UDP、DNS、ping 照常走本机（ss 配置里是 `mode: tcp_only`）
- 切回 `local`、`gzhou` 或者直接 `off` 时，会清链加停 ss-redir，不留残余规则
- 防回环也备了两手。ss-redir 发往 `10.xxx.xxx.2` 的目标落在 `10/8` 豁免段里，不会被二次 REDIRECT；同时 `pin_transport` 保证外层 UDP 直连服务器

这里用的是 `nat` 表的 `REDIRECT` 目标，**内核里得有完整的 NAT 支持**（`CONFIG_NF_NAT_REDIRECT=y`、`nf_nat`、`xt_nat` 这些）。我就在这上面栽过跟头。`link home` 明明显示执行成功，`iptables` 规则也好好挂着，流量就是纹丝不动。

查了半天，根子在 T480 那台机器上，它的精简内核把 NAT 模块误裁掉了。具体怎么修的写在另一篇 [T480 定制内核修正记录](/posts/t480-custom-kernel/) 里了。

## 路由与 metric 拓扑

| 用途 | 路由 | metric | 备注 |
|---|---|---|---|
| 本机默认（DHCP） | `default via <本机网关> dev <网卡>` | 100 | 系统自动加 |
| gzhou 出口 | `default via 10.xxx.xxx.1 dev tun0` | **50** | 2026-09-23 改的（原来 200，压不过 DHCP 100） |
| 恢复本机宽带 | `default via <本机网关> dev <网卡>` | 300 | 脚本加的（跟 DHCP 100 并存，出口意思一样） |
| 家网直连 | `192.xxx.xxx.0/24 via 10.xxx.xxx.2 dev tun0` | 50 | 客户端 conf 静态写死，永远优先 |
| 家网中继（push） | `192.xxx.xxx.0/24 via 10.xxx.xxx.1 dev tun0` | 100 | 服务器 push 下来兜底 |

> **2026-09-23 修复记录**，`gzhou` 原来用的是 metric 200，一旦主网卡 DHCP 默认路由是 metric 100，tun0 这条就被压下去，实际出口还是本机宽带（T480 第一次实测就暴露了；我主力机以前连的网络 metric 碰巧是 300，一直没露馅）。后来把两机脚本里 `cmd_link gzhou` 和 `cmd_on` 的 tun0 默认路由都改成 **metric 50**，压过常规 DHCP 默认路由。

这个 bug 藏得挺典型。在主力机上看着能用，纯粹因为那台机器当时连的网络默认路由 metric 是 300。换台机器、换个网络，同一套代码当场失效。给 metric 取值，得压得比任何可能出现的 DHCP 值都小，光比眼下这台机器的值小没用。

## 三出口实测（2026-09-23，本地 192.xxx.xxx.x 网络）

| 出口 | 路径 | 出口 IP | 两机验证 |
|---|---|---|---|
| `local` | 本机宽带直连 | `223.xxx.xxx.xxx`（本地网络） | 本机 ✓ T480 ✓ |
| `home` | TCP→10.xxx.xxx.2:8388→家里宽带 | `119.xxx.xxx.xxx`（家里宽带，动态 IP，9-13 时是 `119.xxx.xxx.xxx`） | 本机 ✓ T480 ✓ |
| `gzhou` | tun0→10.xxx.xxx.1→服务器 NAT | `8.xxx.xxx.xxx`（广州阿里云） | 本机 ✓ T480 ✓ |

脚本里自带验证，执行 `homevpn link <x>` 后会自动跑 `curl -4 --noproxy '*' https://myip.ipip.net` 查出口；家网探活就 `ping 192.xxx.xxx.131`（直连延迟 36-43ms）。

记得带上 `--noproxy '*'`。不加它，`curl` 会去读环境变量里的代理设置，测出来的出口 IP 就不准了。

## 部署到新设备清单

拿 T480 举例。

1. 服务器签发证书 → 取 `.ovpn` → 装 openvpn → 放到 `/etc/openvpn/client/<名>.conf` 加 `.pw` → 启用 `openvpn-client@<名>`
2. conf 末尾加上 `route 192.xxx.xxx.0 255.255.255.0 10.xxx.xxx.2 50`（可选，加了直连优先）
3. 拷 `/usr/local/bin/homevpn` → 改掉 `SVC=openvpn-client@<名>`
4. 拷 `/etc/shadowsocks/homepipe.json`，并确保 `ss-redir` 和 `shadowsocks-libev-redir@.service` 都就位（AUR `shadowsocks-libev-static`）
5. 跑 `homevpn on`，再用 `link home/gzhou/local` 把三个出口都验一遍

## 运维速查

```bash
# 状态一览（隧道/出口/家网/家网探活）
homevpn status

# 切家里宽带出口（透明代理）
sudo homevpn link home
# 切回本机宽带
sudo homevpn link local
# 广州出口
sudo homevpn link gzhou

# 无 tty 远程执行（如从本机 ssh 到 T480）
ssh kb@192.xxx.xxx.43 "echo '<密码>' | sudo -S /usr/local/bin/homevpn link home"
```

### 故障排查

| 症状 | 检查 |
|---|---|
| 隧道起不来 | 跑 `journalctl -u openvpn-client@<名> -n 40` 看日志；确认 FlClash 关了；冷启动第一次 TLS 超时后 2s 自动重连属于正常现象 |
| `link home` 没效果 | 查 `systemctl is-active shadowsocks-libev-redir@homepipe`；查 `sudo iptables -t nat -L HOMEVPN`；看 `ss-redir` 有没有在跑；再确认**内核 NAT 模块齐不齐** |
| `link gzhou` 出口还是本机 | 跑 `ip route show default` 看 tun0 默认路由 metric 是否为 50、是否为最小 |
| 家网不通 | 看 `ip route \| grep 192.xxx.xxx`（正常应该 via 10.xxx.xxx.2 metric 50）；再 `ping 192.xxx.xxx.131` 试试 |
| 想全部复原 | 执行 `homevpn off`（清链、停 ss-redir、恢复本机宽带、删 tun0 默认路由一次做完） |
| 远程 sudo 报没权限 | 前面加上 `echo '<密码>' \| sudo -S` |

## 已知限制与注意事项

1. **`home` 出口只管 TCP**（ss 配的是 `tcp_only`），UDP、DNS、ping 都走本机，个别走 UDP 的应用没法借家里宽带出去
2. **`path direct/relay` 已经冗余了**，家网路由现在归 openvpn 自己管（直连 50 加中继 100，默认直连优先）；`path` 命令只做临时覆盖，隧道重连就自动还原，留着纯粹为了兼容
3. **FlClash 冲突**，FlClash 开着会劫持 `10.xxx.xxx.x` / `192.xxx.xxx.x`，所以用 homevpn 前先关掉（脚本会弹警告）
4. **T480 的 ss-redir 是孤文件**（没有包属主），Pacman 管不着它，清理系统时可能被误删；要重装就用 AUR `shadowsocks-libev-static`，或者直接从 PotatoPC 把 `/usr/bin/ss-redir` 重新拷一份
5. **家宽出口 IP 是动态的**，家里宽带 IP 会轮换（当前段 `119.xxx.xxx.xxx`），查出口以 `curl myip.ipip.net` 实际返回的值为准
6. **两台机器的脚本得保持同步**（只差 `SVC` 那行），改完用 `diff` 核对
7. **依赖内核 NAT**，`link home` 需要内核有完整 NAT 支持（`nf_nat` / `xt_nat` / `NF_NAT_REDIRECT`），每次换内核后都要重新测一遍

> 📌 **关于凭据**，文中隐去了所有密码、私钥口令、ss 共享密钥和公网 IP 的完整值，只留了网段和特征。实际运维请以本机保存的原始白皮书为准。

## 变更记录

| 日期 | 变更 |
|---|---|
| 2026-09-13 | 方案建立，OpenVPN 组网 + ss 透明代理（废弃 DSCP 方案改 ss-redir）+ homevpn 脚本（菜单/三出口/path）+ 服务器 push 家网路由 |
| 2026-09-23 | T480 部署 homevpn（SVC 改成 `potato_tpt480_me`，其余原样照搬）；**修好 gzhou metric 200→50**（两机同步改）；两机三个出口实测全绿 |

这套东西全踩在系统底层上。`iptables` 的 nat 表、路由 metric 优先级、内核的 NAT 模块、OpenVPN 的外层路由防环，哪一环掉链子，表现出来的毛病都一样。

命令成功了，但没效果。

下次再动 T480 那颗内核，`link home` 这条路我还得从头再验一遍。
