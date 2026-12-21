# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-21 20:05:10
- 节点数量：9
- 最低 TCP 延迟：180 ms（荷兰）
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
| 🇳🇱 荷兰_04 | 荷兰 | VLESS | 180 ms |
| 🇩🇪 德国_04 | 德国 | VLESS | 193 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 194 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 235 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 242 ms |
| 🇩🇪 德国_02 | 德国 | VLESS | 255 ms |
| 🇩🇪 德国_03 | 德国 | VLESS | 293 ms |
| 🇹🇷 土耳其_01 | 土耳其 | VLESS | 316 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 1168 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@13.141.51.162:443?encryption=none&security=reality&sni=55661dt.nl9.hopnode.icu&fp=firefox&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY&sid=e1fe01eaac657173&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_04
vless://9acefc01-f649-42f8-a09e-9d62414f140b@217.60.30.216:443?encryption=none&security=reality&sni=zaermkrqrd.blog-forme.ru&fp=firefox&pbk=itwNAQkP0QD5oShKeR8LDWG7mVWU4ncOHrPG6tfaxns&sid=9d05fddce9180777&type=xhttp&host=217.60.30.216&path=%2Fstream%2Fzaermkrqrd&mode=packet-up#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@76574ct.nl8.h1clayd.click:443?encryption=none&security=reality&sni=76574ct.nl8.h1clayd.click&fp=random&pbk=9zW5lTDbs9svY-lzlPp-pq0j2Sr6g031SY0E-3xSHDc&sid=2ca59bdc5121f921&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://453ef2b3-5348-4214-8aed-4d684635b1fc@82.24.145.158:443?security=reality&type=xhttp&path=%2Fc2ebbdd6f634&packetEncoding=xudp&sni=ad70fbx.nl4.garnetvale.icu&fp=firefox&sid=eaf16e75feabc584&pbk=_nAced6S7uyPz0sjigvwEmN7CsYvJMOsumtBnqldEC8&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.102:443?security=reality&type=tcp&packetEncoding=xudp&sni=anytype.io&fp=chrome&flow=xtls-rprx-vision&sid=eb3f70d5c2adb308&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&encryption=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.101:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=anytype.io&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&sid=eb3f70d5c2adb308&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.104:443?encryption=none&flow=xtls-rprx-vision&fp=chrome&headerType=none&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&security=reality&sid=eb3f70d5c2adb308&sni=anytype.io&type=tcp#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
vless://45e66283-51ea-4184-8104-bef27b73b989@6eceedt.tr2.safetunn.shop:443?security=reality&type=tcp&packetEncoding=none&sni=6eceedt.tr2.safetunn.shop&fp=firefox&flow=xtls-rprx-vision&sid=35743ad235e9b7aa&pbk=oRR27NrdJGzUePePlioVeOrSjROlwzTDIqORVGZm4jY#%F0%9F%87%B9%F0%9F%87%B7%20%E5%9C%9F%E8%80%B3%E5%85%B6_01
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@e60833x.nl7.h1clayd.click:443?security=reality&type=xhttp&path=%2Fd20896a4ce30&packetEncoding=xudp&sni=e60833x.nl7.h1clayd.click&fp=qq&sid=2d2598d60447a967&pbk=jIRVNEf9SpuWP2nJrAbHGGIUnfzOmwZZlrNGw-Y-O2Q&mode=auto&encryption=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

