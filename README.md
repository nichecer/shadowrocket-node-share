# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-09 20:05:10
- 节点数量：27
- 最低 TCP 延迟：210 ms（荷兰）
- 国家/地区：EE、LT、德国、意大利、新加坡、法国、波兰、瑞典、美国、芬兰、荷兰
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
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 210 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 220 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 223 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 223 ms |
| 🇫🇮 芬兰_01 | 芬兰 | VLESS | 233 ms |
| 🇩🇪 德国_01 | 德国 | SS | 234 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 236 ms |
| 🇩🇪 德国_03 | 德国 | SS | 237 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 239 ms |
| 🇸🇪 瑞典_03 | 瑞典 | VLESS | 239 ms |
| 🇩🇪 德国_04 | 德国 | VLESS | 240 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 258 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 259 ms |
| 🇪🇪 爱沙尼亚_01 | EE | VLESS | 262 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 264 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 271 ms |
| 🇸🇪 瑞典_02 | 瑞典 | VLESS | 282 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 283 ms |
| 🇫🇷 法国_01 | 法国 | VLESS | 284 ms |
| 🇩🇪 德国_02 | 德国 | VLESS | 289 ms |
| 🇱🇹 立陶宛_01 | LT | VLESS | 293 ms |
| 🇵🇱 波兰_01 | 波兰 | VLESS | 309 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 316 ms |
| 🇺🇸 美国_01 | 美国 | VLESS | 345 ms |
| 🇸🇬 新加坡_01 | 新加坡 | VLESS | 350 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@13.141.51.162:443?encryption=none&security=reality&sni=55661dt.nl9.hopnode.icu&fp=firefox&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY&sid=e1fe01eaac657173&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@13.141.36.136:443?encryption=none&security=reality&sni=fc82dfx.nl8.h1clayd.click&fp=ios&pbk=dtO7khFLUkpFDQOtNzo4Th4hJKLoPSY2VtD_9k4Hgiw&sid=7b2b1a14a6e0630d&type=xhttp&path=%2F0616f2d729aa&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
vless://f8d52ece-fad4-478d-875d-df6eed3befa7@r9.pythonmakemigreat.wiki:8443?security=reality&type=xhttp&path=%2F&packetEncoding=xudp&sni=stream.study.golangwikito.cfd&fp=safari&pbk=QrNs0ew7snHqLfpVXS9RAhlRzgAzzGZK9fXmDcx9xHI&mode=packet-up&extra=%7B%22xPaddingBytes%22%3A%22100-500%22%2C%22xmux%22%3A%7B%22maxConnections%22%3A%223%22%7D%7D#%F0%9F%87%AB%F0%9F%87%AE%20%E8%8A%AC%E5%85%B0_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.216:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://ba93203b-4f07-4bd1-a170-6f19d93665bf@212.2.36.103:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=aa4de5t.se-p1.hopnode.icu&fp=chrome&pbk=bCmM5vFTSM0HqujNeaoxOqOJu3taLdV3pQ94evfSYGU&sid=227f99523234d6c5&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.88:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
vless://2d0e52a0-2600-46a2-9b98-14ac868ce341@196.196.148.227:443?&security=reality&pbk=N9wHuvC1zMMFD704if4BR6IkKfSXDSraM4QvDs6Dk2k&sid=5d790b096b251cd7&fp=firefox&sni=6d0d3ct.se5.h1clayd.shop&type=tcp&headerType=none&host=6d0d3ct.se5.h1clayd.shop&path=%2F#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_03
vless://679ffa40-510c-4800-b5fc-1141afa08a25@de.tlsov.pro:443?security=reality&type=tcp&packetEncoding=xudp&sni=teamviewer.com&fp=chrome&flow=xtls-rprx-vision&sid=1000&pbk=K42aHYxM9Lt1Tl4vF-OniHV5pNju-wnB_opA-hVihgs&encryption=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@13.141.36.164:443?encryption=none&security=reality&sni=ea3933t.fi1.h1clayd.click&fp=firefox&pbk=WAUjpahuVwoBV0yxsKiEUQZC5lm5IGAm7DwRMAo6ogY&sid=8bb8b79f1b956c75&type=tcp&headerType=none&host=ea3933t.fi1.h1clayd.click#%F0%9F%87%AA%F0%9F%87%AA%20%E7%88%B1%E6%B2%99%E5%B0%BC%E4%BA%9A_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
vless://c1e03378-a52a-0002-898a-1edd57c26ed5@94.185.83.38:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=brointelengence.com&fp=chrome&pbk=6VMgXXhZdJCiOG05EyK_zTHh00kpFGrZJeZIEPgqhjY&sid=1c3e8241a8743df9&type=tcp&headerType=none&host=brointelengence.com#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
vless://55bd4521-3f45-4749-9855-6f37d0140984@199.19.77.70:443?&security=reality&flow=xtls-rprx-vision&pbk=DvIWL_JHH5bv-kBzbR9S6J64hzTmYDg78FsxklNqJlQ&sid=495b02e4ce9bacd3&fp=firefox&packet-encoding=xudp&sni=da1c91t.es2.hopnode.icu&type=tcp&headerType=none&host=da1c91t.es2.hopnode.icu&path=%2F#%F0%9F%87%AB%F0%9F%87%B7%20%E6%B3%95%E5%9B%BD_01
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@89.150.40.253:443?encryption=none&security=reality&sni=c2a3fcg.de27.hopnode.icu&fp=firefox&pbk=l9xUk5kMSafuW-cA6mn1lGqS4cgIL58RP-zv90C3j1s&sid=54a479e84023e8c0&spx=%2F&type=grpc&authority=&serviceName=7b9452553f64&mode=gun#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@45.15.179.54:443?encryption=none&security=reality&sni=bdc5a0t.lt4.h1clayd.click&fp=chrome&pbk=I-cI3okOx4SiWx96IJOm9T0EZV-MX_7NwZ4DeKS1WDo&sid=0b7a02ad3ef5b4e3&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%B9%20%E7%AB%8B%E9%99%B6%E5%AE%9B_01
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@45.92.143.22:443?encryption=none&security=reality&sni=95e489t.pl17.hopnode.icu&fp=chrome&pbk=tLuVW5LqFhQhjS23o7qxFzBABF_wqm_IOz_G9oKcoz4&sid=1463e3da6fb051f8&type=tcp&headerType=none&host=95e489t.pl17.hopnode.icu#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_01
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@196.196.148.85:443?encryption=none&security=reality&sni=5d0319t.nl7.h1clayd.click&fp=firefox&pbk=l-GzBDuNuhnjxoRlZqKvT7jAt_sbVAxhGFsAttO5kXs&sid=361d0dd59c70516f&type=tcp&headerType=none&host=5d0319t.nl7.h1clayd.click&path=%2F#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@153.56.230.6:443?encryption=none&security=reality&sni=0592efg.us8.h1clayd.click&fp=edge&pbk=cO3wYHISTeorXcM8ffaDCDdqZ-olBQL-GyZqb-W7rTk&sid=bd8f712209a9c283&type=grpc&authority=&serviceName=99f2107b03f8&mode=gun#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
vless://67952583-8572-42e1-943d-0602794f885b@103.106.229.177:21004?encryption=none&security=reality&sni=www.cloudflare.com&fp=firefox&pbk=IRaSB0ImgMO7fsrIbh9i3Pz-bgo5F1jKeC51Fpfs9AA&sid=4e0418d648f86141&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AC%20%E6%96%B0%E5%8A%A0%E5%9D%A1_01
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

