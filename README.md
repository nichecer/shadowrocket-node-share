# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-06 08:05:12
- 节点数量：34
- 最低 TCP 延迟：37 ms（香港）
- 国家/地区：LT、LY、以色列、奥地利、德国、意大利、波兰、泰国、瑞典、瑞士、美国、荷兰、西班牙、香港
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
| 🇭🇰 香港_01 | 香港 | VMESS | 37 ms |
| 🇹🇭 泰国_01 | 泰国 | VLESS | 39 ms |
| 🇦🇹 奥地利_01 | 奥地利 | VLESS | 167 ms |
| 🇺🇸 美国_01 | 美国 | VMESS | 184 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 195 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 209 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 214 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 216 ms |
| 🇺🇸 美国_02 | 美国 | VLESS | 216 ms |
| 🇱🇾 利比亚_01 | LY | VLESS | 217 ms |
| 🇩🇪 德国_03 | 德国 | SS | 227 ms |
| 🇩🇪 德国_05 | 德国 | SS | 228 ms |
| 🇨🇭 瑞士_01 | 瑞士 | VLESS | 232 ms |
| 🇵🇱 波兰_01 | 波兰 | VLESS | 232 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 234 ms |
| 🇩🇪 德国_07 | 德国 | VLESS | 242 ms |
| 🇪🇸 西班牙_01 | 西班牙 | VLESS | 249 ms |
| 🇩🇪 德国_06 | 德国 | VLESS | 249 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 252 ms |
| 🇱🇹 立陶宛_01 | LT | VLESS | 254 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 254 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 257 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 257 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 257 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 259 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vmess://eyJ2IjoiMiIsInBzIjoi8J+HrfCfh7Ag6aaZ5rivXzAxIiwiYWRkIjoiNDcuMjQ0LjEyMC4xOTciLCJwb3J0IjoyMzAyNiwiYWlkIjowLCJzY3kiOiJhdXRvIiwibmV0Ijoid3MiLCJ0eXBlIjoibm9uZSIsInRscyI6IiIsImlkIjoiYjlkZTFiYzktYmFhNy00MWFjLTg2ZjctY2NkNTk2OTVjYjIxIiwic2tpcC1jZXJ0LXZlcmlmeSI6dHJ1ZSwiaG9zdCI6IjQ3LjI0NC4xMjAuMTk3IiwicGF0aCI6Ii9hcmtpIn0=
vless://c8c991f5-78b3-4224-918c-3b973fc1b42a@aisplay.ais.co.th:80?security=none&type=ws&path=%2Fzaya&host=d18hybc8il36ui.cloudfront.net&packetEncoding=xudp#%F0%9F%87%B9%F0%9F%87%AD%20%E6%B3%B0%E5%9B%BD_01
vless://400a220c-4092-4a6c-96e5-55d63d88eb67@13.143.137.15:31010?security=reality&type=raw&packetEncoding=xudp&sni=a7e9803d2255.j.cloudfront.hls.ttvnw.net&fp=firefox&flow=xtls-rprx-vision&sid=2fb1f0c5f355bb10&pbk=KawfTtg-gA1i0gYyhnYOJqJ2a2ccAdWg-UajwqdMv0E#%F0%9F%87%A6%F0%9F%87%B9%20%E5%A5%A5%E5%9C%B0%E5%88%A9_01
vmess://eyJ2IjoiMiIsInBzIjoi8J+HuvCfh7gg576O5Zu9XzAxIiwiYWRkIjoiMTcyLjI0NS4xMDYuMjM2IiwicG9ydCI6IjUyMDgwIiwiaWQiOiIwNjliNTkwZC04OTViLTQ3MDctYmY3MS03YzIwNGMzZjZlNzciLCJhaWQiOiIwIiwic2N5IjoiYXV0byIsIm5ldCI6InRjcCIsInR5cGUiOiJodHRwIiwidGxzIjoiIiwicGF0aCI6Ii94IiwiaG9zdCI6ImRvd24tY2RuLmRpbmd0YWxrLmNvbSJ9
vless://86420b69-84f9-4726-ab17-fb0a7bc05d8f@31.58.191.93:443?encryption=none&security=reality&sni=n4.fernstatic.com&pbk=0MSoevDfxrS1SB5IVdzFT2sMmicWY3Q1FjgZWbqsvXo&sid=3b1a6acf74e481e7&type=xhttp&path=%2F&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@13.141.36.136:443?security=reality&type=xhttp&path=%2F0616f2d729aa&packetEncoding=xudp&sni=fc82dfx.nl8.h1clayd.click&fp=ios&sid=7b2b1a14a6e0630d&pbk=dtO7khFLUkpFDQOtNzo4Th4hJKLoPSY2VtD_9k4Hgiw&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
vless://4d8c4a3b-eb7a-47ee-b0a6-18597bca5c11@ger10.starmy.store:443?security=reality&type=tcp&packetEncoding=xudp&sni=ger10.starmy.store&fp=chrome&flow=xtls-rprx-vision&sid=7a0120ca0e48b68d&pbk=KASPzF7HJ8RvVh__wZLlxOTjBAe0hht2T1Tof-Ib3Bw&encryption=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://3fca127d-f515-4afe-8742-32478fc784e4@104.224.47.81:443?security=reality&type=tcp&packetEncoding=xudp&sni=crops-video.download&fp=firefox&flow=xtls-rprx-vision&pbk=SbVKOEMjK0sIlbwg4akyBg5mL5KZwwB-ed4eEE7YnRc#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_02
vless://53a44f0c-a480-4042-802c-92e796ed77c9@196.196.149.13:25661?security=reality&type=tcp&packetEncoding=xudp&sni=drive-spain.peregrine-sub.net&fp=chrome&flow=xtls-rprx-vision&sid=515609a16c7e755d&pbk=6KMo18LYdywJS5XccfIC2cRHxPrJ51MIMOHpqa5MRT4&encryption=none#%F0%9F%87%B1%F0%9F%87%BE%20%E5%88%A9%E6%AF%94%E4%BA%9A_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.143.169:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.216:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_05
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@db66aft.ch1.h1clayd.click:443?security=reality&type=tcp&packetEncoding=none&sni=db66aft.ch1.h1clayd.click&fp=firefox&sid=8e80a263986b5eac&pbk=a2q7VwSkDG3F08gwMePswHnrmklQmTRx37KPIg4H2FY#%F0%9F%87%A8%F0%9F%87%AD%20%E7%91%9E%E5%A3%AB_01
vless://3f726ef3-1385-4715-9ca8-f3513c687240@89.40.1.66:443?security=reality&type=grpc&mode=gun&serviceName=c93d46252fef&packetEncoding=xudp&sni=4f008dg.pl9.nodegate.club&fp=firefox&sid=5a315c38f545398e&pbk=k-gJmF2YZMvHT0BEhPwFwfggKar4SVwmven3j6PthEo#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
vless://3f053e97-3329-459c-bf20-d8c74ca7d03a@95.81.123.150:8443?encryption=none&security=reality&sni=make-academy.ru&fp=firefox&pbk=oRgfT_i7AzI-jnMtdxD1rUTQPTYZYQT2azgGN4xyMWs&sid=11fabcaec9235f38&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_07
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@196.242.3.9:443?encryption=none&security=reality&sni=c12d96t.es7.h1clayd.click&fp=chrome&pbk=9XQoqN7-WFqEQyy7qCfnduEISTbInIc3O-JOCB7PM2w&sid=81aa48dc17a132ee&type=tcp&headerType=none&host=c12d96t.es7.h1clayd.click#%F0%9F%87%AA%F0%9F%87%B8%20%E8%A5%BF%E7%8F%AD%E7%89%99_01
vless://4201786b-d99b-4147-a5f0-20d47acddb81@196.196.149.18:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=4935e4t.de25.h1clayd.click&fp=chrome&pbk=MzgB17ZFbKqs8pbC3EscTzHid_ENc-k_Cp6nXl-2knw&sid=6976d670818644cc&type=tcp&headerType=none&host=4935e4t.de25.h1clayd.click#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@89.40.0.183:443?&security=reality&pbk=I-cI3okOx4SiWx96IJOm9T0EZV-MX_7NwZ4DeKS1WDo&sid=0b7a02ad3ef5b4e3&fp=firefox&sni=bdc5a0t.lt3.h1clayd.click&type=tcp&headerType=none&host=bdc5a0t.lt3.h1clayd.click&path=%2F#%F0%9F%87%B1%F0%9F%87%B9%20%E7%AB%8B%E9%99%B6%E5%AE%9B_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
vless://792adb6f-cf3d-0001-92a7-018295ec24e6@94.228.222.89:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=key-master-saver.com&fp=chrome&pbk=6VMgXXhZdJCiOG05EyK_zTHh00kpFGrZJeZIEPgqhjY&sid=1c3e8241a8743df9&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

