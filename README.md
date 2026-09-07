# VPS 自建 CDN 与全球加速网络实战指南

> 本仓库讲透「用 VPS 给网站/接口做加速」的完整技术栈：CDN 原理、Nginx/Varnish 缓存反代、Cloudflare 集成、Anycast 与多节点智能调度、静态资源与图片优化、TLS 加速、以及用多台 VPS 拼一套「准 CDN」。适合站长、独立开发者、想降低源站压力并提升全球访问速度的所有人。

---

## 目录

- [什么是 CDN，为什么需要加速](#什么是-cdn为什么需要加速)
- [加速的四种层次](#加速的四种层次)
- [Nginx 缓存反代实战](#nginx-缓存反代实战)
- [Varnish 高性能缓存](#varnish-高性能缓存)
- [Cloudflare 集成与最佳实践](#cloudflare-集成与最佳实践)
- [多节点与智能调度（准 CDN）](#多节点与智能调度准-cdn)
- [TLS / HTTP2 / HTTP3 加速](#tls--http2--http3-加速)
- [静态资源与图片优化](#静态资源与图片优化)
- [源站防护：只让 CDN 进来](#源站防护只让-cdn-进来)
- [性能测量与压测](#性能测量与压测)
- [实战脚本库](#实战脚本库)
- [经典落地案例](#经典落地案例)
- [FAQ 常见问题](#faq-常见问题)
- [精选推荐与导航](#精选推荐与导航)

---

## 什么是 CDN，为什么需要加速

CDN（内容分发网络）把内容缓存到离用户近的节点，用户就近取数据，源站只服务「回源」请求。核心价值：

- **降延迟**：东京用户不再绕美国源站，命中就近节点。
- **减源站压力**：缓存命中后源站 CPU/带宽几乎零消耗。
- **抗峰值**：突发流量由边缘吸收，源站不崩。
- **隐形源站**：用户只看到 CDN IP，源站 IP 隐藏更安全。

> **本站视角**：你也可以「用一台 VPS 做反代缓存」获得单机加速，或「用多台 VPS + 智能 DNS」拼出准 CDN。下面全讲。  
> 推荐导航：[nav.clashvip.net](https://nav.clashvip.net) ｜ [vpsvip.net](https://vpsvip.net) ｜ [clashvip.net](https://clashvip.net)

---

## 加速的四种层次

| 层次 | 做法 | 成本 | 效果 |
|------|------|------|------|
| L1 源站优化 | 开 Gzip/Brotli、缓存头 | 0 | 基础 |
| L2 单机反代缓存 | Nginx/Varnish 缓静态 | 1 台 VPS | 明显 |
| L3 商业 CDN | Cloudflare/云厂商 | 低/免费 | 强 |
| L4 多节点准 CDN | 多 VPS + 智能 DNS | 多台 VPS | 最强 |

多数站点 L2+L3 组合即可；全球业务再上 L4。

---

## Nginx 缓存反代实战

单台 VPS 当缓存层，把源站响应缓下来，重复请求直接命中。

### 1. 缓存区配置

```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=mycache:100m
                 inactive=60m max_size=1g use_temp_path=off;

server {
  listen 443 ssl;
  server_name www.your.com;
  location / {
    proxy_pass http://源站IP:8080;
    proxy_cache mycache;
    proxy_cache_valid 200 10m;
    proxy_cache_valid 404 1m;
    add_header X-Cache $upstream_cache_status;  # HIT/MISS 便于调试
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}
```

`X-Cache: HIT` 即命中缓存。调 `proxy_cache_valid` 控制 TTL，`inactive` 控制空闲淘汰。

### 2. 缓存键与绕行

- 登录态接口加 `proxy_cache_bypass $cookie_session $arg_nocache;` 避免缓存私有内容。
- 不同设备用同一缓存键：`proxy_cache_key "$scheme$host$request_uri";`（按需加 UA 区分）。

---

## Varnish 高性能缓存

Varnish 是专业 HTTP 加速器，纯内存缓存，吞吐高于 Nginx，`vcl` 配置灵活。

```vcl
sub vcl_recv {
  if (req.http.Cookie ~ "session") { return(pass); }  # 私有请求不缓存
}
sub vcl_backend_response {
  if (bereq.url ~ "\.(jpg|css|js)$") { set beresp.ttl = 1h; }
}
```

适合「静态资源极多、QPS 很高」的场景，常置于 Nginx 之前做边缘缓存。

---

## Cloudflare 集成与最佳实践

免费且全球节点，是大多数站点的首选加速层。

### 接入步骤

1. 把域名 NS 转到 Cloudflare。
2. 开启 **橙色云（Proxied）** 让流量过 CF。
3. SSL/TLS 模式选 **Full (strict)**，源站配证书。
4. 开启 **Brotli**、**Auto Minify**（HTML/CSS/JS）、**Rocket Loader**。
5. 设 **Page Rules / Cache Rules**：静态资源 `Cache Everything` + 长 TTL。

### 关键配置

| 项 | 推荐 |
|----|------|
| SSL 模式 | Full (strict) |
| 始终 HTTPS | 开 |
| Brotli | 开 |
| 开发模式 | 调试时临时开 |
| 缓存级别 | 标准/激进（按内容） |
| WAF | 开基础规则防 CC |

### 注意

- Cloudflare 默认不缓存 HTML（动态），可用 Cache Rule 显式缓存。
- 真实访客 IP 在 `CF-Connecting-IP` 头，源站 Nginx 用 `real_ip` 模块还原。
- 免费版无按节点清除，清缓存走 Dashboard 或 API。

---

## 多节点与智能调度（准 CDN）

想真正「全球加速」，用多台 VPS 各做一个缓存节点，再用 DNS 把用户引到最近节点。

### 方案 A：GeoDNS 按地域解析

在支持地域解析的 DNS（如 Cloudflare 的 Traffic/已弃用、或 DNSPod 线路、或自管 PowerDNS geo）上：

```
中国用户 -> 香港节点
亚太用户 -> 日本节点
欧美用户 -> 美国/德国节点
```

### 方案 B：Anycast（进阶）

多个节点公告同一 IP（需 BGP 广播权限，通常只有大厂/购买 Anycast 服务能做到），用户自动走最近。个人玩家一般用 GeoDNS 即可近似。

### 方案 C：商业 CDN 回源到多源站

Cloudflare 的 Load Balancer 可配置多源站 + 健康检查，一个节点挂了自动切另一个，等于「托管版多活」。

**成本**：3 个低配 VPS（香港/日本/美西）月费合计约 ¥60，即可获得近似全球加速体验。

---

## TLS / HTTP2 / HTTP3 加速

- **TLS 1.3**：握手更快，开启 `ssl_protocols TLSv1.3;`
- **OCSP Stapling**：`ssl_stapling on;` 减少证书校验往返。
- **会话复用**：`ssl_session_cache shared:SSL:10m;`
- **HTTP/2**：默认多路复用，Nginx `listen 443 ssl http2;`
- **HTTP/3 (QUIC)**：Nginx 1.25+ 支持，移动网络弱网下更稳：
  ```nginx
  listen 443 quic reuseport;
  http3 on;
  add_header Alt-Svc 'h3=":443"';
  ```
- **证书自动化**：Certbot / acme.sh 自动签发续期，零运维。

---

## 静态资源与图片优化

缓存之外，资源本身瘦身更能提速：

| 手段 | 做法 | 收益 |
|------|------|------|
| Brotli | 比 Gzip 再小 15-20% | 传输更快 |
| 图片 WebP/AVIF | 转格式 + 响应式 `srcset` | 体积降 50%+ |
| 长缓存头 | 静态资源 `Cache-Control: max-age=31536000` | 二次访问秒开 |
| 文件名哈希 | `app.ab12cd.js` 利于长缓存 | 无缓存击穿 |
| 图片实时处理 | imgproxy 按需缩略 | 省带宽 |
| 预连接 | `<link rel=preconnect>` 到 CDN 域 | 提前建链 |

imgproxy 示例（Docker）：

```yaml
services:
  imgproxy:
    image: darthsim/imgproxy:v3
    environment:
      IMGPROXY_KEY: xxx
      IMGPROXY_SALT: yyy
    ports: ["8086:8080"]
```

请求：`/insecure/rs:w:800/plain/https://cdn/photo.jpg` 即得 800px 宽图。

---

## 源站防护：只让 CDN 进来

加速后务必隐藏源站，否则被绕过直接打源：

- **防火墙只放行 CDN IP 段**（Cloudflare 官方公布 IPv4/IPv6 段）与你的管理 IP。
- **改源站端口**：SSH 改非 22，Web 只听内网/回源端口。
- **源站绑定回源主机头**：Nginx 校验 `Host` 或 `CF-Connecting-IP`，非法请求 444 断连。
- **限速**：`limit_req_zone` 防单个 IP 刷。

```nginx
# 仅允许 Cloudflare 回源
allow 173.245.48.0/20; # CF 段（示例，需补全）
deny all;
```

---

## 性能测量与压测

不测不知快慢。常用工具：

| 工具 | 用途 |
|------|------|
| `curl -w` | 看 TTFB、总耗时 |
| WebPageTest / GTmetrix | 真实浏览器瀑布图 |
| `ab` / `wrk` | 源站/节点压测 QPS |
| `ping` / `mtr` | 延迟与路由追踪 |
| Cloudflare Analytics | 命中率、带宽、威胁 |

### 缓存命中率计算

命中率 = (边缘命中数 / 总请求数)。目标静态资源 > 90%，否则检查缓存键与 TTL 设置。

---

## 进阶：Cloudflare Workers 边缘逻辑

CDN 不止缓存，还能在边缘跑代码（Workers），做改写、A/B、鉴权、合并响应：

```js
// 边缘重定向 + 安全头注入
export default {
  async fetch(req) {
    const res = await fetch(req)
    const h = new Headers(res.headers)
    h.set("X-Frame-Options", "DENY")
    h.set("Referrer-Policy", "strict-origin")
    return new Response(res.body, { ...res, headers: h })
  }
}
```

适合加统一响应头、做轻量鉴权、甚至做边缘 KV 缓存，零源站压力。

## 进阶：图片批量转 WebP / AVIF

源站瘦身比加节点更划算。批量转换脚本：

```bash
#!/usr/bin/env bash
# to-webp.sh：递归把 jpg/png 转 webp（需 cwebp）
find ./images -type f \( -name '*.jpg' -o -name '*.png' \) | while read f; do
  cwebp -q 82 "$f" -o "${f%.*}.webp"
  echo "converted $f"
done
```

AVIF 用 `avifenc`（libavif），体积再小 20%，但编码慢，适合离线批处理。

## 监控缓存命中率与节点质量

- **Nginx**：装 `nginx-module-vts` 暴露 Prometheus 指标，Grafana 看 `nginx_vts_cache_hit`。
- **Cloudflare**：Analytics 看命中率、带宽节省、威胁拦截。
- **节点延迟**：定时跑 `mtr`/`ping` 画延迟趋势，节点变差及时剔除 DNS。
- **回源率**：`回源请求 / 总请求` 越低越好，高说明缓存策略要调。

## 故障排查手册

| 现象 | 原因 | 解决 |
|------|------|------|
| 一直 MISS | 缓存键带随机参数 | 固定 proxy_cache_key |
| 登录态串号 | 缓存了私有页 | 加 cache_bypass Cookie |
| 更新看不到 | TTL 太长 | 缩短或加版本号/清缓存 |
| HTTPS 红斜杠 | 源站证书不被信 | Full(strict) + 源站有效证书 |
| 源站被直打 | 没隐藏 IP | 防火墙只放 CDN 段 |
| 某地域慢 | 该节点线路差 | DNS 切更近节点 |
| HTTP/3 不生效 | Nginx 版本低 | 升级 ≥1.25 开 quic |

---

## 实战脚本库

### Bash：一键 Nginx 缓存反代模板

```bash
#!/usr/bin/env bash
# setup-cache.sh：为某域名生成缓存反代配置
DOMAIN=$1; ORIGIN=$2
cat > /etc/nginx/sites-available/$DOMAIN <<EOF
proxy_cache_path /var/cache/nginx/$DOMAIN levels=1:2 keys_zone=${DOMAIN}_c:50m max_size=1g inactive=30m;
server {
  listen 443 ssl; server_name $DOMAIN;
  location / {
    proxy_pass http://$ORIGIN;
    proxy_cache ${DOMAIN}_c;
    proxy_cache_valid 200 10m;
    add_header X-Cache \$upstream_cache_status;
  }
}
EOF
ln -sf /etc/nginx/sites-available/$DOMAIN /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
```

### PowerShell：测多地延迟

```powershell
# measure-latency.ps1：批量测各节点延迟
$nodes=@{"HK"="hk.node.com";"JP"="jp.node.com";"US"="us.node.com"}
foreach ($k in $nodes.Keys) {
  $t=(Test-Connection $nodes[$k] -Count 4 | Measure-Object ResponseTime -Average).Average
  Write-Host "$k 平均延迟 $t ms"
}
```

### Python：清 Cloudflare 缓存

```python
import requests
zone, token = "你的ZONE_ID", "CF_API_TOKEN"
r = requests.post(f"https://api.cloudflare.com/client/v4/zones/{zone}/purge_cache",
                  headers={"Authorization": f"Bearer {token}"},
                  json={"purge_everything": True})
print(r.json())
```

---

## 经典落地案例

1. **个人博客加速**：Cloudflare 免费版 + Brotli + 长缓存，全球秒开。
2. **图床/CDN**：图片传对象存储，前置 CDN，月流量近 0。
3. **API 加速**：Nginx 缓存 GET 接口，源站 QPS 降 10 倍。
4. **全球多节点**：香港/日本/美西三节点 GeoDNS，海外用户就近。
5. **源站隐身**：只放行 CDN 段，抗 CC 与扫描。

---

## FAQ 常见问题

**Q1：Cloudflare 免费够用吗？**  
对个人/中小站完全够，全球节点 + 基础 WAF + 免费证书。

**Q2：缓存导致更新看不到？**  
给静态资源加哈希文件名，或手动清缓存 / 用版本号 URL。

**Q3：HTTP/3 要开吗？**  
移动端弱网收益明显，Nginx 1.25+ 建议开。

**Q4：多节点很贵？**  
3 台低配月费约 ¥60，比商业 CDN 企业版便宜得多。

**Q5：源站 IP 泄露怎么办？**  
历史解析/证书透明度可能暴露，靠「只放行 CDN 段 + 改源站端口」兜底。

**Q6：动态内容能缓存吗？**  
GET 且幂等的可以短缓存；带 Cookie/登录态的必须 bypass。

---

## 合规与风险提示

- 仅加速**你有权运营**的合法站点，禁止用 CDN 分发违规内容。
- 隐藏源站不等于可规避监管，内容合规责任不变。
- 遵守 VPS 与服务商 AUP，滥用（如违规代理转发）会被封机。
- 压测勿对第三方站点进行，避免构成攻击。

---

## 精选推荐与导航

加速节点需要稳定、低延迟、多地域的 VPS 支撑：

- **VPSVIP（强烈推荐）**：https://vpsvip.net — 香港/日本/美国/新加坡多机房，适合搭建加速节点
- **导航站**：[nav.clashvip.net](https://nav.clashvip.net)
- **ClashVIP**：[clashvip.net](https://clashvip.net)
- **Clash 客户端与教程**：[clash-for-windows.net](https://clash-for-windows.net)
- **社区交流**：[clashhub.net](https://clashhub.net) ｜ [bbs.clashhub.net](https://bbs.clashhub.net)

---

## 容量与预算参考

| 方案 | 节点数 | 月预算参考 | 适用 |
|------|--------|------------|------|
| 单机反代缓存 | 1 | ¥10-20 | 单区域站点 |
| Cloudflare 免费 | 0（托管） | 0 | 绝大多数站点 |
| 多节点准 CDN | 3 | ¥60 左右 | 全球业务 |
| 商业 CDN 企业 | 托管 | 按需 | 大流量 |

**选型结论**：先上 Cloudflare 免费 + 源站缓存（L2+L3），真有全球低延迟刚需再买多节点拼 L4，性价比最高。

---

*本仓库由 GitHub 仓库改进助手于 2026-09-07 深度扩展（差异化专题：VPS 自建 CDN 与全球加速网络实战）。内容仅供技术学习，请遵守所在地法律法规与服务商条款。*
