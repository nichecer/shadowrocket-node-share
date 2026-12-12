# 小火箭 Shadowrocket 免费节点

这里整理 Shadowrocket 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-12 08:05:12
- 节点数量：27
- 最低 TCP 延迟：37 ms（香港）
- 国家/地区：EE、LT、德国、意大利、波兰、瑞典、美国、荷兰、香港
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
| 🇭🇰 香港_02 | 香港 | VLESS | 37 ms |
| 🇭🇰 香港_01 | 香港 | SS | 38 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 172 ms |
| 🇩🇪 德国_02 | 德国 | VLESS | 175 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 183 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 201 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 217 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 231 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 237 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 247 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 252 ms |
| 🇩🇪 德国_03 | 德国 | VLESS | 254 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 256 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 256 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 258 ms |
| 🇳🇱 荷兰_04 | 荷兰 | VLESS | 260 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 260 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 264 ms |
| 🇵🇱 波兰_01 | 波兰 | VLESS | 266 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 266 ms |
| 🇩🇪 德国_04 | 德国 | VLESS | 266 ms |
| 🇪🇪 爱沙尼亚_01 | EE | VLESS | 271 ms |
| 🇺🇸 美国_01 | 美国 | VLESS | 272 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 277 ms |
| 🇳🇱 荷兰_05 | 荷兰 | VLESS | 301 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://8b17beac-b143-447d-aa68-14cbb121a602@8.217.1.203:8443?&security=reality&flow=xtls-rprx-vision&pbk=74P0QFvaK6B13rHsxR_t0lqRlg4YLuORD4VaHr5Jd38&sid=0bf55f64&fp=firefox&sni=www.apple.com&type=tcp&headerType=none&host=www.apple.com&path=%2F#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_02
ss://YWVzLTI1Ni1nY206RGRKcWpHQVE4UVp6Z1NPbjRyVS9LRzN6c05tK1NWckRFM3dNV3hWbEh0OD0@47.242.116.137:10612#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_01
vless://eba1353a-e926-476d-b92b-5370f85467be@179.253.160.59:8443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=nl12.zelviroi.org&fp=edge&pbk=awCMX-oqu_IX--GT6zFN730RlDibgKpd6pRFqkZ9SGI&sid=bcc28fb511500088&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://55bd4521-3f45-4749-9855-6f37d0140984@48.102.204.17:2083?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.amd.com&pbk=YgWl7PTPUyepnWLa9bAy7P5KJP2aAqhBZ8btviIqFEY&sid=28dc0db9e90f71b4&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
vless://2b884bbc-5674-4360-a782-62189b5ec314@130.78.23.12:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=de3.global-cdn.org&fp=firefox&pbk=bg_o5_i-5MSy-t3CB3iyqIeI8Uqyy_wTP2kheJCXngg&sid=f7d0420b8ab26060&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://2d0e52a0-2600-46a2-9b98-14ac868ce341@196.196.148.227:443?encryption=none&security=reality&sni=6d0d3ct.se5.h1clayd.shop&pbk=N9wHuvC1zMMFD704if4BR6IkKfSXDSraM4QvDs6Dk2k&sid=5d790b096b251cd7&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@13.141.36.136:443?encryption=none&security=reality&sni=fc82dfx.nl8.h1clayd.click&fp=ios&pbk=dtO7khFLUkpFDQOtNzo4Th4hJKLoPSY2VtD_9k4Hgiw&sid=7b2b1a14a6e0630d&type=xhttp&path=%2F0616f2d729aa&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@89.150.40.253:443?encryption=none&security=reality&sni=c2a3fcg.de27.hopnode.icu&fp=firefox&pbk=l9xUk5kMSafuW-cA6mn1lGqS4cgIL58RP-zv90C3j1s&sid=54a479e84023e8c0&type=grpc&authority=&serviceName=7b9452553f64&mode=gun#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
vless://2d6b68d0-8376-4338-8225-db1c8226a6eb@196.242.10.27:443?encryption=none&security=reality&sni=8d3887t.nl25.h1clayd.shop&fp=chrome&pbk=U7ImjCYEBT1tWOuNwz06qezlLVXsXDkcwVUKfIwV6BM&sid=3c32e1d148f1b29c&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@164.5.225.125:443?encryption=none&security=reality&sni=55661dt.nl9.hopnode.icu&fp=chrome&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY&sid=e1fe01eaac657173&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND1AMjAyLjUwLjI1My44MToxOTk5OQ==#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@45.92.143.22:443?encryption=none&security=reality&sni=95e489t.pl17.hopnode.icu&fp=firefox&pbk=tLuVW5LqFhQhjS23o7qxFzBABF_wqm_IOz_G9oKcoz4&sid=1463e3da6fb051f8&type=tcp&headerType=none#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
vless://55bd4521-3f45-4749-9855-6f37d0140984@196.196.148.187:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=33999at.de22.hopnode.icu&fp=chrome&pbk=HTvcrX7gBbvxwZ_0Ok-P8fB_3tYJI_AxdnLi6qzpW2Q&sid=217d9020b82aa769&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
vless://0c68b325-5c39-4b0d-b528-cdab82fc767e@199.19.77.29:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=6afe6ft.ee1.hopnode.icu&fp=firefox&pbk=8qiB_dtt6ydzp1NL6gz5lv5fhqD3ETXara54NDCUsTU&sid=83ccdf1a74af46f1&type=tcp&headerType=none#%F0%9F%87%AA%F0%9F%87%AA%20%E7%88%B1%E6%B2%99%E5%B0%BC%E4%BA%9A_01
vless://45e66283-51ea-4184-8104-bef27b73b989@8cc3e3t.us12.safetunn.shop:443?&security=reality&flow=xtls-rprx-vision&pbk=7rABrs8l4TeQlyUefECf3FZ4nj4qoTIM8lsgKQ6UpjI&sid=0fce982486ad9e62&fp=firefox&sni=8cc3e3t.us12.safetunn.shop&type=tcp&headerType=none&host=8cc3e3t.us12.safetunn.shop&path=%2F#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@196.196.148.85:443?encryption=none&security=reality&sni=5d0319t.nl7.h1clayd.click&fp=chrome&pbk=l-GzBDuNuhnjxoRlZqKvT7jAt_sbVAxhGFsAttO5kXs&sid=361d0dd59c70516f&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_05
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## Shadowrocket 客户端下载

| 平台 | 客户端 | 下载地址 |
| --- | --- | --- |
| iOS / iPadOS | Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

App Store 的可用地区和价格以商店页面为准。

