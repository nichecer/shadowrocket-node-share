# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-08 08:05:09
- 节点数量：37
- 最低 TCP 延迟：187 ms（法国）
- 国家/地区：LT、LV、以色列、俄罗斯、土耳其、德国、意大利、法国、波兰、泰国、瑞典、瑞士、美国、英国、荷兰、西班牙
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
| 🇫🇷 法国_01 | 法国 | VLESS | 187 ms |
| 🇩🇪 德国_04 | 德国 | VLESS | 193 ms |
| 🇹🇭 泰国_01 | 泰国 | VLESS | 196 ms |
| 🇹🇷 土耳其_01 | 土耳其 | VLESS | 200 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 200 ms |
| 🇬🇧 英国_01 | 英国 | SS | 202 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 205 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 215 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 215 ms |
| 🇵🇱 波兰_02 | 波兰 | VLESS | 219 ms |
| 🇩🇪 德国_03 | 德国 | VLESS | 220 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 222 ms |
| 🇩🇪 德国_01 | 德国 | SS | 224 ms |
| 🇩🇪 德国_06 | 德国 | SS | 227 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 232 ms |
| 🇫🇷 法国_02 | 法国 | VLESS | 235 ms |
| 🇩🇪 德国_05 | 德国 | SS | 235 ms |
| 🇳🇱 荷兰_04 | 荷兰 | VLESS | 240 ms |
| 🇨🇭 瑞士_01 | 瑞士 | VLESS | 243 ms |
| 🇵🇱 波兰_01 | 波兰 | VLESS | 251 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 254 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 257 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 258 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 259 ms |
| 🇪🇸 西班牙_01 | 西班牙 | VLESS | 260 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://400a9bd2-6399-46c6-9f53-8cb8ffb2ba81@78.17.208.185:8444?security=reality&type=grpc&mode=gun&serviceName=grpc&packetEncoding=xudp&sni=78-17-208-185.sslip.io&fp=firefox&sid=3db7a121449d89da&pbk=ptE6ekYzSwe-1I300pZFUKuDyHHuoj6Cn6DgjnHSb0o#%F0%9F%87%AB%F0%9F%87%B7%20%E6%B3%95%E5%9B%BD_01
vless://4d8c4a3b-eb7a-47ee-b0a6-18597bca5c11@212.17.225.65:443?security=reality&type=tcp&packetEncoding=none&sni=ger10.starmy.store&fp=firefox&flow=xtls-rprx-vision&sid=7a0120ca0e48b68d&pbk=KASPzF7HJ8RvVh__wZLlxOTjBAe0hht2T1Tof-Ib3Bw#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
vless://c8c991f5-78b3-4224-918c-3b973fc1b42a@aisplay.ais.co.th:80?encryption=none&security=none&sni=d18hybc8il36ui.cloudfront.net&type=ws&path=%2Fzaya#%F0%9F%87%B9%F0%9F%87%AD%20%E6%B3%B0%E5%9B%BD_01
vless://b56a7590-d6fc-461f-8bbf-bbaa02e33747@tajomk.co.uk:2083?encryption=none&flow=xtls-rprx-vision&security=reality&sni=tajomk.co.uk&fp=chrome&pbk=5vA8j4TqM3oC_Y0ot3ZM5ZtvGAm2y6xWKtwgFi7fhXU&sid=8f1672adae6b9a11&type=tcp&headerType=none#%F0%9F%87%B9%F0%9F%87%B7%20%E5%9C%9F%E8%80%B3%E5%85%B6_01
vless://ad295072-0049-4981-a9aa-6314c43e87e5@n4.fernstatic.com:443?encryption=none&security=reality&sni=n4.fernstatic.com&pbk=0MSoevDfxrS1SB5IVdzFT2sMmicWY3Q1FjgZWbqsvXo&sid=3b1a6acf74e481e7&type=xhttp&path=%2F#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNToyUlh0bmNSbXhPQ1BuTkp2cjlFMktv@89.125.151.127:443#%F0%9F%87%AC%F0%9F%87%A7%20%E8%8B%B1%E5%9B%BD_01
vless://IMBAVPN_ebe820b6_1_1@155.212.190.83:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=amd.com&fp=chrome&pbk=bdfd_LB5pYNEg8uYGOikTbAiGnRcvdla0EG5jr99gR0&sid=02&spx=%2FTRwCijNnVTcT8OH&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
vless://f89f6a45-0ef5-463e-b0ce-10ceb7ba6044@153.56.231.249:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=3dbd67t.pl11.hopnode.icu&fp=firefox&pbk=wwVrEZWBjd1HI6jMSvDa2yjJY73ri56UaPFMRZMw6nc&sid=9f1abc4b96082001&type=tcp&headerType=none#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_02
vless://400a9bd2-6399-46c6-9f53-8cb8ffb2ba81@31.59.169.173:443?security=reality&type=grpc&mode=gun&serviceName=grpc&packetEncoding=xudp&sni=31-59-169-173.sslip.io&fp=chrome&sid=f3893dce87b95694&pbk=QVq6xjHAVdgdRojPFArpW13c1wnAm_GevlFzZPXCuz8&encryption=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0@47.254.148.169:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.171.1:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
vless://c53ea5e9-ed8b-4990-805d-7f1d6451426c@durov.sky-vault.top:8443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=durov.sky-vault.top&fp=chrome&pbk=fSVfR9NB-6J6smrZlavi0GWd8JfDh0aXuEkKbtuFzUI&sid=3cbc3d737fb9c4af&type=tcp&headerType=none#%F0%9F%87%AB%F0%9F%87%B7%20%E6%B3%95%E5%9B%BD_02
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.183.65:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_05
vless://11fbe374-35e9-45f7-8402-01a7b6842768@185.134.203.106:443?&security=reality&flow=xtls-rprx-vision&pbk=fNfokzklCF4l_c8k8PciOCjm5ecNoF_sNLjEtaO-xzI&sid=db04ce8bdb8900f1&fp=firefox&sni=1.3.3.7&type=tcp&headerType=none&host=1.3.3.7&path=%2F#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_04
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@db66aft.ch1.h1clayd.click:443?encryption=none&security=reality&sni=db66aft.ch1.h1clayd.click&fp=firefox&pbk=a2q7VwSkDG3F08gwMePswHnrmklQmTRx37KPIg4H2FY&sid=8e80a263986b5eac&type=tcp&headerType=none&host=db66aft.ch1.h1clayd.click#%F0%9F%87%A8%F0%9F%87%AD%20%E7%91%9E%E5%A3%AB_01
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@95e489t.pl17.hopnode.icu:443?encryption=none&security=reality&sni=95e489t.pl17.hopnode.icu&fp=firefox&pbk=tLuVW5LqFhQhjS23o7qxFzBABF_wqm_IOz_G9oKcoz4&sid=1463e3da6fb051f8&type=tcp&headerType=none#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@196.242.3.9:443?encryption=none&fp=chrome&headerType=none&path=%2F&pbk=9XQoqN7-WFqEQyy7qCfnduEISTbInIc3O-JOCB7PM2w&security=reality&sid=81aa48dc17a132ee&sni=c12d96t.es7.h1clayd.click&type=tcp#%F0%9F%87%AA%F0%9F%87%B8%20%E8%A5%BF%E7%8F%AD%E7%89%99_01
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

