# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-05 08:05:12
- 节点数量：34
- 最低 TCP 延迟：34 ms（香港）
- 国家/地区：LT、印度、德国、意大利、波兰、瑞典、美国、荷兰、西班牙、香港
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
| 🇭🇰 香港_02 | 香港 | VLESS | 34 ms |
| 🇭🇰 香港_03 | 香港 | VMESS | 36 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 157 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 186 ms |
| 🇺🇸 美国_01 | 美国 | VMESS | 198 ms |
| 🇵🇱 波兰_01 | 波兰 | VLESS | 207 ms |
| 🇩🇪 德国_01 | 德国 | SS | 225 ms |
| 🇩🇪 德国_02 | 德国 | SS | 225 ms |
| 🇳🇱 荷兰_06 | 荷兰 | VLESS | 227 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 235 ms |
| 🇱🇹 立陶宛_01 | LT | VLESS | 239 ms |
| 🇮🇳 印度_01 | 印度 | VLESS | 240 ms |
| 🇩🇪 德国_05 | 德国 | VLESS | 241 ms |
| 🇭🇰 香港_04 | 香港 | VLESS | 244 ms |
| 🇸🇪 瑞典_02 | 瑞典 | VLESS | 246 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 246 ms |
| 🇪🇸 西班牙_02 | 西班牙 | VLESS | 247 ms |
| 🇳🇱 荷兰_07 | 荷兰 | VLESS | 248 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 248 ms |
| 🇩🇪 德国_04 | 德国 | VLESS | 249 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 254 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 254 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 256 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 257 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 257 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://8b17beac-b143-447d-aa68-14cbb121a602@8.217.1.203:8443?&security=reality&flow=xtls-rprx-vision&pbk=74P0QFvaK6B13rHsxR_t0lqRlg4YLuORD4VaHr5Jd38&sid=0bf55f64&fp=chrome&sni=www.apple.com&type=tcp&headerType=none&host=www.apple.com&path=%2F#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_02
vmess://eyJ2IjoiMiIsInBzIjoi8J+HrfCfh7Ag6aaZ5rivXzAzIiwiYWRkIjoiNDcuMjQ0LjEyMC4xOTciLCJwb3J0IjoiMjMwMjYiLCJ0eXBlIjoibm9uZSIsImlkIjoiYjlkZTFiYzktYmFhNy00MWFjLTg2ZjctY2NkNTk2OTVjYjIxIiwiYWlkIjoiMCIsIm5ldCI6IndzIiwicGF0aCI6Ii9hcmtpIiwiaG9zdCI6IjQ3LjI0NC4xMjAuMTk3IiwidGxzIjoiIn0=
vless://ed809ef1-338d-4355-b9e8-2de0e522202f@render.com:2095?security=none&type=httpupgrade&path=%2F&host=xn--alspeedtest.net.onlinewebsite24.ir&packetEncoding=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
vless://86420b69-84f9-4726-ab17-fb0a7bc05d8f@31.58.191.93:443?encryption=none&security=reality&sni=n4.fernstatic.com&pbk=0MSoevDfxrS1SB5IVdzFT2sMmicWY3Q1FjgZWbqsvXo&sid=3b1a6acf74e481e7&type=xhttp&path=%2F#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vmess://eyJ2IjoiMiIsInBzIjoi8J+HuvCfh7gg576O5Zu9XzAxIiwiYWRkIjoiMTcyLjI0NS4xMDYuMjM2IiwicG9ydCI6IjIzNTY3IiwiaWQiOiI5NGI4MDRmYS1mN2YwLTQxMDUtOTU0NC1lYzY2N2M4NzZiZWUiLCJhaWQiOiIwIiwic2N5IjoiYXV0byIsIm5ldCI6InRjcCIsInR5cGUiOiJodHRwIiwidGxzIjoiIiwicGF0aCI6Ii94IiwiaG9zdCI6ImRvd24tY2RuLmRpbmd0YWxrLmNvbSJ9
vless://f89f6a45-0ef5-463e-b0ce-10ceb7ba6044@153.56.231.249:443?security=reality&type=grpc&mode=gun&serviceName=9de69a52a650&packetEncoding=xudp&sni=b1fca7g.pl11.hopnode.icu&fp=firefox&sid=761e084bfa7e0c78&pbk=IbrCHP5QoxtZUsiQ52wbZ2HRJqDLD5WErUHSFzCNWAQ&encryption=none#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.216:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.171.1:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
vless://ca416814-a49f-4994-8558-b0475df6b217@94.103.2.48:443?security=reality&type=grpc&mode=gun&serviceName=grpc&packetEncoding=xudp&sni=www.nespresso.com&fp=chrome&sid=8f6b499e&pbk=WScRDlKWcs7NSnn1ljMxB-eN4fcMhpc_Zgb_J3XmzDU&encryption=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@13.141.36.121:443?encryption=none&security=reality&sni=bdc5a0t.lt1.h1clayd.click&fp=chrome&pbk=I-cI3okOx4SiWx96IJOm9T0EZV-MX_7NwZ4DeKS1WDo&sid=0b7a02ad3ef5b4e3&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%B9%20%E7%AB%8B%E9%99%B6%E5%AE%9B_01
vless://d6f86ea2-e932-1b61-aa54-e5203d42c173@168.113.143.80:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=charts.larchstatic.com&fp=firefox&pbk=pI3tt1STrFmME-DWvLyRNkv1cOMvhjvZivgUUVb0uHw&sid=165001f96060b6bd&spx=%2Fv%2F7zpcwottodxve&type=tcp&headerType=none#%F0%9F%87%AE%F0%9F%87%B3%20%E5%8D%B0%E5%BA%A6_01
vless://c8c991f5-78b3-4224-918c-3b973fc1b42a@aisplay.ais.co.th:80?encryption=none&security=none&sni=d18hybc8il36ui.cloudfront.net&type=ws&path=%2Fzaya#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_05
vless://d6f86ea2-e932-1b5b-aa54-e5203d42c173@168.113.141.103:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=charts.larchstatic.com&fp=safari&pbk=pI3tt1STrFmME-DWvLyRNkv1cOMvhjvZivgUUVb0uHw&sid=165001f96060b6bd&spx=%2Fv%2F7zpcwottodxve&type=tcp&headerType=none#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_04
vless://2d0e52a0-2600-46a2-9b98-14ac868ce341@196.196.148.227:443?encryption=none&security=reality&sni=6d0d3ct.se5.h1clayd.shop&fp=firefox&pbk=N9wHuvC1zMMFD704if4BR6IkKfSXDSraM4QvDs6Dk2k&sid=5d790b096b251cd7&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@196.242.3.9:443?encryption=none&fp=chrome&headerType=none&pbk=9XQoqN7-WFqEQyy7qCfnduEISTbInIc3O-JOCB7PM2w&security=reality&sid=81aa48dc17a132ee&sni=c12d96t.es7.h1clayd.click&type=tcp#%F0%9F%87%AA%F0%9F%87%B8%20%E8%A5%BF%E7%8F%AD%E7%89%99_02
vless://3af3f8f0-569f-4dd3-be99-2ef4bfe7867c@185.134.203.106:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=api.vk.me&fp=chrome&pbk=fNfokzklCF4l_c8k8PciOCjm5ecNoF_sNLjEtaO-xzI&sid=db04ce8bdb8900f1&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_07
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
vless://4201786b-d99b-4147-a5f0-20d47acddb81@196.196.149.18:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=4935e4t.de25.h1clayd.click&fp=chrome&pbk=MzgB17ZFbKqs8pbC3EscTzHid_ENc-k_Cp6nXl-2knw&sid=6976d670818644cc&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
vless://30371d35-af2a-4ed4-a7c7-d45a03a37a4d@72.57.78.170:443?security=reality&type=xhttp&path=%2F_next%2Fstatic%2Fchunks%2Ffca6e13b84a56e74-47a74c7d.js&host=www.samsung.com&packetEncoding=none&sni=www.samsung.com&fp=firefox&sid=fced7dc1d1f38b1e&pbk=AzPKg6bNSyxN9wWNYPbYKtxbh6z4OxyryhNoa_U-u2Y&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

