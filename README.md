# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-10 08:05:12
- 节点数量：33
- 最低 TCP 延迟：34 ms（香港）
- 国家/地区：LT、丹麦、德国、意大利、日本、法国、波兰、泰国、瑞典、瑞士、美国、芬兰、荷兰、香港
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
| 🇭🇰 香港_01 | 香港 | VLESS | 34 ms |
| 🇯🇵 日本_01 | 日本 | VLESS | 125 ms |
| 🇺🇸 美国_03 | 美国 | VLESS | 145 ms |
| 🇺🇸 美国_04 | 美国 | VLESS | 167 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 173 ms |
| 🇩🇪 德国_02 | 德国 | VLESS | 191 ms |
| 🇩🇪 德国_05 | 德国 | SS | 191 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 195 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 196 ms |
| 🇹🇭 泰国_01 | 泰国 | VLESS | 211 ms |
| 🇺🇸 美国_01 | 美国 | VMESS | 212 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 216 ms |
| 🇫🇷 法国_01 | 法国 | VLESS | 220 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 223 ms |
| 🇩🇪 德国_04 | 德国 | SS | 227 ms |
| 🇩🇪 德国_03 | 德国 | VLESS | 227 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 229 ms |
| 🇩🇰 丹麦_01 | 丹麦 | VLESS | 240 ms |
| 🇨🇭 瑞士_01 | 瑞士 | VLESS | 245 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 248 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 248 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 250 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 251 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 252 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 255 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://8b17beac-b143-447d-aa68-14cbb121a602@8.217.1.203:8443?&security=reality&flow=xtls-rprx-vision&pbk=74P0QFvaK6B13rHsxR_t0lqRlg4YLuORD4VaHr5Jd38&sid=0bf55f64&fp=firefox&sni=www.apple.com&type=tcp&headerType=none&host=www.apple.com&path=%2F#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_01
vless://5156b999-b946-4d6f-a17f-91df2d1101dc@aws-hk.nekocloud.pw:54321?&security=reality&flow=xtls-rprx-vision&pbk=lUAIL2pckjRfQk11ttEJM4GWPp_h5VZK_c95eGxcBgs&sid=28b45d31&fp=ios&sni=download-porter.hoyoverse.com&type=tcp&headerType=none&host=download-porter.hoyoverse.com&path=%2F#%F0%9F%87%AF%F0%9F%87%B5%20%E6%97%A5%E6%9C%AC_01
vless://f1a04d4c-56b3-4f93-a4ec-91a5039a48bd@205.186.112.19:443?&security=reality&flow=xtls-rprx-vision&pbk=cwao9PnlNhUTd19WxIKAOdAjkaqVJihY0d2WOR8I2WY&sid=cce23a6bce3bc925&fp=chrome&sni=www.amazon.com&type=tcp&headerType=none&host=www.amazon.com&path=%2F#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_03
vless://990bf436-f1b9-4e7f-857d-14378acc4ae5@104.16.148.244:8080?type=ws&host=free.nadun.store&path=/#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_04
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@13.141.51.162:443?encryption=none&security=reality&sni=55661dt.nl9.hopnode.icu&fp=firefox&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY&sid=e1fe01eaac657173&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://4d8c4a3b-eb7a-47ee-b0a6-18597bca5c11@212.17.225.65:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=ger10.starmy.store&fp=firefox&pbk=KASPzF7HJ8RvVh__wZLlxOTjBAe0hht2T1Tof-Ib3Bw&sid=7a0120ca0e48b68d&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.88:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_05
vless://5cc1ab60-c507-4dc8-ab31-83b5c2ee5a92@177.1.187.187:443?&security=reality&flow=xtls-rprx-vision&pbk=4hvjCaGIMlFeWxMYoAWTNHQOaZkGvGQREOjB3Unn7iE&sid=29455a3a790acbd0&fp=firefox&sni=mcde.67resserv67.info&type=tcp&headerType=none&host=mcde.67resserv67.info&path=%2F#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@13.141.36.136:443?encryption=none&security=reality&sni=fc82dfx.nl8.h1clayd.click&fp=ios&pbk=dtO7khFLUkpFDQOtNzo4Th4hJKLoPSY2VtD_9k4Hgiw&sid=7b2b1a14a6e0630d&type=xhttp&path=%2F0616f2d729aa&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
vless://1c5c61e1-af38-4424-a445-fe0f607de15c@aisplay.ais.co.th:80?security=none&type=ws&path=%2Fput&host=ds6fb3q8fg3nh.cloudfront.net&packetEncoding=none#%F0%9F%87%B9%F0%9F%87%AD%20%E6%B3%B0%E5%9B%BD_01
vmess://eyJ2IjoiMiIsInBzIjoi8J+HuvCfh7gg576O5Zu9XzAxIiwiYWRkIjoiMTcyLjI0NS4xMDYuMjM2IiwicG9ydCI6IjIzNTY3IiwiaWQiOiI5NGI4MDRmYS1mN2YwLTQxMDUtOTU0NC1lYzY2N2M4NzZiZWUiLCJhaWQiOiIwIiwic2N5IjoiYXV0byIsIm5ldCI6InRjcCIsInR5cGUiOiJodHRwIiwidGxzIjoiIiwiYWxwbiI6IiIsInBhdGgiOiIveCIsImhvc3QiOiJkb3duLWNkbi5kaW5ndGFsay5jb20ifQ==
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
vless://55bd4521-3f45-4749-9855-6f37d0140984@196.196.149.4:443?security=reality&type=grpc&mode=gun&serviceName=fbff9296e4c2&packetEncoding=xudp&sni=ec5a2bg.es2.hopnode.icu&fp=firefox&sid=5bdc33e6167b1475&pbk=1NW9DQLSRIp0w5yRRxl6MIBwfG9N_qFC_wmOeLxZRy8#%F0%9F%87%AB%F0%9F%87%B7%20%E6%B3%95%E5%9B%BD_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.216:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@89.150.40.253:443?encryption=none&security=reality&sni=c2a3fcg.de27.hopnode.icu&fp=firefox&pbk=l9xUk5kMSafuW-cA6mn1lGqS4cgIL58RP-zv90C3j1s&sid=54a479e84023e8c0&spx=%2F&type=grpc&authority=&serviceName=7b9452553f64&mode=gun#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
vless://688af678-b53f-4759-ac5f-d97b2371527d@185.134.203.106:443?security=reality&type=tcp&packetEncoding=xudp&sni=1.3.3.7&fp=firefox&flow=xtls-rprx-vision&sid=db04ce8bdb8900f1&pbk=fNfokzklCF4l_c8k8PciOCjm5ecNoF_sNLjEtaO-xzI&encryption=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://4001213f-540e-42b3-8b70-b812a6ae981f@9.205.153.93:443?&security=reality&flow=xtls-rprx-vision&pbk=2aaXoXf7hqQi_f0vYkhu_1oAcxrwwf4F6h51ljvz-lg&sid=3e58f1cd0d95a553&fp=chrome&sni=www.msftconnecttest.com&type=tcp&headerType=none&host=www.msftconnecttest.com&path=%2F#%F0%9F%87%A9%F0%9F%87%B0%20%E4%B8%B9%E9%BA%A6_01
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@153.56.229.45:443?security=reality&type=tcp&packetEncoding=none&sni=db66aft.ch1.h1clayd.click&fp=firefox&sid=8e80a263986b5eac&pbk=a2q7VwSkDG3F08gwMePswHnrmklQmTRx37KPIg4H2FY#%F0%9F%87%A8%F0%9F%87%AD%20%E7%91%9E%E5%A3%AB_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND1AMjAyLjUwLjI1My45OToxOTk5OQ==#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
vless://ba93203b-4f07-4bd1-a170-6f19d93665bf@212.2.36.103:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=aa4de5t.se-p1.hopnode.icu&fp=chrome&pbk=bCmM5vFTSM0HqujNeaoxOqOJu3taLdV3pQ94evfSYGU&sid=227f99523234d6c5&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

