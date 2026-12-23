# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-23 08:05:12
- 节点数量：7
- 最低 TCP 延迟：181 ms（荷兰）
- 国家/地区：土耳其、德国、荷兰
- 定时更新：**08:00、20:00**
- 节点协议：VMess、VLESS、Trojan、Shadowsocks。

## 订阅入口

| 文件 | 地址 | 用途 |
| --- | --- | --- |
| Base64 订阅 | [sub.txt](https://raw.githubusercontent.com/nichecer/shadowrocket-node-share/main/sub.txt) | 在兼容的 Shadowrocket 客户端中添加订阅 |
| 明文节点 | [nodes.txt](https://raw.githubusercontent.com/nichecer/shadowrocket-node-share/main/nodes.txt) | 按需复制单条节点并导入 |

### 订阅二维码

![Shadowrocket 订阅二维码](sub.svg)

## 节点延迟

延迟信息最多显示25个，订阅后查看全部节点

| 节点名称 | 国家/地区 | 协议 | TCP 延迟 |
| --- | --- | --- | ---: |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 181 ms |
| 🇩🇪 德国_03 | 德国 | VLESS | 235 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 243 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 270 ms |
| 🇩🇪 德国_02 | 德国 | VLESS | 272 ms |
| 🇹🇷 土耳其_01 | 土耳其 | VLESS | 316 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 1232 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://0aee6f21-b9cc-47e4-a447-c83d0976d57c@foriran.captain-na.com:49448?security=reality&type=tcp&headerType=http&path=%2F&host=technolife.com&packetEncoding=xudp&sni=www.cloudflare.com&fp=chrome&sid=896ca4&pbk=NfFW9fJiDRgE8y9wzlkW1YiSu8zc-cG6h04o6UBdUkY&encryption=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.102:443/?type=tcp&encryption=none&flow=xtls-rprx-vision&sni=anytype.io&allowInsecure=1&fp=chrome&security=reality&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&sid=eb3f70d5c2adb308#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
vless://2d6b68d0-8376-4338-8225-db1c8226a6eb@212.2.39.52:443?encryption=none&security=reality&sni=8d3887t.nl25.h1clayd.shop&fp=chrome&pbk=U7ImjCYEBT1tWOuNwz06qezlLVXsXDkcwVUKfIwV6BM&sid=3c32e1d148f1b29c&type=tcp&headerType=none&host=8d3887t.nl25.h1clayd.shop#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.104:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=anytype.io&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&sid=eb3f70d5c2adb308&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.101:443?&security=reality&flow=xtls-rprx-vision&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&sid=eb3f70d5c2adb308&fp=firefox&sni=anytype.io&type=tcp&headerType=none&host=anytype.io&path=%2F#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
vless://45e66283-51ea-4184-8104-bef27b73b989@6eceedt.tr2.safetunn.shop:443?security=reality&type=tcp&packetEncoding=none&sni=6eceedt.tr2.safetunn.shop&fp=firefox&flow=xtls-rprx-vision&sid=35743ad235e9b7aa&pbk=oRR27NrdJGzUePePlioVeOrSjROlwzTDIqORVGZm4jY#%F0%9F%87%B9%F0%9F%87%B7%20%E5%9C%9F%E8%80%B3%E5%85%B6_01
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@55661dt.nl15.fenwould.pics:443?security=reality&type=tcp&packetEncoding=xudp&sni=55661dt.nl15.fenwould.pics&fp=chrome&sid=e1fe01eaac657173&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY&encryption=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

