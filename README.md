# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-09 08:05:12
- 节点数量：29
- 最低 TCP 延迟：169 ms（美国）
- 国家/地区：EE、LT、德国、意大利、法国、波兰、瑞典、美国、荷兰、香港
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
| 🇺🇸 美国_01 | 美国 | VMESS | 169 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 207 ms |
| 🇸🇪 瑞典_02 | 瑞典 | VLESS | 214 ms |
| 🇩🇪 德国_05 | 德国 | VLESS | 218 ms |
| 🇩🇪 德国_01 | 德国 | SS | 222 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 222 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 224 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 227 ms |
| 🇩🇪 德国_04 | 德国 | SS | 231 ms |
| 🇪🇪 爱沙尼亚_01 | EE | VLESS | 234 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 236 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 245 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 250 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 252 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 260 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 264 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 267 ms |
| 🇫🇷 法国_01 | 法国 | VLESS | 267 ms |
| 🇩🇪 德国_02 | 德国 | VLESS | 268 ms |
| 🇩🇪 德国_03 | 德国 | VLESS | 270 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 270 ms |
| 🇸🇪 瑞典_04 | 瑞典 | VLESS | 274 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 277 ms |
| 🇸🇪 瑞典_03 | 瑞典 | VLESS | 280 ms |
| 🇭🇰 香港_01 | 香港 | VMESS | 286 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vmess://eyJ2IjoiMiIsInBzIjoi8J+HuvCfh7gg576O5Zu9XzAxIiwiYWRkIjoiMTcyLjIzNi4yNTIuMTYyIiwicG9ydCI6IjQ0MyIsImlkIjoiYTdlMjY1NDUtMGZiOC00ZDUwLTk0YmMtMzc0MGQ1N2EzM2U4IiwiYWlkIjoiMCIsInNjeSI6ImF1dG8iLCJuZXQiOiJ0Y3AiLCJ0eXBlIjoiIiwidGxzIjoiIiwiYWxwbiI6IiJ9
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@193.148.253.75:443?security=reality&type=tcp&packetEncoding=xudp&sni=f0d7aft.nl13.h1clayd.click&fp=firefox&sid=8956c57cb4c4f8d2&pbk=kkCGiCQCKnkozJR1KKCRNtmdBECmThCgI9VSv7iDcWI&encryption=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://6bdb99f8-ff57-48de-bc83-f81339e95337@88.216.130.52:443?security=reality&type=grpc&mode=gun&serviceName=api.v1.StreamService&packetEncoding=xudp&sni=cloud.on3ok.com&fp=firefox&sid=d1a124bd123d6fd6&pbk=shReJB9qcFJwR2jR0CElV3nrLVsxbi6DCQhA2nBLN3Q#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_02
vless://845f5627-0cbb-4bd1-b1ce-f50836a18ee9@4263735de24626gem.garluma.ir:3393?encryption=none&security=reality&sni=www.hetzner.com&fp=chrome&pbk=UOa0v_JpSPRPMO6ABMM7tIir-GclotOVfnbI2WqJGVE&sid=9791feaccc1ca4d8&pcs=cd6e838b9bfe31cab8b3d5c858b0d6223fe84ece236c1fdb281be93c302e1e6e&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_05
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.88:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@13.141.51.162:443?encryption=none&security=reality&sni=55661dt.nl9.hopnode.icu&fp=firefox&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY&sid=e1fe01eaac657173&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.216:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@13.141.36.164:443?encryption=none&security=reality&sni=ea3933t.fi1.h1clayd.click&fp=firefox&pbk=WAUjpahuVwoBV0yxsKiEUQZC5lm5IGAm7DwRMAo6ogY&sid=8bb8b79f1b956c75&type=tcp&headerType=none#%F0%9F%87%AA%F0%9F%87%AA%20%E7%88%B1%E6%B2%99%E5%B0%BC%E4%BA%9A_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
vless://ba93203b-4f07-4bd1-a170-6f19d93665bf@212.2.36.103:443?security=reality&type=tcp&packetEncoding=xudp&sni=aa4de5t.se-p1.hopnode.icu&fp=chrome&flow=xtls-rprx-vision&sid=227f99523234d6c5&pbk=bCmM5vFTSM0HqujNeaoxOqOJu3taLdV3pQ94evfSYGU&encryption=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
vless://55bd4521-3f45-4749-9855-6f37d0140984@196.196.149.4:443?security=reality&type=grpc&mode=gun&serviceName=fbff9296e4c2&packetEncoding=xudp&sni=ec5a2bg.es2.hopnode.icu&fp=firefox&sid=5bdc33e6167b1475&pbk=1NW9DQLSRIp0w5yRRxl6MIBwfG9N_qFC_wmOeLxZRy8#%F0%9F%87%AB%F0%9F%87%B7%20%E6%B3%95%E5%9B%BD_01
vless://e5d459ef-25e2-41dd-a831-99952c9f5805@a3196936.de36.h1clayd.shop:443?security=reality&type=tcp&packetEncoding=xudp&sni=a3196936.de36.h1clayd.shop&fp=firefox&sid=648577679a36897d&pbk=xHVXc6expS0bsOsNYMin0j4ekHlc0q5OgDomyfS8_3o#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@89.150.40.253:443?security=reality&type=grpc&mode=gun&serviceName=7b9452553f64&packetEncoding=xudp&sni=c2a3fcg.de27.hopnode.icu&fp=firefox&sid=54a479e84023e8c0&pbk=l9xUk5kMSafuW-cA6mn1lGqS4cgIL58RP-zv90C3j1s#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
vless://c1e03378-a52a-0002-898a-1edd57c26ed5@94.185.83.38:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=brointelengence.com&fp=chrome&pbk=6VMgXXhZdJCiOG05EyK_zTHh00kpFGrZJeZIEPgqhjY&sid=1c3e8241a8743df9&type=tcp&headerType=none&host=brointelengence.com#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
vless://2d0e52a0-2600-46a2-9b98-14ac868ce341@196.196.148.227:443?encryption=none&security=reality&sni=6d0d3ct.se5.h1clayd.shop&pbk=N9wHuvC1zMMFD704if4BR6IkKfSXDSraM4QvDs6Dk2k&sid=5d790b096b251cd7&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_03
vmess://eyJ2IjoiMiIsInBzIjoi8J+HrfCfh7Ag6aaZ5rivXzAxIiwiYWRkIjoiMDowOjA6MDowOmZmZmY6OGQwYjo5NTYxIiwicG9ydCI6IjY2NiIsImlkIjoicm9vdGZhY2UiLCJhaWQiOiIwIiwic2N5IjoiYXV0byIsIm5ldCI6IndzIiwidHlwZSI6IiIsInRscyI6IiIsInBhdGgiOiIvdGdAcm9vdGZhY2UifQ==
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

