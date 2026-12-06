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

> 写在前面：这是一份当时反复踩坑才跑通的方案，核心矛盾一句话——**远程主机必须保留 TUN 网卡（sing-box / Karing 的代理模式要给 gh、brew 等一大堆命令供网络），而 Tailscale 默认也要占 TUN，两个天生打架**。解法是让 Tailscale 退到用户态，把 TUN 完整留给代理，SSH 照常。方案已于 2026-12 退役（原因见文末），但如果你还在用「本地 agent 通过 Tailscale SSH 控制远程主机」且不能放弃代理 TUN 模式，这套东西依然很硬。

## 背景

早前的架构是：笔记本上跑本地 agent，让它通过 Tailscale SSH 连到家里的 Mac mini 执行任务。这里有个绕不开的矛盾——

远程 Mac mini 是开发机，`gh`、`brew`、一大堆命令行工具都需要走代理才能正常工作，而它们依赖的是 **TUN 网卡**（sing-box / Karing 的全局接管模式）。偏偏 Tailscale 默认也要创建自己的 TUN 网卡。**两个都要 TUN，就打架**：要么代理断，要么组网断。

再加上 Mac mini 在家没有公网 IP（或不想暴露端口），frp 跳板又多一个维护点。Tailscale（基于 WireGuard 的组网）解决了连通性：同账号两台设备互通 `100.x.y.z` 内网 IP，打洞直连，端到端加密。

所以整套方案的目标一句话：**保留 TUN 网卡给代理，又能用 Tailscale SSH 直连远程主机。**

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

这套方案今天正式退役。退役的原因：操作方式升级了。

- 不走代理的场景：微信 → WorkBuddy 直接指挥家里的机器，不需要任何跳板
- 走代理的场景：Codex 可以直接添加远程主机，和远程机器上的 agent 对话操作，本地 agent 不再需要经 Tailscale SSH 绕路

我是在让 agent 整理 Obsidian 时翻到这批笔记的，顺手合并成了这篇留档。如果你还在用「本地 agent + Tailscale SSH」控制远程主机、又不能放弃 sing-box / Karing 的 TUN 模式，这篇对你依然很硬——尤其是第二节，两个 TUN 网卡打架的完整解法都在里面。

另外 `tailscale serve` 暴露 API 网关（LiteLLM）的用法还在服役，出门在外调用家里的模型服务依然走这条 100.x 隧道。
