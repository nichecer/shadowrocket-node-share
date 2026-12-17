# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-17 20:05:12
- 节点数量：19
- 最低 TCP 延迟：210 ms（荷兰）
- 国家/地区：LT、奥地利、德国、意大利、波兰、荷兰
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
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 210 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 227 ms |
| 🇱🇹 立陶宛_01 | LT | VLESS | 243 ms |
| 🇦🇹 奥地利_01 | 奥地利 | VLESS | 264 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 280 ms |
| 🇵🇱 波兰_01 | 波兰 | VLESS | 309 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 337 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 345 ms |
| 🇮🇹 意大利_08 | 意大利 | VLESS | 346 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 357 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 359 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 361 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 369 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 369 ms |
| 🇮🇹 意大利_12 | 意大利 | SS | 371 ms |
| 🇮🇹 意大利_11 | 意大利 | SS | 375 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 1208 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 1372 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 1377 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@e60833x.nl7.h1clayd.click:443?security=reality&type=xhttp&path=%2Fd20896a4ce30&packetEncoding=xudp&sni=e60833x.nl7.h1clayd.click&fp=qq&sid=2d2598d60447a967&pbk=jIRVNEf9SpuWP2nJrAbHGGIUnfzOmwZZlrNGw-Y-O2Q&mode=auto&encryption=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://1b4341e1-2e73-4cc2-bf0d-02f15e96dc2c@51.195.40.174:43958?security=none&type=xhttp&path=%2F&host=www.googletagmanager.com&packetEncoding=xudp&mode=auto&extra=%7B%22xPaddingBytes%22%3A%22100-1000%22%7D&encryption=mlkem768x25519plus.native.0rtt.JrUeWUmM0XPAfzS5u7r1M6tz2x4klhwTaiAhfaQ1Y24#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@45.88.183.55:443?encryption=none&security=reality&sni=bdc5a0t.lt3.h1clayd.click&fp=firefox&pbk=I-cI3okOx4SiWx96IJOm9T0EZV-MX_7NwZ4DeKS1WDo&sid=0b7a02ad3ef5b4e3&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%B9%20%E7%AB%8B%E9%99%B6%E5%AE%9B_01
vless://ebc5fb17-d57c-40b0-8512-026328de3b94@tarakan.belka.tv:443?security=reality&type=tcp&packetEncoding=xudp&sni=tarakan.belka.tv&fp=firefox&flow=xtls-rprx-vision&sid=a9dc98a7dc87a7dc&pbk=_qSbW4JL4Ffqvj25vX-6a2ul9Qlj6PBdlF0ghsf_0RQ#%F0%9F%87%A6%F0%9F%87%B9%20%E5%A5%A5%E5%9C%B0%E5%88%A9_01
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@199.19.77.87:443?security=reality&type=grpc&mode=gun&serviceName=929bd1552ca3&packetEncoding=xudp&sni=a5f590g.nl26.hopnode.icu&fp=firefox&sid=fc8e5fe34703dbb7&pbk=i0A81XRStMnrZuE2frvHBdcH8r8fDlOdQdWnr8qNAHQ#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://55bd4521-3f45-4749-9855-6f37d0140984@199.19.77.70:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=da1c91t.es2.hopnode.icu&fp=firefox&pbk=DvIWL_JHH5bv-kBzbR9S6J64hzTmYDg78FsxklNqJlQ&sid=495b02e4ce9bacd3&type=tcp&headerType=none&host=da1c91t.es2.hopnode.icu&path=%2F#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@202.50.253.106:52014?&security=reality&flow=xtls-rprx-vision&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&fp=random&sni=cloudflare.com&type=tcp&headerType=none&host=cloudflare.com&path=%2F#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_12
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_11
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@13.141.36.136:443?encryption=none&security=reality&sni=fc82dfx.nl8.h1clayd.click&fp=ios&pbk=dtO7khFLUkpFDQOtNzo4Th4hJKLoPSY2VtD_9k4Hgiw&sid=7b2b1a14a6e0630d&type=xhttp&path=%2F0616f2d729aa&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.119:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

