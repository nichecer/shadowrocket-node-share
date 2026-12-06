# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-06 20:05:12
- 节点数量：32
- 最低 TCP 延迟：37 ms（香港）
- 国家/地区：LT、LY、以色列、俄罗斯、德国、意大利、波兰、瑞典、瑞士、美国、英国、荷兰、西班牙、香港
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
| 🇭🇰 香港_01 | 香港 | VLESS | 37 ms |
| 🇳🇱 荷兰_04 | 荷兰 | SS | 214 ms |
| 🇨🇭 瑞士_01 | 瑞士 | VLESS | 216 ms |
| 🇪🇸 西班牙_01 | 西班牙 | VLESS | 219 ms |
| 🇬🇧 英国_01 | 英国 | VLESS | 221 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 227 ms |
| 🇱🇾 利比亚_01 | LY | VLESS | 228 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 229 ms |
| 🇵🇱 波兰_01 | 波兰 | VLESS | 231 ms |
| 🇩🇪 德国_04 | 德国 | SS | 234 ms |
| 🇩🇪 德国_05 | 德国 | SS | 240 ms |
| 🇱🇹 立陶宛_01 | LT | VLESS | 241 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 252 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 257 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 259 ms |
| 🇮🇱 以色列_01 | 以色列 | VLESS | 274 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 274 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 284 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 290 ms |
| 🇺🇸 美国_01 | 美国 | VLESS | 362 ms |
| 🇩🇪 德国_03 | 德国 | SS | 418 ms |
| 🇷🇺 俄罗斯_01 | 俄罗斯 | VLESS | 449 ms |
| 🇩🇪 德国_02 | 德国 | SS | 1233 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 1279 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 1286 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://4fc9dc3d-0d57-49e7-9bc0-e323165241bf@8.210.92.38:443?&security=reality&flow=xtls-rprx-vision&pbk=vhu6gifBQ8-hRzW1gqKFkEXDlQbf6Ex8kKj1FcxhmzA&sid=d78318845237d9a9&fp=chrome&sni=www.ebay.com&type=tcp&headerType=none&host=www.ebay.com&path=%2F#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_01
ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpoNER2WTVBSnFvcG56b3A0ZFN1eWFlZ3lHcU9LTmtOeg==@213.176.16.147:1080#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_04
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@db66aft.ch1.h1clayd.click:443?encryption=none&security=reality&sni=db66aft.ch1.h1clayd.click&fp=firefox&pbk=a2q7VwSkDG3F08gwMePswHnrmklQmTRx37KPIg4H2FY&sid=8e80a263986b5eac&type=tcp&headerType=none&host=db66aft.ch1.h1clayd.click#%F0%9F%87%A8%F0%9F%87%AD%20%E7%91%9E%E5%A3%AB_01
vless://400a220c-4092-4a6c-96e5-55d63d88eb67@13.143.137.15:31001?&security=reality&flow=xtls-rprx-vision&pbk=2gPjlDKHzQ8r5bfg_m7ekyEOfyh16WxD21-1GZYISXc&sid=5bc6cbb663c9561d&fp=firefox&sni=a7e9803d2255.j.cloudfront.hls.ttvnw.net&type=tcp&headerType=none&host=a7e9803d2255.j.cloudfront.hls.ttvnw.net&path=%2F#%F0%9F%87%AA%F0%9F%87%B8%20%E8%A5%BF%E7%8F%AD%E7%89%99_01
vless://bb91dcce-035d-4759-b2d5-bd5bd63a283c@178.107.54.36:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=api.guidalence.org&pbk=oL6Lhe9gy1kVs8l62niPjY68Fhn2K5fL-hF3v5FdIEQ&sid=be15ef12ff45&type=tcp&headerType=none#%F0%9F%87%AC%F0%9F%87%A7%20%E8%8B%B1%E5%9B%BD_01
vless://86420b69-84f9-4726-ab17-fb0a7bc05d8f@31.58.191.93:443?encryption=none&security=reality&sni=n4.fernstatic.com&pbk=0MSoevDfxrS1SB5IVdzFT2sMmicWY3Q1FjgZWbqsvXo&sid=3b1a6acf74e481e7&type=xhttp&path=%2F&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://53a44f0c-a480-4042-802c-92e796ed77c9@196.196.149.13:25661?encryption=none&flow=xtls-rprx-vision&security=reality&sni=drive-spain.peregrine-sub.net&fp=firefox&pbk=6KMo18LYdywJS5XccfIC2cRHxPrJ51MIMOHpqa5MRT4&sid=515609a16c7e755d&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%BE%20%E5%88%A9%E6%AF%94%E4%BA%9A_01
vless://4d8c4a3b-eb7a-47ee-b0a6-18597bca5c11@212.17.225.65:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=ger10.starmy.store&fp=firefox&pbk=KASPzF7HJ8RvVh__wZLlxOTjBAe0hht2T1Tof-Ib3Bw&sid=7a0120ca0e48b68d&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://f89f6a45-0ef5-463e-b0ce-10ceb7ba6044@153.56.231.249:443?encryption=none&security=reality&sni=b1fca7g.pl11.hopnode.icu&fp=chrome&pbk=IbrCHP5QoxtZUsiQ52wbZ2HRJqDLD5WErUHSFzCNWAQ&sid=761e084bfa7e0c78&type=grpc&authority=&serviceName=9de69a52a650&mode=gun#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0@47.254.143.169:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.88:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_05
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@13.141.36.121:443?encryption=none&security=reality&sni=bdc5a0t.lt1.h1clayd.click&fp=firefox&pbk=I-cI3okOx4SiWx96IJOm9T0EZV-MX_7NwZ4DeKS1WDo&sid=0b7a02ad3ef5b4e3&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%B9%20%E7%AB%8B%E9%99%B6%E5%AE%9B_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
vless://f89f6a45-0ef5-463e-b0ce-10ceb7ba6044@196.242.10.64:443?&security=reality&flow=xtls-rprx-vision&pbk=_PmAltJdmbTFK8AH3rdXjDki7uCLFhfQ3ZNdTY3lUjQ&sid=f29a40c384d08fe7&fp=firefox&sni=805c0et.il1.safetunn.shop&type=tcp&headerType=none&host=805c0et.il1.safetunn.shop&path=%2F#%F0%9F%87%AE%F0%9F%87%B1%20%E4%BB%A5%E8%89%B2%E5%88%97_01
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@196.196.148.85:443?encryption=none&security=reality&sni=5d0319t.nl7.h1clayd.click&fp=firefox&pbk=l-GzBDuNuhnjxoRlZqKvT7jAt_sbVAxhGFsAttO5kXs&sid=361d0dd59c70516f&type=tcp&headerType=none&host=5d0319t.nl7.h1clayd.click#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
vless://2d0e52a0-2600-46a2-9b98-14ac868ce341@196.196.148.227:443?encryption=none&security=reality&sni=6d0d3ct.se5.h1clayd.shop&fp=firefox&pbk=N9wHuvC1zMMFD704if4BR6IkKfSXDSraM4QvDs6Dk2k&sid=5d790b096b251cd7&type=tcp&headerType=none&host=6d0d3ct.se5.h1clayd.shop#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
vless://792adb6f-cf3d-0001-92a7-018295ec24e6@94.228.222.89:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=key-master-saver.com&fp=chrome&pbk=6VMgXXhZdJCiOG05EyK_zTHh00kpFGrZJeZIEPgqhjY&sid=1c3e8241a8743df9&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@153.56.230.6:443?encryption=none&security=reality&sni=0592efg.us8.h1clayd.click&fp=edge&pbk=cO3wYHISTeorXcM8ffaDCDdqZ-olBQL-GyZqb-W7rTk&sid=bd8f712209a9c283&type=grpc&authority=&serviceName=99f2107b03f8&mode=gun#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6aG9QOGZ0elB0VGRteGpIc01ybFVVZnR0TmtpMTRCeS80SWpPQmw4bUYwbz0=@89.127.4.161:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
vless://c9c0a897-3a9a-461d-9185-50654ed88180@93.77.191.33:8559?encryption=none&security=reality&sni=www.apache.org&fp=firefox&pbk=Y0d24istb1kLX3gdhwtC-glu0SAudEiV3A3DIHTXS1Q&sid=56744993&type=tcp&headerType=none#%F0%9F%87%B7%F0%9F%87%BA%20%E4%BF%84%E7%BD%97%E6%96%AF_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.216:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

