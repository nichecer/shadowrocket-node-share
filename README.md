# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-04 20:05:10
- 节点数量：24
- 最低 TCP 延迟：159 ms（美国）
- 国家/地区：德国、意大利、瑞典、美国、荷兰、西班牙、香港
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
| 🇺🇸 美国_01 | 美国 | VLESS | 159 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 210 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 229 ms |
| 🇪🇸 西班牙_01 | 西班牙 | VLESS | 234 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 248 ms |
| 🇳🇱 荷兰_05 | 荷兰 | VLESS | 248 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 254 ms |
| 🇩🇪 德国_01 | 德国 | SS | 256 ms |
| 🇮🇹 意大利_07 | 意大利 | VLESS | 263 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 267 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 269 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 271 ms |
| 🇩🇪 德国_02 | 德国 | SS | 273 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 280 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 282 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 282 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 294 ms |
| 🇩🇪 德国_03 | 德国 | VLESS | 300 ms |
| 🇸🇪 瑞典_02 | 瑞典 | VLESS | 303 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 331 ms |
| 🇺🇸 美国_02 | 美国 | VLESS | 353 ms |
| 🇪🇸 西班牙_02 | 西班牙 | VLESS | 383 ms |
| 🇭🇰 香港_01 | 香港 | VMESS | 1062 ms |
| 🇳🇱 荷兰_04 | 荷兰 | VLESS | 1317 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://b04e1509-b825-4846-b4b3-6cf5ddcbc7dd@47.88.32.228:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.multacom.com&fp=chrome&pbk=ElpVaaoycOQUIFphpkOXoGG0D-v4vRyYYRT4sS_S3TI&sid=71cb51c8561c952a&type=tcp&headerType=none#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
vless://86420b69-84f9-4726-ab17-fb0a7bc05d8f@31.58.191.93:443?encryption=none&security=reality&sni=n4.fernstatic.com&pbk=0MSoevDfxrS1SB5IVdzFT2sMmicWY3Q1FjgZWbqsvXo&sid=3b1a6acf74e481e7&type=xhttp&path=%2F#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://3af3f8f0-569f-4dd3-be99-2ef4bfe7867c@185.134.203.106:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=api.vk.me&fp=chrome&pbk=fNfokzklCF4l_c8k8PciOCjm5ecNoF_sNLjEtaO-xzI&sid=db04ce8bdb8900f1&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@196.242.3.9:443?encryption=none&security=reality&sni=c12d96t.es7.h1clayd.click&fp=chrome&pbk=9XQoqN7-WFqEQyy7qCfnduEISTbInIc3O-JOCB7PM2w&sid=81aa48dc17a132ee&type=tcp&headerType=none&host=c12d96t.es7.h1clayd.click&path=%2F#%F0%9F%87%AA%F0%9F%87%B8%20%E8%A5%BF%E7%8F%AD%E7%89%99_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
vless://fa68695f-0b9a-444b-9c7a-654cdc44203d@df1fa7t.fi6.hopnode.icu:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=df1fa7t.fi6.hopnode.icu&fp=firefox&pbk=ZekQDzATZuBXxxkszb01Z5Xy7Cmneyaf5e8LgWWmKi4&sid=371542a1abe2b9f7&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_05
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.143.169:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://d6f86ea2-e932-4ee8-aa54-e5203d42c173@217.60.57.76:8443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=glyphs.larchstatic.com&fp=chrome&pbk=17-fqcIIoH1zjdxdokN-V7uOGx4aHzggiApZKyLXqQM&sid=c41e35299956dfb4&type=tcp&headerType=none&host=glyphs.larchstatic.com&path=%2F#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.88:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
vless://2d0e52a0-2600-46a2-9b98-14ac868ce341@196.196.148.227:443?encryption=none&security=reality&sni=6d0d3ct.se5.h1clayd.shop&fp=firefox&pbk=N9wHuvC1zMMFD704if4BR6IkKfSXDSraM4QvDs6Dk2k&sid=5d790b096b251cd7&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
vless://4201786b-d99b-4147-a5f0-20d47acddb81@196.196.149.18:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=4935e4t.de25.h1clayd.click&fp=chrome&pbk=MzgB17ZFbKqs8pbC3EscTzHid_ENc-k_Cp6nXl-2knw&sid=6976d670818644cc&type=tcp&headerType=none&host=4935e4t.de25.h1clayd.click&path=%2F#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
vless://84a28628-23f2-41b4-a13e-e24dbe39da23@lens.papar.online:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=lens.papar.online&fp=chrome&pbk=yI6maXxTQ8zRHg39X8YMQtKW-IVfNIn0_OCUIQKmcXw&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_02
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@196.242.10.38:443?encryption=none&security=reality&sni=15b171g.nl7.h1clayd.click&fp=chrome&pbk=zbz--PMjcIC4Ggr3j-ibDf0fzXRTj0lM_HzjPJyMkVE&sid=50a749f0eccb628c&type=grpc&authority=&serviceName=5b79e8a94241&mode=gun#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@153.56.230.6:443?encryption=none&security=reality&sni=0592efg.us8.h1clayd.click&fp=edge&pbk=cO3wYHISTeorXcM8ffaDCDdqZ-olBQL-GyZqb-W7rTk&sid=bd8f712209a9c283&type=grpc&authority=&serviceName=99f2107b03f8&mode=gun#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_02
vless://fa68695f-0b9a-444b-9c7a-654cdc44203d@1cdc5at.es4.nodegate.club:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=1cdc5at.es4.nodegate.club&fp=chrome&pbk=R3qz4EGhV19ZuadMRyVOLYYDS2HAVOKYIBfwdVps8EA&sid=d0507e0658fdb450&type=tcp&headerType=none#%F0%9F%87%AA%F0%9F%87%B8%20%E8%A5%BF%E7%8F%AD%E7%89%99_02
vmess://eyJ2IjoiMiIsInBzIjoi8J+HrfCfh7Ag6aaZ5rivXzAxIiwiYWRkIjoiNDcuMjQ0LjEyMC4xOTciLCJwb3J0Ijo0NDg2NywiYWlkIjowLCJzY3kiOiJhdXRvIiwibmV0Ijoid3MiLCJ0eXBlIjoibm9uZSIsInRscyI6IiIsImlkIjoiODQ1ZTZiMDgtMjkxOS00MjkwLWFkZTAtNWRjN2RjZWE1OWNhIiwic2tpcC1jZXJ0LXZlcmlmeSI6dHJ1ZSwiaG9zdCI6IjQ3LjI0NC4xMjAuMTk3IiwicGF0aCI6Ii9hcmtpIn0=
vless://792adb6f-cf3d-0001-92a7-018295ec24e6@94.228.222.89:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=key-master-saver.com&fp=chrome&pbk=6VMgXXhZdJCiOG05EyK_zTHh00kpFGrZJeZIEPgqhjY&sid=1c3e8241a8743df9&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_04
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

