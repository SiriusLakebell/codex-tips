# Codex 报错 `stream disconnected before completion` 排查与解决记录

> 日期：2026-12-17
> 环境：Windows + 中国大陆网络 + VPN（Nano，sing-box 内核，系统代理模式）

## TL;DR（一句话）

报错本质是**网络链路中断**，不是 Codex 的 bug、账号或模型问题：Codex 默认**直连** OpenAI，大陆直连不稳定，流式响应（SSE）被中途掐断 → `error decoding response body`。**最终方案：VPN 用「系统代理模式」+ Codex 配置 `respect_system_proxy = true`（兜底用 `HTTPS_PROXY` 环境变量）**；不要用 TUN 模式（会引发国内网站 IPv6 问题，见第 4 节）。

---

## 1. 问题现象

使用 Codex 时报错：

```
stream disconnected before completion: Transport error: network error: error decoding response body
```

- 环境版本：
  - Codex CLI `0.177.4`（npm 安装）
  - Codex 桌面版（Windows Store，build `26.1212.42035`）
  - 登录方式：ChatGPT（Plus 订阅），模型 `gpt-6.3-astra`

---

## 2. 根因分析

### 2.1 错误含义

`stream disconnected before completion` = 服务端 SSE 流式响应在返回完整内容前就被中断。Codex 底层 HTTP 库（reqwest）把「响应体解码失败」报成 `error decoding response body`——常见诱因是连接被重置/超时、或代理中间层截断了长连接。

### 2.2 日志证据（`C:\Users\14328\.codex\logs_2.sqlite`）

同一时段命中三条网络类错误，时间 `2026-12-17 11:31:02 (+08:00)`，线程「总结第16周计算机组成课程」：

```
codex_api::sse::responses: SSE Error: Transport error: network error: error decoding response body
Turn error: stream disconnected before completion: Transport error: network error: error decoding response body
codex_models_manager::manager: failed to refresh available models: request timed out
codex_core_plugins::manager: error sending request for url (https://chatgpt.com/backend-api/ps/plugins/installed...)
```

三条错误都指向同一个网络不稳的根因。

### 2.3 网络证据

- 环境变量 `HTTP_PROXY / HTTPS_PROXY` 未设置；
- Windows 系统代理（WinINET）初始为关闭（`ProxyEnable=0`），且无 TUN 虚拟网卡 → Codex 一直在**直连**；
- 直连时 DNS 被污染：
  - `chatgpt.com` → `128.242.240.85` / `103.240.182.55`（非 Cloudflare 真实 IP）
  - `api.openai.com` → `203.111.254.117` / `202.160.130.52`（非真实 IP）
  - `auth.openai.com` → `104.18.41.241`（真实 Cloudflare IP，所以登录能成功）

### 2.4 根因结论

**Codex 默认直连、不读 Windows 系统代理**，在大陆直连 OpenAI 的链路被 DNS 污染 + 连接重置/超时，导致 SSE 流中断。VPN 若只开「系统代理模式」，浏览器会走代理，但 Codex（Rust/reqwest）默认不读 WinINET 系统代理，所以依旧直连失败。

---

## 3. 解决方案（主问题）

### ✅ 最终推荐：VPN 用「系统代理模式」+ 让 Codex 读系统代理

实测最省事、且**不引发国内站问题**的方案：不创建虚拟网卡，Codex 走 VPN 的 HTTP 代理，国内网站完全不受影响。

1. VPN 客户端（Nano）切到**系统代理 / HTTP 代理模式**（不要用 TUN 模式）；
2. 在 `~/.codex/config.toml` 追加（改动前建议备份）：

```toml
[features]
respect_system_proxy = true
```

3. 重启 Codex。

> `respect_system_proxy` 存在于较新版本 Codex 二进制中（已验证）。作用：让 Codex 读取 Windows 系统代理，而不是默认直连。

### 🛟 兜底方案：显式设置代理环境变量

如果 `respect_system_proxy` 因版本/环境没生效，就给 Codex 显式指定代理（端口以 VPN 客户端显示的 HTTP 代理端口为准，本例为 `65532`）：

