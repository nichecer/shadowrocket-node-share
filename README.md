# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-17 08:05:12
- 节点数量：18
- 最低 TCP 延迟：212 ms（EE）
- 国家/地区：EE、KZ、LT、德国、意大利、美国、荷兰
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
| 🇪🇪 爱沙尼亚_01 | EE | VLESS | 212 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 230 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 231 ms |
| 🇱🇹 立陶宛_01 | LT | VLESS | 248 ms |
| 🇳🇱 荷兰_04 | 荷兰 | VLESS | 248 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 285 ms |
| 🇰🇿 哈萨克斯坦_01 | KZ | VLESS | 303 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 326 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 335 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 337 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 339 ms |
| 🇺🇸 美国_01 | 美国 | VLESS | 342 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 350 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 361 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 361 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 388 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 391 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 1286 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://55bd4521-3f45-4749-9855-6f37d0140984@da1c91t.es2.hopnode.icu:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=da1c91t.es2.hopnode.icu&fp=chrome&pbk=DvIWL_JHH5bv-kBzbR9S6J64hzTmYDg78FsxklNqJlQ&sid=495b02e4ce9bacd3&type=tcp&headerType=none#%F0%9F%87%AA%F0%9F%87%AA%20%E7%88%B1%E6%B2%99%E5%B0%BC%E4%BA%9A_01
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@13.141.36.136:443?encryption=none&security=reality&sni=fc82dfx.nl8.h1clayd.click&fp=ios&pbk=dtO7khFLUkpFDQOtNzo4Th4hJKLoPSY2VtD_9k4Hgiw&sid=7b2b1a14a6e0630d&type=xhttp&path=%2F0616f2d729aa&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://1b4341e1-2e73-4cc2-bf0d-02f15e96dc2c@51.195.40.174:43958?security=none&type=xhttp&path=%2F&host=www.googletagmanager.com&packetEncoding=xudp&mode=auto&extra=%7B%22xPaddingBytes%22%3A%22100-1000%22%7D&encryption=mlkem768x25519plus.native.0rtt.JrUeWUmM0XPAfzS5u7r1M6tz2x4klhwTaiAhfaQ1Y24#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@45.88.183.55:443?encryption=none&security=reality&sni=bdc5a0t.lt3.h1clayd.click&fp=firefox&pbk=I-cI3okOx4SiWx96IJOm9T0EZV-MX_7NwZ4DeKS1WDo&sid=0b7a02ad3ef5b4e3&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%B9%20%E7%AB%8B%E9%99%B6%E5%AE%9B_01
vless://2d6b68d0-8376-4338-8225-db1c8226a6eb@8d3887t.nl25.h1clayd.shop:443?security=reality&type=tcp&packetEncoding=xudp&sni=8d3887t.nl25.h1clayd.shop&fp=chrome&sid=3c32e1d148f1b29c&pbk=U7ImjCYEBT1tWOuNwz06qezlLVXsXDkcwVUKfIwV6BM&encryption=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_04
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@164.5.225.125:443?security=reality&type=tcp&packetEncoding=xudp&sni=55661dt.nl9.hopnode.icu&fp=firefox&sid=e1fe01eaac657173&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
vless://991a2857-4944-42d7-b5da-cd62e102efee@176.12.79.55:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=kz2.s812331.shop&fp=firefox&pbk=cCE65Z0VkOJlarZKjp-CnBB7p9G0KOGxV9u6dFex8As&sid=a42edba9fd083572&type=tcp&headerType=none#%F0%9F%87%B0%F0%9F%87%BF%20%E5%93%88%E8%90%A8%E5%85%8B%E6%96%AF%E5%9D%A6_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@153.56.230.6:443?encryption=none&security=reality&sni=0592efg.us8.h1clayd.click&fp=chrome&pbk=cO3wYHISTeorXcM8ffaDCDdqZ-olBQL-GyZqb-W7rTk&sid=bd8f712209a9c283&type=grpc&authority=&serviceName=99f2107b03f8&mode=gun#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

