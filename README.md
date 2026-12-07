# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-07 08:05:12
- 节点数量：41
- 最低 TCP 延迟：58 ms（香港）
- 国家/地区：LT、以色列、俄罗斯、德国、意大利、波兰、瑞典、瑞士、美国、芬兰、英国、荷兰、西班牙、香港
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
| 🇭🇰 香港_01 | 香港 | VLESS | 58 ms |
| 🇺🇸 美国_01 | 美国 | VLESS | 130 ms |
| 🇩🇪 德国_05 | 德国 | VLESS | 174 ms |
| 🇩🇪 德国_02 | 德国 | VLESS | 186 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 194 ms |
| 🇬🇧 英国_01 | 英国 | VLESS | 216 ms |
| 🇵🇱 波兰_02 | 波兰 | VLESS | 220 ms |
| 🇩🇪 德国_09 | 德国 | SS | 223 ms |
| 🇩🇪 德国_03 | 德国 | SS | 224 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 226 ms |
| 🇫🇮 芬兰_01 | 芬兰 | VLESS | 227 ms |
| 🇨🇭 瑞士_01 | 瑞士 | VLESS | 230 ms |
| 🇩🇪 德国_04 | 德国 | SS | 233 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 235 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 240 ms |
| 🇵🇱 波兰_03 | 波兰 | VLESS | 240 ms |
| 🇩🇪 德国_08 | 德国 | VLESS | 240 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 241 ms |
| 🇱🇹 立陶宛_01 | LT | VLESS | 241 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 243 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 247 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 251 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 252 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 253 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 255 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://36edddde-95f7-4f30-966e-6c19c737ef55@free.fugui.lol:47396?encryption=none&flow=xtls-rprx-vision&security=reality&sni=swdist.apple.com&fp=ios&pbk=IjWYbHNrZb3UCQxsTJyekEOA3tHq42L6Jw3O8MmLYVQ&sid=fa514b83&type=tcp&headerType=none#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_01
vless://0aa4c943-cb18-4c8c-80be-34424b93ee29@47.251.163.147:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.microsoft.com&fp=chrome&pbk=MMrWC_Whh5pSNr4KM9D7X8FqLHsvdIt7qBk44mP2OVA&sid=d981ca1f40d41290&type=tcp&headerType=none#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
vless://fa68695f-0b9a-444b-9c7a-654cdc44203d@a8083et.de21.nodegate.club:443?encryption=none&security=reality&sni=a8083et.de21.nodegate.club&fp=ios&pbk=Y81QCjOMhz6jTlUqV-GZNlF0JVt51Xy33Ssag6y6STM&sid=39496c3904d5ab31&type=tcp&headerType=none&host=a8083et.de21.nodegate.club#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_05
vless://b4887bab-f981-43d3-8d74-43390cc7bc10@92.243.74.21:443?security=reality&type=tcp&packetEncoding=xudp&sni=gm2.omgcloud.ru&fp=edge&flow=xtls-rprx-vision&pbk=dyFdd14ulopER6RRVVV-xZG1iC05eYiZXRim2jWv8Hw#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
vless://4d8c4a3b-eb7a-47ee-b0a6-18597bca5c11@212.17.225.65:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=ger10.starmy.store&fp=firefox&pbk=KASPzF7HJ8RvVh__wZLlxOTjBAe0hht2T1Tof-Ib3Bw&sid=7a0120ca0e48b68d&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://bb91dcce-035d-4759-b2d5-bd5bd63a283c@178.107.54.36:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=api.guidalence.org&pbk=oL6Lhe9gy1kVs8l62niPjY68Fhn2K5fL-hF3v5FdIEQ&sid=be15ef12ff45&type=tcp&headerType=none#%F0%9F%87%AC%F0%9F%87%A7%20%E8%8B%B1%E5%9B%BD_01
vless://f89f6a45-0ef5-463e-b0ce-10ceb7ba6044@153.56.231.249:443?security=reality&type=grpc&mode=gun&serviceName=9de69a52a650&packetEncoding=none&sni=b1fca7g.pl11.hopnode.icu&fp=chrome&sid=761e084bfa7e0c78&pbk=IbrCHP5QoxtZUsiQ52wbZ2HRJqDLD5WErUHSFzCNWAQ#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_02
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0@47.254.171.1:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_09
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.216:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
vless://86420b69-84f9-4726-ab17-fb0a7bc05d8f@31.58.191.93:443?encryption=none&security=reality&sni=n4.fernstatic.com&pbk=0MSoevDfxrS1SB5IVdzFT2sMmicWY3Q1FjgZWbqsvXo&sid=3b1a6acf74e481e7&type=xhttp&path=%2F&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://3f726ef3-1385-4715-9ca8-f3513c687240@153.56.231.190:443?security=reality&type=xhttp&path=%2F185c91729627&packetEncoding=xudp&sni=3312eax.fi20.nodegate.club&fp=chrome&sid=cb695ffa6f1d4924&pbk=Hbx0qgK7c4tZRCeMw5zSGIuDPUxuheA5wy2DF0uwEmc&mode=auto&encryption=none#%F0%9F%87%AB%F0%9F%87%AE%20%E8%8A%AC%E5%85%B0_01
vless://fa68695f-0b9a-444b-9c7a-654cdc44203d@188.190.23.120:443?security=reality&type=grpc&mode=gun&serviceName=fbc9077ac9ef&packetEncoding=xudp&sni=6484e3g.ch3.nodegate.club&fp=firefox&sid=f385d1e19e771e35&pbk=KU7TWBmytfGqIiWd2aDB-3O4yvxy0hUevSCy0WKjOkI#%F0%9F%87%A8%F0%9F%87%AD%20%E7%91%9E%E5%A3%AB_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.143.169:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
vless://2d0e52a0-2600-46a2-9b98-14ac868ce341@196.196.148.227:443?encryption=none&security=reality&sni=6d0d3ct.se5.h1clayd.shop&fp=firefox&pbk=N9wHuvC1zMMFD704if4BR6IkKfSXDSraM4QvDs6Dk2k&sid=5d790b096b251cd7&type=tcp&headerType=none&host=6d0d3ct.se5.h1clayd.shop&path=%2F#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@13.141.51.162:443?security=reality&type=tcp&packetEncoding=xudp&sni=55661dt.nl9.hopnode.icu&fp=firefox&sid=e1fe01eaac657173&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://3f726ef3-1385-4715-9ca8-f3513c687240@89.40.1.66:443?security=reality&type=grpc&mode=gun&serviceName=c93d46252fef&packetEncoding=none&sni=4f008dg.pl9.nodegate.club&fp=firefox&sid=5a315c38f545398e&pbk=k-gJmF2YZMvHT0BEhPwFwfggKar4SVwmven3j6PthEo#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_03
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@c2a3fcg.de27.hopnode.icu:443?encryption=none&security=reality&sni=c2a3fcg.de27.hopnode.icu&fp=firefox&pbk=l9xUk5kMSafuW-cA6mn1lGqS4cgIL58RP-zv90C3j1s&sid=54a479e84023e8c0&spx=%2F&type=grpc&authority=&serviceName=7b9452553f64&mode=gun#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@13.141.36.121:443?encryption=none&security=reality&sni=bdc5a0t.lt1.h1clayd.click&fp=firefox&pbk=I-cI3okOx4SiWx96IJOm9T0EZV-MX_7NwZ4DeKS1WDo&sid=0b7a02ad3ef5b4e3&type=tcp&headerType=none&host=bdc5a0t.lt1.h1clayd.click#%F0%9F%87%B1%F0%9F%87%B9%20%E7%AB%8B%E9%99%B6%E5%AE%9B_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
vless://792adb6f-cf3d-0001-92a7-018295ec24e6@94.228.222.89:443?security=reality&type=tcp&packetEncoding=none&sni=key-master-saver.com&fp=chrome&flow=xtls-rprx-vision&sid=1c3e8241a8743df9&pbk=6VMgXXhZdJCiOG05EyK_zTHh00kpFGrZJeZIEPgqhjY#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

