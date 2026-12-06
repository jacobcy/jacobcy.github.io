---
title: 用 Tailscale 把家里的 Mac mini 变成随身服务器（附代理共存方案）
date: 2026-12-06 21:30:00
tags:
  - Tailscale
  - macOS
  - 远程办公
  - 运维
categories:
  - 运维
---

> 写在前面：这是我早前远程使用家里 Mac mini 的完整方案，跑通用了很久。2026 年底我已经换成了 agent 直连方案（Codex 桌面直接操作 Mac mini、微信指挥家里干活），不再手动 SSH 上机器，这套方案正式退役。留档给有自建网关需求的朋友——尤其是想在外面安全访问家里 LiteLLM 这类 API 网关的场景，它依然好用。

## 背景

Mac mini 放在家里当服务器，人在外面时面临经典问题：没有公网 IP（或不想暴露端口）、frp 要多维护一台跳板、SSH 直连家庭宽带既麻烦又不安全。

Tailscale（基于 WireGuard 的组网服务）解决了大半：两台设备登录同一账号，各自拿到一个 `100.x.y.z` 的内网 IP，中间打洞直连，流量端到端加密。配合 `tailscale up --ssh`，连 SSH 配置都省了。

## 一、基础安装

### 服务端（Mac mini，通过 SSH 操作）

```bash
# 普通用户身份安装
brew update && brew install tailscale

# 建软链，让系统能找到命令
sudo ln -s /opt/homebrew/bin/tailscale /usr/local/bin/tailscale
sudo ln -s /opt/homebrew/sbin/tailscaled /usr/local/bin/tailscaled

# 手动拉起守护进程并登录（会输出一个 login.tailscale.com 链接，浏览器打开授权）
sudo tailscaled > /dev/null 2>&1 &
sudo tailscale up --accept-routes --ssh

# 拿到 tailnet IP
tailscale ip -4
```

### 客户端（有界面的笔记本）

```bash
brew install --cask tailscale
```

菜单栏点图标登录同一账号即可。

**一个省事的技巧**：`tailscale up --ssh` 开启后，Tailscale 自带 SSH 认证，以后 `ssh user@100.x.y.z` 直接连，frp 都不用了。

## 二、和代理软件共存（真正的难点）

家里笔记本上跑着 Karing / Sing-box 这类代理，它们的 TUN 网卡会和 Tailscale 打架：DNS 被劫持导致证书报错、`100.x` 内网流量被代理截走。解法是**两边各让一步**：

### 服务端：改用用户态网络（Userspace Networking）

不抢占 TUN 网卡，改成用户态运行 + SOCKS5 本地代理。修改 `/Library/LaunchDaemons/homebrew.mxcl.tailscale.plist`，核心参数：

```xml
<key>ProgramArguments</key>
<array>
    <string>/opt/homebrew/bin/tailscaled</string>
    <string>--tun=userspace-networking</string>
    <string>--socks5-server=localhost:1055</string>
    <string>--state=/opt/homebrew/var/lib/tailscale/tailscaled.state</string>
</array>
```

然后重载服务并激活：

```bash
sudo launchctl unload -w /Library/LaunchDaemons/homebrew.mxcl.tailscale.plist 2>/dev/null
sudo launchctl load -w /Library/LaunchDaemons/homebrew.mxcl.tailscale.plist

# 禁止 DNS 劫持 + 开启 SSH
sudo tailscale up --reset --accept-dns=false --ssh
```

**关键一步**：用户态模式下没有完整网卡，访问 Docker 里服务要显式映射端口（以 LiteLLM 的 4000 端口为例）：

```bash
tailscale serve --bg --tcp 4000 127.0.0.1:4000
# 取消映射：tailscale serve --tcp=4000 off
```

### 客户端：禁 DNS 接管 + 代理分流

```bash
sudo tailscale up --reset --accept-dns=false
```

代理侧（Karing / Sing-box 界面或配置）加三条规则：

1. 路由：目标 IP `100.64.0.0/10` → **DIRECT 直连**
2. DNS Fake-IP Filter：加入 `100.64.0.0/10`，防止内网 IP 被虚假化
3. 开启「绕过局域网（Bypass LAN）」

## 三、稳定性守护

长期跑的服务最怕进程悄悄挂掉。我的做法是两层：

1. **launchd 固化**：`KeepAlive + RunAtLoad`，开机自启、崩了自动拉起
2. **看门狗脚本**：一个 tmux 里跑的 `tsu` 包装脚本，定时 ping 一个稳定的 tailnet 节点，连续失败 3 次就自动 `restart`，全过程写日志

核心思路一句话：**不要信任任何长期进程，用 watchdog + 自动重启兜底**。（脚本全文需要的话可以单独整理一篇。）

## 四、验证流程（照着跑一遍就知通没通）

```bash
# 1. 节点状态（预期：active）
tailscale status | grep macmini-1

# 2. 端口连通（预期：succeeded）
nc -vz 100.112.203.89 4000

# 3. 应用层（预期：返回模型列表 JSON）
curl http://100.112.203.89:4000/v1/models

# 4. Tailscale 内置 SSH（免配置直连）
tailscale ssh username@100.112.203.89
```

注意：**用户态模式不支持 ICMP**，`ping` 不通是正常的，用 `nc` / `curl` 验证。

## 五、踩过的坑

1. **SSH 闪断**：`tailscale up` 改路由时，走公网 IP 的 SSH 会闪断几秒——先在 tmux/screen 里再操作
2. **网络扩展授权**：SSH 下 `sudo tailscale up` 可能报 `failed to connect to local tailscaled`，重启一次 Mac mini 即可
3. **证书报错复发**：浏览器访问 Google 报证书错误，说明本地 Tailscale 又接管了 DNS，重跑 `--accept-dns=false`
4. **brew upgrade 会覆盖 plist**：升级后检查一遍 LaunchDaemons 配置
5. **ICMP 不支持**：用户态模式的固有限制

## 六、退役说明（2026-12）

现在我不再 SSH 上家里的机器了——Codex 桌面版可以直接对话操作 Mac mini，出门在外用微信指挥，agent 替我执行一切。Tailscale 这套「人手动连上去干活」的方案完成了使命。

不过它没有完全退役：`tailscale serve` 暴露 API 网关（LiteLLM）的用法还在服役，出门在外调用家里的模型服务依然走这条 100.x 隧道。**工具没死，只是用法从「人用」变成了「agent 用」。**
