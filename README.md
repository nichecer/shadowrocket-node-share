# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-08 20:05:12
- 节点数量：24
- 最低 TCP 延迟：178 ms（美国）
- 国家/地区：EE、以色列、德国、意大利、波兰、美国、荷兰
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
| 🇺🇸 美国_01 | 美国 | VLESS | 178 ms |
| 🇺🇸 美国_02 | 美国 | VLESS | 186 ms |
| 🇩🇪 德国_04 | 德国 | VLESS | 190 ms |
| 🇩🇪 德国_03 | 德国 | VLESS | 190 ms |
| 🇩🇪 德国_02 | 德国 | SS | 230 ms |
| 🇩🇪 德国_01 | 德国 | SS | 236 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 242 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 243 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 247 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 253 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 255 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 264 ms |
| 🇳🇱 荷兰_04 | 荷兰 | VLESS | 274 ms |
| 🇮🇱 以色列_01 | 以色列 | VLESS | 275 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 279 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 279 ms |
| 🇵🇱 波兰_01 | 波兰 | VLESS | 281 ms |
| 🇪🇪 爱沙尼亚_01 | EE | VLESS | 283 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 284 ms |
| 🇺🇸 美国_03 | 美国 | VLESS | 346 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 1235 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 1262 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 1263 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 1281 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://d62f1228-251a-4fa9-a739-093244083cab@204.152.198.135:57938?encryption=mlkem768x25519plus.native.0rtt.Rej94IYrH64T6AyDB9hNM4Js72UHDSn_DPVlPwVoi2c&flow=xtls-rprx-vision&security=reality&sni=www.sony.ie&fp=chrome&pbk=W_VahGtN28jS59zNCnex-Bfpz2eNVY5VveQwkHoUZgQ&sid=acb05d85369b&spx=%2F24757e91031c04c&type=tcp&headerType=none#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
vless://ef3d730e-185e-4f2c-b716-26d113046bf2@96.44.178.67:52281?encryption=mlkem768x25519plus.native.0rtt.OlJfCBHcXFHdwQZ8mmwZOB82LB_P9yCuVvL3dQ2Pgns&flow=xtls-rprx-vision&security=reality&sni=www.sony.fi&fp=chrome&pbk=Dqi139W6LrS-hHFHhcIxQPY4lb6t54kZFrB2XEPr9A8&sid=94936509e84407de&spx=%2Fba1a4941fe9d6e0&type=tcp&headerType=none#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_02
vless://4d8c4a3b-eb7a-47ee-b0a6-18597bca5c11@ger10.starmy.store:443?security=reality&type=tcp&packetEncoding=xudp&sni=ger10.starmy.store&fp=chrome&flow=xtls-rprx-vision&sid=7a0120ca0e48b68d&pbk=KASPzF7HJ8RvVh__wZLlxOTjBAe0hht2T1Tof-Ib3Bw&encryption=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
vless://4d8c4a3b-eb7a-47ee-b0a6-18597bca5c11@212.17.225.65:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=ger10.starmy.store&pbk=KASPzF7HJ8RvVh__wZLlxOTjBAe0hht2T1Tof-Ib3Bw&sid=7a0120ca0e48b68d&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0@47.254.148.169:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.88:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
vless://9d5eed7b-48f6-5c06-a080-f41e378dffa8@155.212.190.83:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=amd.com&pbk=bdfd_LB5pYNEg8uYGOikTbAiGnRcvdla0EG5jr99gR0&sid=02&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
vless://11fbe374-35e9-45f7-8402-01a7b6842768@185.134.203.106:443?security=reality&type=tcp&packetEncoding=xudp&sni=1.3.3.7&fp=chrome&flow=xtls-rprx-vision&sid=db04ce8bdb8900f1&pbk=fNfokzklCF4l_c8k8PciOCjm5ecNoF_sNLjEtaO-xzI#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@196.196.148.85:443?encryption=none&security=reality&sni=5d0319t.nl7.h1clayd.click&fp=firefox&pbk=l-GzBDuNuhnjxoRlZqKvT7jAt_sbVAxhGFsAttO5kXs&sid=361d0dd59c70516f&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_04
vless://f89f6a45-0ef5-463e-b0ce-10ceb7ba6044@196.242.10.64:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=805c0et.il1.safetunn.shop&fp=chrome&pbk=_PmAltJdmbTFK8AH3rdXjDki7uCLFhfQ3ZNdTY3lUjQ&sid=f29a40c384d08fe7&type=tcp&headerType=none&host=805c0et.il1.safetunn.shop&path=%2F#%F0%9F%87%AE%F0%9F%87%B1%20%E4%BB%A5%E8%89%B2%E5%88%97_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@45.92.143.22:443?encryption=none&security=reality&sni=95e489t.pl17.hopnode.icu&fp=chrome&pbk=tLuVW5LqFhQhjS23o7qxFzBABF_wqm_IOz_G9oKcoz4&sid=1463e3da6fb051f8&type=tcp&headerType=none&host=95e489t.pl17.hopnode.icu&path=%2F#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_01
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@13.141.36.164:443?encryption=none&security=reality&sni=ea3933t.fi1.h1clayd.click&fp=firefox&pbk=WAUjpahuVwoBV0yxsKiEUQZC5lm5IGAm7DwRMAo6ogY&sid=8bb8b79f1b956c75&type=tcp&headerType=none#%F0%9F%87%AA%F0%9F%87%AA%20%E7%88%B1%E6%B2%99%E5%B0%BC%E4%BA%9A_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@153.56.230.6:443?encryption=none&security=reality&sni=0592efg.us8.h1clayd.click&fp=edge&pbk=cO3wYHISTeorXcM8ffaDCDdqZ-olBQL-GyZqb-W7rTk&sid=bd8f712209a9c283&type=grpc&authority=&serviceName=99f2107b03f8&mode=gun#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@13.141.51.162:443?encryption=none&security=reality&sni=55661dt.nl9.hopnode.icu&fp=firefox&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY&sid=e1fe01eaac657173&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