```powershell
# 仅当前终端生效
$env:HTTPS_PROXY = "http://127.0.0.1:65532"
$env:HTTP_PROXY  = "http://127.0.0.1:65532"
$env:ALL_PROXY   = "http://127.0.0.1:65532"
$env:NO_PROXY    = "localhost,127.0.0.1"

# 永久生效（写入用户环境变量，需重开终端/应用）
setx HTTPS_PROXY "http://127.0.0.1:65532"
setx HTTP_PROXY  "http://127.0.0.1:65532"
setx ALL_PROXY   "http://127.0.0.1:65532"
setx NO_PROXY    "localhost,127.0.0.1"
```

### ⚠️ 不推荐：TUN 模式

TUN 模式能让 Codex 透明走代理、零配置，但会**劫持 IPv6** 导致国内网站（bilibili 等）连接被重置（见第 4 节）。除非 VPN 只有 TUN 模式，否则优先用上面的「系统代理模式」。

### 验证（确认已走代理节点，而非 DIRECT）

```powershell
# 1. 看出口 IP 与位置（loc 不是 CN 即走代理）
curl.exe https://chatgpt.com/cdn-cgi/trace

# 2. 能否到真实 OpenAI（返回 401 未授权 = 已连通）
curl.exe -o NUL -w "%{http_code}`n" https://api.openai.com/v1/models

# 3. 看 DNS（系统代理模式下走远端 DNS；198.18.x.x = fake-ip 已接管）
Resolve-DnsName chatgpt.com
```

实测通过后的结果示例：`cdn-cgi/trace` 返回 `loc=SG colo=SIN`（或 `loc=KR/JP`），`api.openai.com` 返回 `401`。

---

## 4. 衍生问题：国内网站登不上（bilibili 等）——仅 TUN 模式会遇到

> ✅ **若已采用第 3 节的「系统代理模式」，本节问题不会出现，可跳过。** 本节仅适用于坚持使用 TUN 模式的情况。

### 现象

Codex 修好后，浏览器访问 bilibili 等国内网站失败（连接被重置）。

### 原因

TUN 模式把 IPv6 也劫持进隧道，但 sing-box 对「国内直连」的 IPv6 放行处理有误，导致国内站优先走的 IPv6 连接被秒重置；**IPv4 完全正常**。

实测证据：

| 测试 | 结果 |
|---|---|
| bilibili IPv4 | `HTTP 200` ✅ |
| bilibili IPv6 | `Recv failure: Connection was reset` ❌ |
| 百度 IPv4 | `HTTP 200` ✅ |
| 百度 IPv6 | `Connection was reset` ❌ |

### 解决：禁用 Nano 虚拟网卡的 IPv6（需管理员权限）

普通 PowerShell 会报 `拒绝访问 / Access denied`，必须**以管理员身份运行 PowerShell**：

```powershell
Disable-NetAdapterBinding -Name "Nano" -ComponentID ms_tcpip6
```

恢复（如需）：

```powershell
Enable-NetAdapterBinding -Name "Nano" -ComponentID ms_tcpip6
```

### ⚠️ 注意：此命令会随 VPN 重连失效（非永久）

`Disable-NetAdapterBinding` **不是定时失效，但只作用于当前网卡实例**。VPN 每次重连/重启都会重建 `Nano` 虚拟网卡，新网卡会恢复默认的 IPv6 开启状态，问题随之复发。

- 复发信号：`nano` 进程重启（PID 变化）、网卡驱动描述变化（`phantom Tunnel` ↔ `internal Tunnel`）。

> ⚠️ **不要用 `DisabledComponents = 0xFF` 全系统禁用 IPv6**：它会把 IPv6 回环（`::1`）和隧道接口一并关掉，而 Nano（sing-box）内核内部依赖 IPv6，会导致 **VPN 直接连不上**（实测踩坑）。

**可用做法（按推荐排序）：**

1. 继续用 `Disable-NetAdapterBinding`（只关 Nano 网卡、不影响 VPN），复发时重跑一次即可：
   ```powershell
   Disable-NetAdapterBinding -Name "Nano" -ComponentID ms_tcpip6   # 管理员
   ```

2. 想要「一次设置、重启仍生效」且不崩 VPN，可试「优先 IPv4」而非禁用（保留 IPv6，只降优先级）：
   ```powershell
   Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters" `
     -Name "DisabledComponents" -Value 0x20 -Type DWord
   ```
   重启后验证 bilibili；若浏览器仍被 IPv6 卡住，退回做法 1。

3. 若误设了 `0xFF` 导致 VPN 连不上，恢复并重启：
   ```powershell
   Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters" `
     -Name "DisabledComponents" -Value 0 -Type DWord
   ```

### 验证

```powershell
curl.exe -sS -o NUL -w "%{http_code}`n" https://www.bilibili.com/
```

返回 `200` 即恢复。

---

## 5. 常用排查/验证命令汇总

```powershell
# —— 代理连通性 ——
curl.exe https://chatgpt.com/cdn-cgi/trace          # 看 ip/loc/colo（出口位置）
curl.exe https://ipinfo.io/ip                        # 出口 IP
curl.exe -o NUL -w "%{http_code}\n" https://api.openai.com/v1/models   # 401=通
curl.exe -x http://127.0.0.1:65532 https://api.openai.com/v1/models    # 指定代理测

