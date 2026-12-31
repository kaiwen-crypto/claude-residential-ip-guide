<img width="1983" height="793" alt="image" src="https://github.com/user-attachments/assets/9f044381-43fb-4911-889c-e3c3439e0454" />
# Claude 用什么 IP？住宅 IP、双 ISP、海外 VPS 选购及虚拟卡支付完整指南

> 从零了解静态住宅 IP、真实家庭宽带 IP、原生机房 IP、海外 VPS、IP 质量检测及海外服务支付，帮助你合理选择网络环境，降低不必要的使用成本。

![Claude 住宅 IP 选购指南](./claude-ip-guide.png)

![Claude](https://img.shields.io/badge/Claude-AI-D97757)
![Claude Code](https://img.shields.io/badge/Claude_Code-Developer-black)
![Residential IP](https://img.shields.io/badge/Residential-IP-blue)
![VPS](https://img.shields.io/badge/VPS-Guide-green)
![CoreGold](https://img.shields.io/badge/CoreGold-Virtual_Card-orange)

---

## 前言

随着 Claude、Claude Code、ChatGPT、Gemini 等 AI 工具的普及，越来越多用户开始关注海外网络环境、住宅 IP、独享 IP 和海外支付方式。

目前市场上的住宅 IP 产品种类繁多，价格从每月几美元到几十美元不等。

很多新手在购买之前，都会遇到以下问题。

- Claude 有必要购买住宅 IP 吗？
- 静态住宅 IP 和真实家庭宽带有什么区别？
- 双 ISP 一定是住宅 IP 吗？
- 原生 IP 和广播 IP 有什么区别？
- 为什么购买住宅 IP 后网络依然很慢？
- 每月 $6 购买 20 个住宅 IP 靠谱吗？
- 如何检测 IP 质量？
- Claude Code 支持哪些代理协议？
- 没有国际信用卡如何购买海外 VPS 和网络服务？

本文将围绕这些问题逐一展开，并提供具体的成本计算和选购建议。

---

## 📖 目录

- [1. 什么是出口 IP](#1-什么是出口-ip)
- [2. 五种常见 IP 类型](#2-五种常见-ip-类型)
- [3. 不同 IP 类型对比](#3-不同-ip-类型对比)
- [4. 什么是双 ISP](#4-什么是双-isp)
- [5. 静态住宅 IP 和动态住宅 IP 的区别](#5-静态住宅-ip-和动态住宅-ip-的区别)
- [6. Webshare 静态住宅 IP 价格分析](#6-webshare-静态住宅-ip-价格分析)
- [7. 如何选择海外 VPS](#7-如何选择海外-vps)
- [8. VPS 中转与固定出口的区别](#8-vps-中转与固定出口的区别)
- [9. IP 质量检测工具推荐](#9-ip-质量检测工具推荐)
- [10. 如何检测网络连接质量](#10-如何检测网络连接质量)
- [11. Claude Code 网络配置注意事项](#11-claude-code-网络配置注意事项)
- [12. 三种不同预算方案](#12-三种不同预算方案)
- [13. 海外 VPS 和住宅 IP 如何付款](#13-海外-vps-和住宅-ip-如何付款)
- [14. CoreGold 美国虚拟卡开卡教程](#14-coregold-美国虚拟卡开卡教程)
- [15. Claude 订阅失败怎么办](#15-claude-订阅失败怎么办)
- [16. 常见问题 FAQ](#16-常见问题-faq)
- [17. 实用网站汇总](#17-实用网站汇总)

---

## 1. 什么是出口 IP

出口 IP（Exit IP）是用户访问互联网时，目标网站能够看到的公网 IP 地址。

例如，当你使用不同的网络环境访问互联网时，目标网站可能看到不同类型的出口 IP。

| 网络环境 | 常见出口 IP 类型 |
|---|---|
| 家庭宽带 | 住宅 IP |
| 手机 4G / 5G | 移动网络 IP |
| 公司办公网络 | 商业 IP |
| 海外云服务器 | 数据中心 IP |
| 公共代理服务 | 共享 IP |
| 静态 ISP 代理 | 固定 ISP IP |

### 判断 IP 质量的四个主要维度

#### ① IP 归属（ASN）

ASN 全称为 Autonomous System Number，即自治系统编号。

可以通过 ASN 了解 IP 所属的网络运营商。

例如以下常见网络服务商。

| 运营商 | 常见业务类型 |
|---|---|
| AT&T | 电信及家庭宽带 |
| Comcast | 家庭宽带及商业网络 |
| Verizon | 移动通信及家庭宽带 |
| Amazon AWS | 云计算 |
| Google Cloud | 云计算 |
| Microsoft Azure | 云计算 |
| DigitalOcean | 云服务器 |
| Vultr | 云服务器 |

仅凭运营商名称无法完全确定 IP 的真实使用环境。

#### ② IP 类型

常见分类包括：

- Residential（住宅）
- Datacenter（数据中心）
- Business（商业网络）
- Mobile（移动网络）
- ISP（互联网服务提供商）
- Proxy（代理）
- Hosting（托管服务）

不同数据库的分类结果可能存在差异。

#### ③ 地理位置

主要关注以下信息。

- IP 所属国家
- IP 所属城市
- IP 注册信息
- 不同数据库的定位结果
- 实际网络延迟

#### ④ 历史信誉

重点检查 IP 是否存在以下历史记录。

- 垃圾邮件
- 恶意网络活动
- 黑名单记录
- 网络滥用投诉
- 已知代理服务记录

> 第三方 IP 检测结果仅供参考，不代表任何互联网平台的内部风控标准。

---

## 2. 五种常见 IP 类型

### 2.1 真实家庭住宅 IP（Residential IP）

真实家庭住宅 IP 通常由当地互联网运营商分配给家庭宽带用户，网络流量通过实际住宅宽带接入互联网。

#### 优点

- 具有真实家庭宽带网络属性
- 来源于本地互联网运营商
- 可满足部分真实住宅网络测试需求

#### 缺点

- 成本通常较高
- 带宽和稳定性受当地网络影响
- 供应商质量参差不齐
- 部分服务存在网络来源及隐私风险

购买前应确认网络来源及相关授权情况。

---

### 2.2 静态住宅 IP（Static Residential IP / ISP Proxy）

静态住宅 IP 是目前市场上比较热门的一类产品。

部分供应商使用互联网运营商分配的 IP 地址，同时将服务器部署在数据中心。

因此，这类产品可能同时具备 ISP 网络属性和数据中心的带宽优势。

#### 优点

- IP 地址相对固定
- 价格相对较低
- 网络带宽通常较充足
- 适合有固定公网出口需求的用户

#### 缺点

- 不一定来自真实家庭宽带
- 部分套餐存在多人共享
- 不同供应商的网络质量差异较大
- 部分产品存在流量及连接数量限制

#### 参考预算

单个 IP 每月约 $1.5～5，批量套餐的平均单价可能更低。

具体价格取决于地区、共享人数、带宽及供应商。

---

### 2.3 原生机房 IP（Native Datacenter IP）

原生机房 IP 通常指 IP 注册信息、数据库定位与服务器实际所在国家较为一致的机房 IP。

常见于海外云服务器及 VPS。

#### 优点

- 价格相对便宜
- 带宽资源丰富
- 适合部署网站及应用
- 方便管理和维护

#### 缺点

- 通常具有数据中心属性
- 部分网站可能限制数据中心网络
- IP 历史使用情况需要单独检查

#### 适用场景

- 网站搭建
- API 服务部署
- 软件开发
- 云端自动化任务
- Docker 容器部署
- 远程办公

---

### 2.4 广播 IP

在国内 VPS 市场中，广播 IP 通常用于描述 IP 注册信息、数据库定位与服务器实际所在地存在差异的情况。

例如：

- 服务器部署在美国
- IP 注册信息显示其他国家
- 不同数据库返回不同的定位结果

#### 优点

- 部分产品价格较低
- IP 资源供应相对灵活

#### 缺点

- 不同数据库可能出现定位差异
- 部分地区相关服务的识别结果可能不一致

需要注意，IP 数据库更新延迟也可能造成类似现象。

---

### 2.5 共享 IP（Shared IP）

共享 IP 是指多个用户共同使用同一个公网出口地址。

常见于：

- 公共代理服务
- 共享 VPN
- 免费代理
- 部分低价网络服务
- 部分住宅代理套餐

#### 优点

- 成本低
- 使用方便
- 无需自行维护服务器

#### 缺点

- 无法完全控制其他用户的网络行为
- 容易出现网络拥堵
- IP 历史信誉可能受到其他用户影响

---

## 3. 不同 IP 类型对比

| IP 类型 | 成本 | 地址稳定性 | 是否独享 | 常见用途 |
|---|---|---|---|---|
| 真实家庭住宅 IP | 较高 | 取决于套餐 | 取决于套餐 | 住宅网络测试 |
| 静态住宅 IP | 中低 | 较高 | 可选 | 固定出口 |
| 原生机房 IP | 较低 | 较高 | 可选 | VPS、开发、建站 |
| 广播 IP | 较低 | 取决于线路 | 可选 | 普通网络服务 |
| 共享 IP | 较低 | 取决于服务商 | 否 | 日常网络访问 |

### 新手需要记住的几个概念

- 静态 IP ≠ 独享 IP
- 住宅 IP ≠ 真实家庭宽带
- 双 ISP ≠ 真实住宅网络
- 原生 IP ≠ 高质量 IP
- 独享 IP ≠ 没有历史使用记录
- 住宅 IP ≠ 高速网络
- IP 检测满分 ≠ 账号安全保证

---

## 4. 什么是双 ISP

在购买住宅 IP 时，经常可以看到以下宣传词。

- 双 ISP
- 单 ISP
- 原生住宅 IP
- 独享住宅 IP
- 纯净住宅 IP
- 静态双 ISP

所谓双 ISP，通常是部分服务商及检测工具对 IP 归属信息和网络类型均显示 ISP 属性的一种市场称呼。

目前并没有统一的行业认证标准。

即使某个 IP 被检测工具标记为双 ISP，也无法单凭这个结果证明服务器部署在真实住宅中。

### 购买住宅 IP 前建议确认

- [ ] IP 是否独享
- [ ] 是否为静态 IP
- [ ] 是否部署在数据中心
- [ ] 是否限制每月流量
- [ ] 是否限制网络带宽
- [ ] 是否限制并发连接数量
- [ ] 是否支持更换 IP
- [ ] 更换 IP 是否额外收费
- [ ] 是否提供退款政策
- [ ] 是否支持自动续费管理

---

## 5. 静态住宅 IP 和动态住宅 IP 的区别

| 对比项目 | 静态住宅 IP | 动态住宅 IP |
|---|---|---|
| IP 地址 | 相对固定 | 定期或按请求变化 |
| 常见计费方式 | 按 IP / 月 | 按流量 |
| 成本可预测性 | 较高 | 取决于流量 |
| 长时间连接 | 相对方便 | 取决于会话保持能力 |
| 网络来源 | ISP 地址及托管网络等 | 住宅网络资源池等 |
| 常见用途 | 固定出口、远程办公 | 合规的数据采集及地区测试 |

### 如何选择？

如果需要长期使用相同的公网出口地址，可以优先考虑静态 IP。

如果主要用于经过授权的多地区网站测试、广告展示检查等场景，可以根据实际流量需求评估动态住宅代理。

购买前务必确认服务条款和网络来源。

---

## 6. Webshare 静态住宅 IP 价格分析

官方网站：

[https://www.webshare.io](https://www.webshare.io)

Webshare 是一家海外代理服务提供商，提供多种不同类型的网络代理产品。

主要产品包括：

- Proxy Server
- Static Residential Proxy
- Rotating Residential Proxy
- Private Proxy
- Dedicated Proxy

### 6.1 静态住宅 IP 价格

以下为官网公开展示的静态住宅 IP 入门套餐价格。

| IP 数量 | 月付价格 | 平均每个 IP 成本 |
|---:|---:|---:|
| 20 | $6.00 | $0.30 |
| 50 | $15.00 | $0.30 |
| 75 | $22.50 | $0.30 |
| 100 | $30.00 | $0.30 |
| 250 | $75.00 | $0.30 |
| 500 | $142.50 | $0.285 |
| 1000 | $270.00 | $0.27 |

价格页面：

[Webshare Static Residential Proxy](https://www.webshare.io/static-residential-proxy)

> 套餐价格可能随时间、地区及附加配置调整，请以实际结算页面为准。

### 6.2 三种套餐有什么区别？

| 套餐 | 共享情况 | 成本 |
|---|---|---|
| 普通静态住宅代理 | 多人共享 | 较低 |
| Private | 最多与另外两名用户共享 | 中等 |
| Dedicated | 独享 | 较高 |

特别注意，Private 并不一定意味着完全独享。

如果业务明确要求独享 IP，需要查看 Dedicated 套餐的具体说明。

### 6.3 每月 $6 购买 20 个 IP 真的划算吗？

假设购买 $6 的入门套餐。

```text
套餐费用：$6/月
IP 数量：20 个
平均单价：$0.30/IP
```

如果实际只使用一个 IP，成本会发生明显变化。

| 实际使用数量 | 每个实际使用 IP 的平均成本 |
|---:|---:|
| 1 个 | $6.00 |
| 2 个 | $3.00 |
| 5 个 | $1.20 |
| 10 个 | $0.60 |
| 20 个 | $0.30 |

对于个人用户，如果只需要一个固定出口，单独购买按 IP 计费的产品可能更加划算。

### 6.4 Webshare 支持哪些付款方式？

根据官方支付说明，目前支持的付款方式包括：

- Visa
- Mastercard
- American Express
- Google Pay
- Apple Pay
- JCB
- China UnionPay
- Discover

部分支付选项受到设备及地区限制。

官方说明：

[Webshare Payment Methods](https://help.webshare.io/en/articles/8370525-which-payment-methods-can-i-use)

---

## 7. 如何选择海外 VPS

VPS 全称为 Virtual Private Server，即虚拟专用服务器。

购买海外 VPS 时，建议优先关注以下参数。

| 参数 | 主要影响 |
|---|---|
| CPU | 计算性能 |
| RAM | 程序运行及并发能力 |
| SSD / NVMe | 数据存储及读取速度 |
| Bandwidth | 网络带宽 |
| Transfer | 每月可用流量 |
| Location | 服务器所在地区 |
| IPv4 | 公网访问能力 |
| Network Route | 网络线路及连接质量 |
| Renewal Price | 后续续费成本 |

### 7.1 常见海外 VPS 服务商

| 服务商 | 官方网站 | 主要特点 |
|---|---|---|
| BandwagonHost | [官网](https://bandwagonhost.com) | 多种线路及机房 |
| DMIT | [官网](https://www.dmit.io) | 多种国际网络线路 |
| Vultr | [官网](https://www.vultr.com) | 多地区及灵活计费 |
| DigitalOcean | [官网](https://www.digitalocean.com) | 开发及云计算服务 |
| Hostinger | [官网](https://www.hostinger.com) | VPS 及网站托管 |
| Hetzner | [官网](https://www.hetzner.com) | 云服务器及独立服务器 |
| Linode | [官网](https://www.linode.com) | 云计算及开发环境 |
| AWS | [官网](https://aws.amazon.com) | 综合云计算服务 |
| Google Cloud | [官网](https://cloud.google.com) | 云计算及 AI 服务 |

### 7.2 常见网络线路

| 线路 | 基本说明 |
|---|---|
| CN2 GIA | 中国电信高端国际网络线路 |
| CN2 GT | 中国电信国际网络产品 |
| CMI | 中国移动国际网络 |
| CUII / AS9929 | 中国联通相关精品网络 |
| BGP | 多网络路由互联方式 |

线路名称只能作为选购参考，实际质量还需要结合所在地、运营商、延迟和丢包率进行判断。

### 7.3 新手购买 VPS 的建议

- 优先选择支持月付的套餐
- 先测试网络再决定是否长期购买
- 查看首次购买价格和续费价格
- 确认是否包含独立 IPv4
- 确认流量超额后的收费方式
- 查看服务商退款政策
- 注意自动续费设置

---

## 8. VPS 中转与固定出口的区别

部分网络架构会同时使用 VPS 和固定公网出口。

两者的作用有所不同。

| 组件 | 主要作用 |
|---|---|
| 本地设备 | 发起网络请求 |
| 中转 VPS | 网络传输及路由管理 |
| 固定出口 | 提供相对固定的公网地址 |
| 目标服务器 | 提供最终访问的服务 |

### 常见网络架构

```mermaid
flowchart LR
    A[本地设备] --> B[中转 VPS]
    B --> C[固定网络出口]
    C --> D[目标服务器]
```

### 为什么购买住宅 IP 后依然可能很慢？

影响网络速度的因素包括：

- 本地宽带质量
- 国际网络线路
- 服务器所在地区
- 服务器带宽
- 网络拥堵程度
- 数据传输距离
- 网络丢包率
- 代理服务器性能

住宅属性不能直接决定网络速度。

增加中转服务器也会增加运维成本和潜在故障点，建议根据实际网络测试结果决定是否需要。

---

## 9. IP 质量检测工具推荐

### 9.1 IPinfo

官方网站：

[https://ipinfo.io](https://ipinfo.io)

主要功能：

- 查询公网 IP
- 查询 ASN
- 查询网络运营商
- 查询 IP 地理位置
- 查看部分网络属性

### 9.2 Scamalytics

官方网站：

[https://scamalytics.com/ip](https://scamalytics.com/ip)

主要功能：

- 查询 IP 欺诈风险评分
- 查看部分代理网络属性
- 查看相关风险信息

### 9.3 MaxMind

官方网站：

[https://www.maxmind.com](https://www.maxmind.com)

主要功能：

- IP 地理位置查询
- 网络归属查询
- 地理位置数据库服务
- 商业风险分析

### 9.4 IP2Location

官方网站：

[https://www.ip2location.com](https://www.ip2location.com)

主要功能：

- IP 国家及城市查询
- 网络服务商查询
- 网络类型查询
- 地理位置数据库服务

### 9.5 AbuseIPDB

官方网站：

[https://www.abuseipdb.com](https://www.abuseipdb.com)

主要功能：

- IP 滥用记录查询
- 历史投诉查询
- 恶意网络活动记录查询

### 9.6 检测工具汇总

| 工具 | 主要用途 |
|---|---|
| IPinfo | IP 归属及 ASN |
| Scamalytics | 欺诈风险评分 |
| MaxMind | 地理位置及网络属性 |
| IP2Location | IP 地址及网络信息 |
| AbuseIPDB | 历史滥用记录 |

### 检测时需要注意

- 不同数据库的更新周期存在差异
- 城市定位不一定完全准确
- 不同平台具有不同的评分规则
- 部分工具分数越高代表风险越高
- 部分工具分数越低代表风险越高
- 相同 IP 段内的地址也可能具有不同的历史信誉

不要仅根据单个网站的评分判断一个 IP 的质量。

---

## 10. 如何检测网络连接质量

以下命令适用于日常网络诊断及自己管理的服务器。

### 10.1 查询当前公网 IP

在 Windows PowerShell、Linux 或 macOS 终端中执行：

```bash
curl https://ipinfo.io/json
```

Windows PowerShell 用户也可以使用：

```powershell
Invoke-RestMethod https://ipinfo.io/json
```

可以查看当前网络的公网 IP、运营商及地理位置等信息。

### 10.2 测试网络延迟

Windows：

```powershell
ping -n 20 example.com
```

Linux / macOS：

```bash
ping -c 20 example.com
```

### 10.3 查看网络路由

Windows：

```powershell
tracert example.com
```

Linux / macOS：

```bash
traceroute example.com
```

### 10.4 如何判断网络质量？

以下为一般网络体验的参考范围。

| 网络延迟 | 参考体验 |
|---|---|
| 0～50 ms | 较低延迟 |
| 50～100 ms | 较流畅 |
| 100～200 ms | 一般跨境网络可用 |
| 200～300 ms | 延迟较明显 |
| 300 ms 以上 | 实时交互体验可能下降 |

除了平均延迟，还应关注：

- 丢包率
- 延迟波动
- 实际下载速度
- 高峰期网络表现
- 长连接稳定性

部分服务器会限制 ICMP 请求，因此 Ping 超时不能直接证明服务不可用。

---

## 11. Claude Code 网络配置注意事项

Claude Code 与浏览器访问方式存在一定区别。

浏览器可以正常访问网站，并不意味着终端中的开发工具一定能够正常连接。

### 11.1 Claude Code 支持的代理协议

根据 Claude Code 官方网络配置文档：

| 协议 | 直接支持情况 |
|---|---|
| HTTP Proxy | 支持 |
| HTTPS Proxy | 支持 |
| SOCKS Proxy | 不直接支持 |

### 11.2 常见网络环境变量

Claude Code 支持以下网络环境变量。

| 环境变量 | 用途 |
|---|---|
| HTTP_PROXY | HTTP 请求代理 |
| HTTPS_PROXY | HTTPS 请求代理 |
| NO_PROXY | 排除指定网络地址 |
| NODE_EXTRA_CA_CERTS | 配置额外的证书信任 |

在企业网络环境下，可以根据网络管理员提供的配置进行设置。

### 11.3 安全注意事项

- 不要将 SSH 私钥上传到公开仓库
- 不要公开服务器登录密码
- 不要将 API Key 写入公开配置文件
- 不要将完整代理账号密码发送给陌生人
- 不要随意执行来源不明的一键安装脚本
- 不要为了排查连接问题直接关闭 TLS 证书验证

官方文档：

[Claude Code Network Configuration](https://code.claude.com/docs/en/network-config)

---

## 12. 三种不同预算方案

### 方案一：日常个人使用

**参考预算：额外 $0～5/月**

适合：

- 日常 AI 对话
- AI 写作
- 翻译
- 文档处理
- 普通办公

如果所在地属于官方支持地区，现有网络连接也足够稳定，可以继续使用当前网络环境。

没有必要单独购买高价住宅 IP。

---

### 方案二：个人开发及固定出口需求

**参考预算：$10～20/月**

适合：

- 个人开发者
- 远程办公
- 服务器部署
- 固定公网出口需求
- 网络应用测试

参考成本如下。

| 项目 | 月费用 |
|---|---:|
| 海外 VPS | $9.99 |
| 固定 ISP IP | $3.80 |
| 合计 | **$13.79** |

年度费用：

```text
$13.79 × 12 = $165.48
```

以上为成本计算示例，实际价格取决于服务商和套餐配置。

---

### 方案三：企业及团队使用

**参考预算：$30/月以上**

适合：

- 企业办公
- 团队协作
- 跨境业务
- 海外网站运营
- 企业开发环境

建议重点考虑：

- 独享网络资源
- 多线路备份
- 固定公网地址
- 网络监控
- 权限管理
- 数据安全
- 服务可用性保障
- 集中账单管理

---

### 三种方案成本对比

| 方案 | 每月参考预算 | 每年参考预算 |
|---|---:|---:|
| 日常个人使用 | $0～5 | $0～60 |
| 个人开发及固定出口 | $10～20 | $120～240 |
| 企业及团队使用 | $30+ | $360+ |

以上费用未包含 Claude Pro、Claude Max 等 AI 产品的订阅费用。

---

## 13. 海外 VPS 和住宅 IP 如何付款

购买海外 VPS、住宅 IP、域名以及海外软件时，很多用户都会遇到支付问题。

常见情况包括：

- 没有 Visa 信用卡
- 没有 Mastercard 信用卡
- 商户不支持支付宝
- 商户不支持微信支付
- 国内银行卡无法完成支付
- 不支持直接使用 USDT 付款
- 海外订阅自动续费失败

### 常见海外支付方式

| 支付方式 | 特点 |
|---|---|
| Visa 信用卡 | 海外商户覆盖范围广 |
| Mastercard 信用卡 | 支持多种国际消费场景 |
| PayPal | 取决于商户是否支持 |
| Apple Pay | 取决于设备、卡片及商户 |
| Google Pay | 取决于地区、卡片及商户 |
| 美国虚拟卡 | 在线开卡，适合部分海外支付场景 |
| USDT | 需要商户直接支持或通过相应支付服务使用 |

对于没有合适国际银行卡的用户，可以了解美国虚拟卡的使用方式。

---

## 14. CoreGold 美国虚拟卡开卡教程

[CoreGold](https://coregold.io) 提供美国 Visa 和 Mastercard 虚拟预付卡服务，支持 USDT 充值，可用于多种海外在线消费场景。

### 14.1 CoreGold 产品特点

- ✅ 美国 Visa / Mastercard 虚拟卡
- ✅ 邮箱注册，免 KYC 开卡
- ✅ 支持 USDT-TRC20 充值
- ✅ 最低 $10 开卡入金，开卡费另计
- ✅ 自动生成账单地址
- ✅ 支持 Apple Pay 和 Google Pay 绑定
- ✅ 支持支付宝及微信支付绑定
- ✅ 一张卡支持多个消费场景
- ✅ 支持 AI 订阅、海外购物、云服务及广告投放

### 14.2 常见消费场景

| 消费类型 | 常见平台 |
|---|---|
| AI 订阅 | ChatGPT、Claude、Gemini、Grok |
| AI 编程 | Cursor、GitHub Copilot |
| 云计算 | AWS、Google Cloud |
| 海外服务器 | VPS、网站托管服务 |
| 域名注册 | 海外域名服务商 |
| 广告投放 | Facebook、Google、TikTok |
| 数字钱包 | Apple Pay、Google Pay |
| 国内移动支付 | 支付宝、微信支付 |
| 海外软件 | 各类 SaaS 服务 |

> 不同卡段支持的消费场景可能存在差异。开卡前请确认对应商户的兼容性，最终支付结果以商户及发卡机构审核为准。

### 14.3 第一步：注册 CoreGold 账号

点击下方链接进入注册页面。

**[👉 注册 CoreGold 美国虚拟卡](https://app.coregold.io/signup?invite_code=SA_KKZ8)**

通过邮箱注册账号，并完成邮箱验证。

### 14.4 第二步：使用 USDT 充值

登录 CoreGold 后，进入账户充值页面。

1. 创建充值订单。
2. 选择 USDT-TRC20 网络。
3. 输入需要充值的金额。
4. 获取本次订单对应的收款地址。
5. 按照订单要求转入准确金额。
6. 等待区块链确认及平台入账。

#### 充值注意事项

- 每次充值前重新创建订单。
- 使用当前订单显示的收款地址。
- 确认充值网络为 TRC20。
- 按照订单要求支付准确金额。
- 不要使用已经失效的历史充值地址。
- 保存充值订单号及交易哈希（TXID）。

### 14.5 第三步：选择开卡套餐

CoreGold 提供不同类型的开卡套餐。

| 套餐 | 开卡费用 | 最低开卡入金 | 卡片充值费率 |
|---|---:|---:|---:|
| Diamond Plan | $4.99 | $10 | 2% |
| AI Subscription | $9.99 | $10 | 2% |

套餐及价格以平台实际展示为准。

普通海外消费、云服务及 AI 订阅用户，可以根据具体支付场景选择对应套餐和卡段。

### 14.6 第四步：计算实际开卡成本

以 Diamond Plan 套餐为例。

| 费用项目 | 金额 |
|---|---:|
| 开卡套餐费用 | $4.99 |
| 最低卡内入金 | $10.00 |
| 卡片充值手续费（2%） | $0.20 |
| **实际需要准备** | **$15.19** |

其中：

- $4.99 为开卡套餐费用。
- $10 为可用于消费的卡内余额。
- $0.20 为卡片充值手续费。

所有手续费均从 CoreGold 主账户余额中单独扣除。

#### 不同入金金额的预算参考

| 卡内入金 | 开卡费 | 充值手续费 | 合计需要准备 |
|---:|---:|---:|---:|
| $10 | $4.99 | $0.20 | $15.19 |
| $20 | $4.99 | $0.40 | $25.39 |
| $30 | $4.99 | $0.60 | $35.59 |
| $50 | $4.99 | $1.00 | $55.99 |
| $100 | $4.99 | $2.00 | $106.99 |
| $200 | $4.99 | $4.00 | $208.99 |

以上为 Diamond Plan 首次开卡及入金的费用示例，未包含链上转账费用及可能产生的其他交易费用。

### 14.7 第五步：获取虚拟卡信息

开卡成功后，可以查看以下信息。

- Card Number（银行卡号）
- Expiration Date（有效期）
- CVV（安全码）
- Cardholder Name（持卡人姓名）
- Billing Address（账单地址）
- ZIP Code（邮政编码）

请妥善保管银行卡信息，不要将完整卡号、CVV 或支付验证码提供给他人。

### 14.8 第六步：完成海外服务付款

以支持银行卡支付的海外 VPS 或网络服务商为例。

1. 登录服务商官方网站。
2. 选择需要购买的产品。
3. 确认套餐及续费价格。
4. 选择 Credit Card / Debit Card。
5. 填写 CoreGold 虚拟卡信息。
6. 按照发卡机构记录填写账单信息。
7. 确认实际支付金额。
8. 根据需要完成支付验证。
9. 提交付款。

### 14.9 CoreGold 其他费用说明

| 费用类型 | 收费标准 |
|---|---:|
| 卡片充值手续费 | 2% |
| 非美国地区商户跨境手续费 | 消费金额 × 1% + $0.50 |
| 授权失败手续费 | $0.40/笔 |
| 商户退款手续费 | 退款金额 × 5% |

所有手续费均通过主账户余额扣除。

建议保持主账户余额充足，避免账户产生欠费而影响关联卡片的正常使用。

具体费率及适用条件以平台最新公示为准。

### CoreGold 官方入口

- 🌐 [官方网站](https://coregold.io)
- 💳 [注册及开卡入口](https://app.coregold.io/signup?invite_code=SA_KKZ8)
- 📢 [Telegram 官方频道](https://t.me/coregoldcard)

---

## 15. Claude 订阅失败怎么办

Claude 订阅失败可能涉及多个因素，建议按照以下顺序进行排查。

### 15.1 检查官方支持地区

Claude 提供服务的国家和地区受到官方政策限制。

官方支持地区查询：

[Anthropic Supported Regions](https://www.anthropic.com/legal/supported-regions)

购买住宅 IP 或海外银行卡不会改变用户实际所在地及服务资格。

### 15.2 检查卡片余额

确保卡片余额能够覆盖：

- 实际订阅金额
- 适用税费
- 可能产生的汇率差额
- 必要的预授权金额

使用 CoreGold 时，主账户余额还需要能够覆盖相关手续费。

### 15.3 检查账单地址

核对以下内容是否与发卡机构记录一致。

- 姓名
- 国家
- 州或省
- 城市
- 街道地址
- 邮政编码

### 15.4 检查支付方式

确认付款方式符合商户的要求。

部分商户可能对以下卡片类型存在额外限制。

- 虚拟卡
- 预付卡
- 商业卡
- 海外发行的银行卡

### 15.5 检查 3DS 验证

部分交易可能需要完成 3D Secure 验证。

如果出现支付验证页面，请根据发卡机构提供的方式完成验证。

### 15.6 避免连续重复提交支付

如果支付失败，建议先查看交易记录并确认失败原因。

连续重复支付可能产生额外的授权失败费用，也可能触发支付平台的安全审核。

### 常见错误及解决办法

| 错误提示 | 可能原因 | 建议处理方式 |
|---|---|---|
| Your card was declined | 银行或商户拒绝交易 | 查询交易记录及拒绝原因 |
| Insufficient funds | 余额不足 | 补充卡片余额 |
| Incorrect CVC | 安全码错误 | 核对 CVV |
| Incorrect expiration date | 有效期错误 | 核对月份及年份 |
| Billing address mismatch | 账单地址不匹配 | 核对发卡机构记录 |
| Authentication required | 需要支付验证 | 完成相关验证 |
| Unsupported payment method | 不支持该付款方式 | 使用商户接受的支付方式 |

Claude 官方支付失败说明：

[Why was my card declined?](https://support.claude.com/en/articles/9402418-why-was-my-card-declined)

---

## 16. 常见问题 FAQ

### Q1：使用 Claude 必须购买住宅 IP 吗？

不需要。

如果用户所在地符合 Claude 官方服务要求，并且当前网络能够正常访问，就没有必要额外购买住宅 IP。

### Q2：双 ISP 一定比普通 ISP 好吗？

不一定。

双 ISP 属于部分服务商及检测工具使用的分类方式，不能单独作为网络质量的判断依据。

### Q3：静态住宅 IP 一定是独享的吗？

不一定。

静态表示 IP 地址相对固定，独享表示是否由单个客户使用，两者需要分别确认。

### Q4：每月 $6 的 Webshare 套餐是独享住宅 IP 吗？

入门级静态住宅代理属于共享套餐。

如果需要独享资源，应查看 Dedicated 套餐。

### Q5：IP 检测满分就不会被封号吗？

不能保证。

第三方 IP 评分与互联网平台内部的账号审核机制并不相同。

### Q6：住宅 IP 比 VPS 网络速度更快吗？

不一定。

网络速度主要受到物理距离、带宽、线路质量、服务器负载及丢包率等因素影响。

### Q7：Claude Code 支持 SOCKS5 吗？

根据官方网络配置文档，Claude Code 当前不直接支持 SOCKS 代理，支持 HTTP 和 HTTPS 代理。

### Q8：没有国际信用卡可以购买海外 VPS 吗？

部分服务商支持 PayPal、支付宝、Google Pay、Apple Pay 或其他支付方式。

也可以根据商户的支付政策选择兼容的美国虚拟卡。

### Q9：CoreGold 可以使用 USDT 充值吗？

可以，支持 USDT-TRC20 充值。

充值时需要按照当前订单的地址、网络及金额完成转账。

### Q10：CoreGold 最低需要准备多少钱开卡？

以 $4.99 的 Diamond Plan 套餐和最低 $10 卡内入金为例，包含 2% 卡片充值手续费后，共需要准备 $15.19。

### Q11：CoreGold 可以绑定 Apple Pay 和 Google Pay 吗？

支持符合条件的卡片绑定 Apple Pay 和 Google Pay，具体以对应卡段及钱包审核结果为准。

### Q12：CoreGold 可以绑定支付宝和微信支付吗？

支持符合条件的卡片绑定支付宝及微信支付，具体消费范围以支付平台规定为准。

### Q13：一张虚拟卡可以用于多个消费场景吗？

可以。

不同卡段的可用场景存在差异，建议开卡前查看卡片支持的消费类型。

### Q14：虚拟卡可以保证所有海外网站付款成功吗？

不能。

支付结果取决于商户政策、发卡机构、银行卡类型、交易金额及安全审核等因素。

### Q15：冻结或注销虚拟卡可以取消自动续费吗？

冻结或注销银行卡无法代替取消订阅。

如果不再使用某项服务，请前往对应商户官网、App Store 或 Google Play 正式取消自动续费。

---

## 17. 实用网站汇总

### AI 工具

| 网站 | 链接 |
|---|---|
| Claude | https://claude.ai |
| Claude Code | https://code.claude.com |
| ChatGPT | https://chatgpt.com |
| Gemini | https://gemini.google.com |
| Cursor | https://cursor.com |
| Grok | https://grok.com |

### IP 检测工具

| 网站 | 链接 |
|---|---|
| IPinfo | https://ipinfo.io |
| Scamalytics | https://scamalytics.com/ip |
| MaxMind | https://www.maxmind.com |
| IP2Location | https://www.ip2location.com |
| AbuseIPDB | https://www.abuseipdb.com |

### VPS 及网络服务

| 网站 | 链接 |
|---|---|
| Webshare | https://www.webshare.io |
| BandwagonHost | https://bandwagonhost.com |
| DMIT | https://www.dmit.io |
| Vultr | https://www.vultr.com |
| DigitalOcean | https://www.digitalocean.com |
| Hostinger | https://www.hostinger.com |
| Hetzner | https://www.hetzner.com |

### 海外支付

| 平台 | 链接 |
|---|---|
| CoreGold 官方网站 | https://coregold.io |
| CoreGold 注册开卡 | https://app.coregold.io/signup?invite_code=SA_KKZ8 |
| CoreGold Telegram | https://t.me/coregoldcard |

---

## 总结

选择海外网络环境时，建议先明确自己的实际需求。

对于普通用户，稳定的日常网络通常已经能够满足使用需求。

对于开发者，可以根据项目需求选择海外 VPS、云服务器及固定公网地址。

对于企业和团队，还需要综合考虑网络安全、权限管理、业务连续性以及长期运营成本。

购买海外服务时，也应提前确认付款方式、订阅周期、续费价格以及相关手续费。

如果需要美国虚拟卡完成海外在线消费，可以了解 CoreGold 提供的虚拟卡服务。

### 💳 CoreGold 美国虚拟卡

**USDT 充值｜美国 Visa / Mastercard｜AI 订阅｜海外 VPS｜Apple Pay｜Google Pay**

[![CoreGold](https://img.shields.io/badge/CoreGold-注册开卡-111111?style=for-the-badge)](https://app.coregold.io/signup?invite_code=SA_KKZ8)
[![Telegram](https://img.shields.io/badge/Telegram-官方频道-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/coregoldcard)

---

## 📚 持续更新

本仓库将持续更新以下内容。

- [ ] 海外 VPS 选购及价格对比
- [ ] 静态住宅 IP 服务商对比
- [ ] IP 质量检测工具使用教程
- [ ] Claude Pro 订阅及支付教程
- [ ] Claude Code 开发环境配置
- [ ] ChatGPT Plus / Pro 订阅教程
- [ ] Google Gemini 订阅教程
- [ ] 美国虚拟卡开卡及充值教程
- [ ] Apple Pay 和 Google Pay 绑卡教程
- [ ] 海外银行卡支付失败解决方案

如果本项目对你有所帮助，欢迎点击右上角的 ⭐ Star 收藏本仓库。

---

## 免责声明

本文由 CoreGold 整理并包含自身产品推广内容，主要用于网络技术学习、海外服务选购及支付知识分享。

本文与 Anthropic、OpenAI、Webshare 等第三方平台不存在官方合作或背书关系。

所有网络服务、价格、支付方式及产品政策均可能发生变化，请以相关平台最新官方说明为准。

请遵守所在地法律法规及各平台的服务条款，在符合服务资格的前提下使用相关产品。

---

**CoreGold 让海外支付更便捷。**

🌐 [官方网站](https://coregold.io) · 💳 [注册开卡](https://app.coregold.io/signup?invite_code=SA_KKZ8) · 📢 [Telegram 官方频道](https://t.me/coregoldcard)
