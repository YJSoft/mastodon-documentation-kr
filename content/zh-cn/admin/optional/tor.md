---
title: Tor 洋葱服务
description: 为现有的 Mastodon 服务器添加洋葱地址。
menu:
  docs:
    weight: 20
    parent: admin-optional
---

为现有的 Mastodon 服务器添加一个 `.onion` 地址后，用户就可以使用 Tor 浏览器访问。账户地址和联邦通信继续使用原有域名。本例假设公开的 HTTPS 网站已可用，且 Tor 和 Nginx 运行在同一台主机上。

## 安装 Tor {#install}

按照[适用于服务器操作系统的 Tor 项目安装指南](https://support.torproject.org/little-t-tor/getting-started/installing/)安装 Tor 守护进程。下文的路径和 systemd 单元名适用于 Debian 的默认 Tor 实例。

## 生成洋葱地址 {#configure}

在 `/etc/tor/torrc` 中加入以下两行。Tor 会将洋葱服务虚拟端口 80 上的连接转发给监听本机回环接口的 Nginx。选择一个尚未占用的本地端口，在两处配置中使用相同的端口号。

```text
HiddenServiceDir /var/lib/tor/mastodon/
HiddenServicePort 80 127.0.0.1:8080
```

重启守护进程，读取 Tor 生成的主机名。服务目录中的其他文件应保密。持有私钥的人可以使用同一个洋葱地址提供服务。

```bash
sudo systemctl restart tor@default.service
sudo cat /var/lib/tor/mastodon/hostname
```

v3 主机名由 56 个 Base32 字符（小写字母 a–z 和数字 2–7）及后缀 `.onion` 组成。这些字符编码了服务的公钥、校验和及版本。将下文中所有的 `ONION_HOSTNAME` 替换为文件中的**完整主机名（含后缀）**。[Tor 地址规范](https://spec.torproject.org/rend-spec/encoding-onion-addresses.html) · [洋葱服务配置指南](https://community.torproject.org/onion-services/setup/)

## 配置 Mastodon 和 Nginx {#nginx}

在 `.env.production` 中将主机名加入 `ALTERNATE_DOMAINS`，让 Rails 接受带有该 Host 头的请求。只填写主机名，已有条目时用逗号分隔后追加。保留原有的 `LOCAL_DOMAIN` 和 `WEB_DOMAIN` 设置，并重启使用该环境配置的 Mastodon 进程。

```ini
ALTERNATE_DOMAINS=ONION_HOSTNAME
```

把现有 HTTPS 服务器块中的应用配置移入 `/etc/nginx/snippets/mastodon-app.conf`，在两个服务器块中都包含该文件。共享文档根目录、上传大小限制、静态文件位置、流式 API 和 Rails 反向代理位置及错误处理。监听地址、主机名和 TLS 设置分别留在各自的服务器块中，公开站点的 HTTP 到 HTTPS 重定向留在公开 HTTP 监听器上。可以参考 [Mastodon 的 Nginx 模板](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/dist/nginx.conf)核对部署所用的指令。

```nginx
server {
    listen 127.0.0.1:8080;
    server_name ONION_HOSTNAME;
    include /etc/nginx/snippets/mastodon-app.conf;
}
```

在反向代理位置中，通过 `proxy_set_header Host $host` 和 `proxy_set_header X-Forwarded-Proto $scheme` 转发原始主机名和实际协议。当前 Mastodon 对洋葱主机名跳过自动 HTTPS 重定向。[Mastodon 生产环境配置](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/config/environments/production.rb)

Tor 从回环地址连接 Nginx，不会传递访问者的 IP 地址。如果 Nginx 也直接接收公开网站的请求，请在 Rails 和流式 API 两处代理位置中用以下配置替换现有的客户端 IP 转发指令。如果公开站点前面另有受信任的代理，请在公开监听器上保留已经验证过的客户端 IP 处理方式，仅对洋葱连接应用以下配置。多位洋葱用户可能会共用同一个按 IP 计算的请求限额。

```nginx
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header Forwarded "";
proxy_set_header Client-IP "";
```

## 公布洋葱地址并验证访问 {#http}

访问公开 HTTPS 网站时，Tor 浏览器可以提示用户前往对应的洋葱页面。在 Nginx 的 `http` 层级加入以下配置，并将 `mastodon.example` 替换为公开网站主机名。生成的绝对 URL 保留原请求的路径和查询字符串。[Tor 项目的 Onion-Location 指南](https://community.torproject.org/onion-services/advanced/onion-location/)

```nginx
map "$scheme:$host" $mastodon_onion_location {
    default "";
    "https:mastodon.example" http://ONION_HOSTNAME$request_uri;
}
```

将下列指令与原有响应头一起放入返回 HTML 的位置，在 Mastodon 模板中包括 `location /` 和 `location @mastodon`。按 Nginx 的默认继承规则，自行设置响应头的位置不会继承仅在服务器块中设置的响应头。映射值为空时（如洋葱站点本身），该响应头会被省略。

```nginx
add_header Onion-Location $mastodon_onion_location always;
```

检查配置并重新加载 Nginx。用第一个请求检查状态和重定向目标，确认可以通过回环接口打开 Mastodon 页面。如果重定向到该洋葱主机的 HTTPS 地址，本例中仅支持 HTTP 的监听器将无法提供服务。然后检查第二个响应的洋葱地址是否包含原有查询字符串。

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -sS -D - -o /dev/null -H 'Host: ONION_HOSTNAME' http://127.0.0.1:8080/
curl -sS -D - -o /dev/null 'https://mastodon.example/about?from=tor'
```

如果配置检查提示主机名过长而无法建立服务器名称哈希表，请在 `http` 层级增大 `server_names_hash_bucket_size`（例如设为 128），然后重新检查。

最后，在 Tor 浏览器中打开 `http://ONION_HOSTNAME/`，测试个人资料、媒体、登录和实时更新。根据部署配置，Mastodon 生成的绝对链接、媒体 URL 或流式连接可能会使用公开域名或其他主机。

### 使用 Alt-Svc {#alt-svc}

支持 `Alt-Svc` 的客户端可以保留公开 HTTPS 站点的源，同时连接其他端点。替代端点必须在所公布的端口提供相应协议，且 TLS 证书必须对原公开主机名有效。上面的 HTTP 监听器已经足够用于 Onion-Location。[RFC 7838](https://www.rfc-editor.org/rfc/rfc7838.html#section-2.1)

## 加密与 HTTPS {#gotchas}

Tor 会加密浏览器与洋葱服务之间的连接，并通过洋葱地址验证服务身份。在本例中，Tor 通过本地 HTTP 将请求交给同一主机上的 Nginx。如果要直接通过 HTTPS 访问洋葱地址，还需配置 Tor 虚拟端口 443、TLS 监听器以及对该洋葱主机名有效的证书。[Tor 项目的 HTTPS 指南](https://community.torproject.org/onion-services/advanced/https/)