# —— DNS ——
Resolve-DnsName chatgpt.com                          # 198.18.x.x=fake-ip 已接管
Resolve-DnsName www.bilibili.com                     # 真实国内 IP=DIRECT 规则正确

# —— IPv4/IPv6 分测 ——
curl.exe -4 -sS -o NUL -w "%{http_code}\n" https://www.bilibili.com/   # 强制 IPv4
curl.exe -6 -sS -o NUL -w "%{http_code}\n" https://www.bilibili.com/   # 强制 IPv6

# —— 查看/修改网卡绑定（仅 TUN 模式需要）——
Get-NetAdapterBinding -Name "Nano" | Where-Object ComponentID -eq ms_tcpip6
Disable-NetAdapterBinding -Name "Nano" -ComponentID ms_tcpip6   # 管理员

# —— Codex 代理环境变量兜底 ——
$env:HTTPS_PROXY = "http://127.0.0.1:65532"
$env:HTTP_PROXY  = "http://127.0.0.1:65532"
```

---

## 6. 经验总结 / 备忘

1. **`error decoding response body` / `stream disconnected` = 网络层问题**，先查网络，别纠结模型/账号。
2. **Codex 默认不读 Windows 系统代理**，解决优先级：**① 系统代理模式 + `respect_system_proxy = true`（最优、无副作用）**；② 兜底设 `HTTPS_PROXY/HTTP_PROXY/ALL_PROXY` 环境变量；③ TUN 模式（简单但会引发国内站 IPv6 问题）。
3. **验证代理是否真生效**：`curl cdn-cgi/trace` 看 `loc`、`curl api.openai.com/v1/models` 看是否 401，比「感觉」可靠。
4. **TUN 模式 + 国内站连接被重置**：十有八九是 IPv6 被隧道劫持后放行错误，先 `curl -4/-6` 二分定位，再禁用虚拟网卡 IPv6。
5. **禁用网卡绑定必须管理员权限**：普通 PowerShell 报 `拒绝访问`（错误码 5）不是命令错了，是没提权。
6. Nano 客户端 = sing-box 内核（配置在 `%APPDATA%\Nano\Nano\configuration.json`），TUN inbound `stack: system`、fakeip `198.18.0.0/15` + `fd00::/18`，GUI 无 IPv6 开关，故需用 Windows 网卡层禁用。
7. **`Disable-NetAdapterBinding` 非永久**：VPN 每次重连重建 `Nano` 网卡，IPv6 绑定会被重置、问题复发。
8. **别用 `DisabledComponents = 0xFF` 全关 IPv6**：会把 IPv6 回环一起关掉，Nano（sing-box）内核依赖 IPv6，导致 VPN 连不上。想「一次生效」最多用 `0x20`（优先 IPv4，保留 IPv6）。
9. **能用系统代理模式就别用 TUN**：系统代理模式只代理 HTTP/HTTPS（Codex 恰好只需要这个），不碰 IPv6，国内站和 Codex 都正常，是最省心的方案。
