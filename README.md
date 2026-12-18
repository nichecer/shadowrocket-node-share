# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-18 08:05:09
- 节点数量：19
- 最低 TCP 延迟：172 ms（美国）
- 国家/地区：LT、LY、德国、意大利、法国、美国、荷兰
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
| 🇺🇸 美国_01 | 美国 | VLESS | 172 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 182 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 191 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 195 ms |
| 🇫🇷 法国_01 | 法国 | VLESS | 198 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 208 ms |
| 🇱🇹 立陶宛_01 | LT | VLESS | 217 ms |
| 🇱🇾 利比亚_01 | LY | VLESS | 300 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 327 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 333 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 344 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 353 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 355 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 357 ms |
| 🇮🇹 意大利_11 | 意大利 | SS | 362 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 364 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 365 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 368 ms |
| 🇮🇹 意大利_05 | 意大利 | VLESS | 380 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://5744e593-1cc8-48fa-b8ca-57cd494fe35b@104.18.0.181:2052?security=none&type=ws&path=%2Frain1226&host=eu02.123450908.xyz&packetEncoding=xudp#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
vless://55bd4521-3f45-4749-9855-6f37d0140984@109.66.98.63:443?&security=reality&flow=xtls-rprx-vision&pbk=HTvcrX7gBbvxwZ_0Ok-P8fB_3tYJI_AxdnLi6qzpW2Q&sid=217d9020b82aa769&fp=firefox&packet-encoding=xudp&sni=33999at.de22.hopnode.icu&type=tcp&headerType=none&host=33999at.de22.hopnode.icu&path=%2F#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@13.141.51.162:443?security=reality&type=tcp&packetEncoding=none&sni=55661dt.nl9.hopnode.icu&fp=firefox&sid=e1fe01eaac657173&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@13.141.36.136:443?encryption=none&security=reality&sni=fc82dfx.nl8.h1clayd.click&fp=ios&pbk=dtO7khFLUkpFDQOtNzo4Th4hJKLoPSY2VtD_9k4Hgiw&sid=7b2b1a14a6e0630d&type=xhttp&path=%2F0616f2d729aa&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
vless://07d78cd3-611b-45d9-a6fe-f167f4376940@77.92.157.140:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=wwwqa.microsoft.com&fp=chrome&pbk=0yW5mXPaqjGM3mB9MXvGiR-reByjKFFFzuDrr6zb4Ck&sid=69b5e8164bb0a4&type=tcp&headerType=none#%F0%9F%87%AB%F0%9F%87%B7%20%E6%B3%95%E5%9B%BD_01
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@109.66.98.46:443?security=reality&type=grpc&mode=gun&serviceName=5b79e8a94241&packetEncoding=xudp&sni=15b171g.nl7.h1clayd.click&fp=firefox&sid=50a749f0eccb628c&pbk=zbz--PMjcIC4Ggr3j-ibDf0fzXRTj0lM_HzjPJyMkVE#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@45.88.183.55:443?encryption=none&security=reality&sni=bdc5a0t.lt3.h1clayd.click&fp=firefox&pbk=I-cI3okOx4SiWx96IJOm9T0EZV-MX_7NwZ4DeKS1WDo&sid=0b7a02ad3ef5b4e3&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%B9%20%E7%AB%8B%E9%99%B6%E5%AE%9B_01
vless://55bd4521-3f45-4749-9855-6f37d0140984@199.19.77.70:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=da1c91t.es2.hopnode.icu&fp=chrome&pbk=DvIWL_JHH5bv-kBzbR9S6J64hzTmYDg78FsxklNqJlQ&sid=495b02e4ce9bacd3&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%BE%20%E5%88%A9%E6%AF%94%E4%BA%9A_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_11
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@202.50.253.106:52014?&security=reality&flow=xtls-rprx-vision&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&fp=random&sni=cloudflare.com&type=tcp&headerType=none&host=cloudflare.com&path=%2F#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

