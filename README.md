# gcp-clash-node-tutorial

Google Cloud 搭建 sing-box 节点 + Clash Neo 配置详细教程（VLESS Reality / Hysteria2 / SS2022）

> ⚠️ 安全提醒：本文所有 IP、UUID、密码、密钥、域名均为占位符（如 `<YOUR_SERVER_IP>`、`<YOUR_UUID>`）。请替换为你自己生成的值，**切勿把真实 IP、UUID、密码、私钥提交到公开仓库或分享给他人**。
>
> 本教程仅供学习与合法用途，请遵守所在地法律法规及 Google Cloud 服务条款。价格与免费额度政策可能变化，请以 Google Cloud 官网和价格计算器为准。

## 目录

1. [方案概览](#1-方案概览)
2. [Google Cloud $300 赠金申请](#2-google-cloud-300-赠金申请)
3. [创建 e2-medium 实例（us-west1-b / Ubuntu 24.04 / 30GB）](#3-创建-e2-medium-实例us-west1-b--ubuntu-2404--30gb)
4. [静态 IP](#4-静态-ip)
5. [防火墙 443 / 8388](#5-防火墙-443--8388)
6. [安装 sing-box 并生成密钥](#6-安装-sing-box-并生成密钥)
7. [sing-box 服务端配置：VLESS Reality + Hysteria2 + SS2022](#7-sing-box-服务端配置vless-reality--hysteria2--ss2022)
8. [开启 BBR](#8-开启-bbr)
9. [Clash Neo 配置示例](#9-clash-neo-配置示例)
10. [费用计算](#10-费用计算)
11. [到期转 e2-micro 免费注意事项](#11-到期转-e2-micro-免费注意事项)
12. [常见问题排查](#12-常见问题排查)

---

## 1. 方案概览

| 项目 | 配置 |
| --- | --- |
| 云厂商 | Google Cloud Platform（GCP） |
| 机器 | e2-medium（2 vCPU / 4 GB 内存） |
| 区域 / 可用区 | us-west1（俄勒冈）/ us-west1-b |
| 系统 | Ubuntu 24.04 LTS（x86_64） |
| 磁盘 | 30 GB |
| 服务端 | sing-box |
| 协议 | VLESS + Reality（TCP 443）、Hysteria2（UDP 443）、Shadowsocks 2022（TCP+UDP 8388） |
| 客户端 | Clash Neo（Mihomo 内核） |
| 优化 | BBR + fq |

三种协议共存的好处：Reality 伪装性好，Hysteria2 在高延迟 / 丢包网络下速度快，SS2022 兼容性好，可在客户端里做故障转移或手动切换。

占位符对照表（后文统一使用）：

| 占位符 | 含义 | 如何获得 |
| --- | --- | --- |
| `<YOUR_SERVER_IP>` | 服务器静态公网 IP | 第 4 节预留 |
| `<YOUR_UUID>` | VLESS 用户 UUID | `sing-box generate uuid` |
| `<REALITY_PRIVATE_KEY>` | Reality 私钥（仅放服务端） | `sing-box generate reality-keypair` |
| `<REALITY_PUBLIC_KEY>` | Reality 公钥（放客户端） | 同上 |
| `<SHORT_ID>` | Reality short_id | `openssl rand -hex 8` |
| `<SNI_DOMAIN>` | Reality 借用 / 伪装的域名 | 自行选择一个支持 TLS 1.3 的大站域名 |
| `<HY2_PASSWORD>` | Hysteria2 密码 | `openssl rand -base64 24` |
| `<SS2022_PASSWORD>` | SS2022 密钥（Base64） | `sing-box generate rand --base64 32` |

---

## 2. Google Cloud $300 赠金申请

Google Cloud 新用户通常可获得 **$300 赠金、90 天有效期**（以官网活动页为准）。

1. 准备一个 Google 账号，打开 Google Cloud 免费试用页面：<https://cloud.google.com/free>，点击「免费开始使用」。
2. 选择国家 / 地区，同意服务条款。
3. 创建结算账号（Billing Account）：需要绑定一张可用的信用卡 / 借记卡做身份验证。试用期内一般不会自动扣费；赠金用完或 90 天到期后，如不升级为付费账号，资源会被停止（见第 11 节）。
4. 完成验证后进入控制台 <https://console.cloud.google.com>，确认左上角已选中你的项目，顶部或「结算 → 概览」中能看到赠金余额和到期日。
5. **务必设置预算提醒**：控制台 →「结算 → 预算和提醒」→ 创建预算，例如每月 $10 / $50 两档，勾选邮件通知，避免流量超支不知情。
6. 新建一个专用项目（控制台顶部项目选择器 →「新建项目」），例如 `clash-node`，后续资源都建在此项目下，方便管理与删除。

注意事项：

- 同一人 / 同一支付方式重复申请赠金可能被拒绝或封号，不要多账号薅赠金。
- 赠金不能抵扣所有费用（如部分第三方 Marketplace 费用），且过期作废。
- 记下赠金到期日，提前一周规划续费或降级（第 11 节）。

---

## 3. 创建 e2-medium 实例（us-west1-b / Ubuntu 24.04 / 30GB）

1. 控制台 →「Compute Engine → 虚拟机实例」。首次使用会提示启用 Compute Engine API，点击启用并等待约 1 分钟。
2. 点击「创建实例」，按下表填写：

| 选项 | 值 |
| --- | --- |
| 名称 | `clash-node`（自拟） |
| 区域 | `us-west1`（俄勒冈） |
| 可用区 | `us-west1-b` |
| 机器系列 / 类型 | E2 / `e2-medium`（2 vCPU、4 GB） |
| 启动磁盘镜像 | Ubuntu 24.04 LTS（x86_64） |
| 启动磁盘类型 / 大小 | 标准永久性磁盘（pd-standard）/ 30 GB（便于日后转免费层，见第 11 节） |
| 防火墙 | 先不勾选 HTTP/HTTPS，后面手动建规则 |
| 网络标记（Network tags） | 添加 `clash-node`（第 5 节防火墙按此标记生效） |

3. 展开「高级选项 → 网络」，确认网络接口为默认 VPC；外部 IPv4 先选「临时」即可，下一步再转静态。
4. 点击「创建」，等待实例状态变为绿色运行中。
5. 点击实例行的「SSH」按钮，用浏览器 SSH 登录，更新系统：

```bash
sudo apt update && sudo apt upgrade -y
sudo timedatectl set-timezone Asia/Shanghai   # 可选
```

> 选区说明：us-west1 对中国大陆延迟相对较低，且是 Always Free 免费层 e2-micro 的合格区域之一，到期降级不用迁移数据。

---

## 4. 静态 IP

临时 IP 在实例停止 / 重启后可能变化，客户端配置就要改，因此预留静态 IP 并绑定：

1. 控制台 →「VPC 网络 → IP 地址」→「预留外部静态 IP 地址」。
2. 名称填 `clash-node-ip`，网络服务层级选「高级（Premium）」（延迟更低），IP 版本 IPv4，区域选 `us-west1`（必须与实例同区域）。
3. 「附加到」选择刚创建的实例 `clash-node`，点击「预留」。
4. 回到「虚拟机实例」列表，记下外部 IP，这就是后文的 `<YOUR_SERVER_IP>`。

> 费用提醒：外部 IPv4 地址（包括静态 IP）按小时收费，绑定使用中约 $0.005/小时（约 $3.65/月），未绑定闲置时更贵。不用时记得释放。试用期内由赠金抵扣。

---

## 5. 防火墙 443 / 8388

需要放行的端口：

| 协议 | 端口 | 用途 |
| --- | --- | --- |
| TCP | 443 | VLESS Reality |
| UDP | 443 | Hysteria2 |
| TCP | 8388 | Shadowsocks 2022 |
| UDP | 8388 | Shadowsocks 2022 |
| TCP | 22 | SSH（建议仅限自己的 IP 来源） |

创建规则：

1. 控制台 →「VPC 网络 → 防火墙」→「创建防火墙规则」。
2. 名称：`allow-clash-node`；网络：`default`；方向：入站；操作：允许。
3. 目标：选「指定的目标标记」，填 `clash-node`（与第 3 节实例的网络标记一致）。
4. 来源 IPv4 范围：`0.0.0.0/0`（节点需公网可达；SSH 规则请单独建并限制来源为你自己的 IP）。
5. 协议和端口：勾选「指定的协议和端口」，填 `tcp:443,8388` 和 `udp:443,8388`。
6. 点击「创建」。

同时检查系统内防火墙（Ubuntu 默认 ufw 未启用；若启用过需放行）：

```bash
sudo ufw status
# 如为 active，执行：
sudo ufw allow 443/tcp && sudo ufw allow 443/udp
sudo ufw allow 8388/tcp && sudo ufw allow 8388/udp
```

---

## 6. 安装 sing-box 并生成密钥

SSH 登录实例后执行（官方安装脚本，见 <https://sing-box.sagernet.org>）：

```bash
bash <(curl -fsSL https://sing-box.app/install.sh)
sing-box version
```

生成各协议所需的密钥（**在服务器上生成，只保存在服务器和你的客户端配置里，不要公开**）：

```bash
sing-box generate uuid                    # -> <YOUR_UUID>
sing-box generate reality-keypair         # -> PrivateKey / PublicKey
openssl rand -hex 8                       # -> <SHORT_ID>
openssl rand -base64 24                   # -> <HY2_PASSWORD>
sing-box generate rand --base64 32        # -> <SS2022_PASSWORD>（aes-256 需 32 字节）
```

Hysteria2 需要 TLS 证书。二选一：

- **有域名（推荐）**：把域名解析到 `<YOUR_SERVER_IP>`，用 acme.sh / certbot 申请 Let's Encrypt 证书，客户端 `skip-cert-verify: false`。
- **无域名**：生成自签名证书，客户端 `skip-cert-verify: true`：

```bash
sudo mkdir -p /etc/sing-box
sudo openssl req -x509 -nodes -newkey ec:<(openssl ecparam -name prime256v1) \
  -keyout /etc/sing-box/hy2.key -out /etc/sing-box/hy2.crt \
  -days 3650 -subj "/CN=<SNI_DOMAIN>"
```

---

## 7. sing-box 服务端配置：VLESS Reality + Hysteria2 + SS2022

编辑配置文件（先备份原文件）：

```bash
sudo cp /etc/sing-box/config.json /etc/sing-box/config.json.bak 2>/dev/null || true
sudo nano /etc/sing-box/config.json
```

写入以下内容，并把所有占位符替换为第 6 节生成的值：

```json
{
  "log": { "level": "info", "timestamp": true },
  "inbounds": [
    {
      "type": "vless",
      "tag": "vless-reality-in",
      "listen": "::",
      "listen_port": 443,
      "users": [{ "uuid": "<YOUR_UUID>", "flow": "xtls-rprx-vision" }],
      "tls": {
        "enabled": true,
        "server_name": "<SNI_DOMAIN>",
        "reality": {
          "enabled": true,
          "handshake": { "server": "<SNI_DOMAIN>", "server_port": 443 },
          "private_key": "<REALITY_PRIVATE_KEY>",
          "short_id": ["<SHORT_ID>"]
        }
      }
    },
    {
      "type": "hysteria2",
      "tag": "hy2-in",
      "listen": "::",
      "listen_port": 443,
      "users": [{ "password": "<HY2_PASSWORD>" }],
      "tls": {
        "enabled": true,
        "alpn": ["h3"],
        "certificate_path": "/etc/sing-box/hy2.crt",
        "key_path": "/etc/sing-box/hy2.key"
      }
    },
    {
      "type": "shadowsocks",
      "tag": "ss2022-in",
      "listen": "::",
      "listen_port": 8388,
      "method": "2022-blake3-aes-256-gcm",
      "password": "<SS2022_PASSWORD>"
    }
  ],
  "outbounds": [{ "type": "direct", "tag": "direct" }],
  "route": { "final": "direct" }
}
```

检查并启动：

```bash
sudo sing-box check -c /etc/sing-box/config.json   # 无输出即语法正确
sudo systemctl enable --now sing-box
sudo systemctl status sing-box --no-pager
sudo ss -tulnp | grep -E '443|8388'               # 应看到 sing-box 监听
sudo journalctl -u sing-box -f                    # 查看日志，Ctrl+C 退出
```

改配置后重启生效：`sudo systemctl restart sing-box`。

---

## 8. 开启 BBR

BBR 拥塞控制可改善高延迟链路吞吐。Ubuntu 24.04 内核已内置 BBR：

```bash
cat <<'EOF' | sudo tee /etc/sysctl.d/99-bbr.conf
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
EOF
sudo sysctl --system
sysctl net.ipv4.tcp_congestion_control   # 输出 bbr 即成功
lsmod | grep bbr
```

> 注：BBR 只影响 TCP（Reality / SS2022 的 TCP 部分）；Hysteria2 基于 UDP/QUIC，自带拥塞控制。

---

## 9. Clash Neo 配置示例

将以下 YAML 导入 Clash Neo（占位符替换为你自己的值；真实配置只保存在本地，不要上传公开仓库）：

```yaml
mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false

proxies:
  - name: "GCP-Reality"
    type: vless
    server: <YOUR_SERVER_IP>
    port: 443
    uuid: <YOUR_UUID>
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: <SNI_DOMAIN>
    client-fingerprint: chrome
    reality-opts:
      public-key: <REALITY_PUBLIC_KEY>
      short-id: <SHORT_ID>

  - name: "GCP-Hysteria2"
    type: hysteria2
    server: <YOUR_SERVER_IP>
    port: 443
    password: <HY2_PASSWORD>
    sni: <SNI_DOMAIN>
    skip-cert-verify: true   # 自签名证书时为 true；正规证书改为 false
    alpn:
      - h3

  - name: "GCP-SS2022"
    type: ss
    server: <YOUR_SERVER_IP>
    port: 8388
    cipher: 2022-blake3-aes-256-gcm
    password: <SS2022_PASSWORD>
    udp: true

proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "AUTO"
      - "GCP-Reality"
      - "GCP-Hysteria2"
      - "GCP-SS2022"
      - DIRECT
  - name: "AUTO"
    type: url-test
    proxies:
      - "GCP-Reality"
      - "GCP-Hysteria2"
      - "GCP-SS2022"
    url: "https://www.gstatic.com/generate_204"
    interval: 300

rules:
  - GEOSITE,cn,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

使用要点：

- 在 Clash Neo 中导入后，先对三个节点分别测速，确认都能连通再设为默认。
- 配合分应用白名单时，只让需要代理的应用走 VPN，其余直连，可省流量与电量。
- Reality 的 `servername`、`short-id` 必须与服务端一致；公钥填 PublicKey，**私钥绝不能写进客户端**。

---

## 10. 费用计算

以下为 us-west1 按需价格的**估算**（每月按 730 小时计），实际以官网价格计算器为准：

| 项目 | 单价估算 | 月费用估算 |
| --- | --- | --- |
| e2-medium 实例 | 约 $0.034 / 小时 | 约 $24.5 |
| 30 GB 标准永久性磁盘 | 约 $0.04 / GB / 月 | 约 $1.2 |
| 静态外部 IPv4（使用中） | 约 $0.005 / 小时 | 约 $3.65 |
| 出站流量（Premium 层级） | 约 $0.12 起 / GB（按目的地分档） | 100 GB 约 $12 起 |
| **合计（不含流量）** | | **约 $29 / 月** |
| **合计（含 100 GB 出站）** | | **约 $41 起 / 月** |

$300 赠金、90 天的消耗测算：

- 固定成本 3 个月约 $29 × 3 ≈ $87，赠金覆盖后还剩约 $213 可用于流量。
- 按约 $0.12/GB 粗算，剩余赠金约可支撑 1700 GB 出站流量（3 个月合计），个人使用通常足够；但目的地为中国大陆的流量单价可能更高，请在「结算 → 报告」里按 SKU 查看实际单价。
- 入站流量免费；出站才是主要变量。看视频、下载大文件前先想想流量账单。
- 持续使用折扣（SUD）会自动打折，实际账单可能略低于估算。

省钱与防超支：

1. 设置预算提醒（第 2 节），并每周看一眼「结算 → 报告」。
2. 不用时停止实例可省实例费，但磁盘与静态 IP 仍收费；长期不用请删除实例并释放静态 IP。
3. 避免把节点分享给多人或跑大流量业务，流量费远比机器费贵。

---

## 11. 到期转 e2-micro 免费注意事项

赠金到期 / 用完前，若想继续低成本使用，可降级到 Always Free 免费层 **e2-micro**。免费层要点（以官网 <https://cloud.google.com/free> 为准）：

- 每月 1 台 e2-micro（限 us-west1 / us-central1 / us-east1 等指定区域，本教程选 us-west1 正好符合）；
- 30 GB 标准永久性磁盘（pd-standard）；
- 每月 1 GB 出站流量（超出按量收费，且目的地有限制）；
- 免费额度按月折算，超额部分正常计费。

降级步骤：

1. **先升级结算账号**：试用期结束前，在控制台把账号升级为付费账号，否则赠金到期后资源会被停止，宽限期后可能被删除。升级后免费层额度依然适用。
2. 备份：给磁盘做快照，并把 `/etc/sing-box/config.json` 与证书复制到本地保存（注意保密）。
3. 停止实例 →「修改」→ 机器类型改为 `e2-micro` → 保存 → 启动。IP 绑定的是静态 IP 时地址不变，客户端无需改配置。
4. 确认磁盘是 **pd-standard 且 ≤30 GB**；若当初建的是 pd-balanced / SSD，免费层不覆盖，需新建标准盘迁移或接受收费。
5. **静态 IP 仍收费**（约 $3.65/月），免费层不含外部 IPv4。如想真正零成本：释放静态 IP，改用临时 IP + DDNS 域名指向，或每次重启后手动更新客户端的 `<YOUR_SERVER_IP>`。
6. 流量是最大坑：免费出站仅 1 GB/月，日常代理很容易超，超出部分按量计费。务必保留预算提醒，必要时在客户端限制大流量应用走代理。
7. 性能预期：e2-micro 为共享 vCPU + 1 GB 内存，sing-box 三协议可正常运行，但高并发 / 高带宽时 CPU 可能成为瓶颈；可只保留 Reality + Hysteria2 两个入站减轻负载。
8. 降级后观察一周账单（「结算 → 报告」按 SKU 拆分），确认只有预期的少量费用（如静态 IP / 超额流量）。

---

## 12. 常见问题排查

| 现象 | 排查 |
| --- | --- |
| 三个节点全连不上 | 防火墙规则目标标记是否与实例标记一致；`sudo ss -tulnp` 看 sing-box 是否监听；`systemctl status sing-box` |
| Reality 连不上、其他正常 | 客户端 `servername` / `short-id` / 公钥与服务端是否一致；`<SNI_DOMAIN>` 是否支持 TLS 1.3 |
| Hysteria2 连不上 | UDP 443 是否放行（云防火墙 + ufw）；证书路径与权限；客户端 `skip-cert-verify` 与证书类型是否匹配 |
| SS2022 连不上 | 密码是否为 32 字节 Base64；客户端 cipher 是否为 `2022-blake3-aes-256-gcm` |
| 能连但很慢 | 确认 BBR 已开启；换协议对比（Hy2 抗丢包）；检查实例 CPU 与出站流量是否被限速 |
| 账单异常高 | 「结算 → 报告」按 SKU 排序，多半是出站流量或闲置静态 IP |
| 重启后 IP 变了 | 说明用的是临时 IP，按第 4 节预留静态 IP 并绑定 |

常用命令：

```bash
sudo systemctl restart sing-box
sudo journalctl -u sing-box --since "10 min ago"
sudo sing-box check -c /etc/sing-box/config.json
```

---

## 安全清单

- [ ] 真实 IP / UUID / 密码 / 私钥只保存在服务器与本地客户端，未提交到任何公开仓库
- [ ] SSH 仅限自己的 IP 来源，或改用密钥登录并禁用密码登录
- [ ] 已设置预算提醒
- [ ] 定期 `sudo apt upgrade` 并更新 sing-box
- [ ] 密钥泄露时立即重新生成全部密钥并更新客户端
