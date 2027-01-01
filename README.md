# vpngate — VPNGate 节点自动采集与 VLESS 订阅

本仓库每 3 小时自动从 **VPNGate 官方 API** 采集全球志愿者 VPN 中继节点，
并用 **xray 内核逐个实测**连通性，只把有效节点做成订阅，
保证订阅里都是可用节点。

---

## 📡 订阅链接（重点）

> 每 3 小时自动采集 + 检测更新，直接填入客户端的"订阅"即可。
> 以下三个订阅均由**同一批有效节点**生成，按客户端/协议三选一：

| 客户端 / 协议 | 订阅链接 |
|---|---|
| **v2rayN / Shadowrocket / Streisand 等**（VLESS + WebSocket，每行一条） | `https://raw.githubusercontent.com/jyukujyo/vpngate/main/vpngate-v2ray.txt` |
| **Clash / Clash Verge / Mihomo 等**（YAML 配置） | `https://raw.githubusercontent.com/jyukujyo/vpngate/main/vpngate-clash.yaml` |
| **VLESS + WebSocket**（与 v2rayN 订阅同内容，沿用旧文件名） | `https://raw.githubusercontent.com/jyukujyo/vpngate/main/vpngate-xhttp.txt` |

国内访问 GitHub raw 较慢时，可换 jsdelivr 加速镜像（内容相同）：

| 客户端 / 协议 | jsdelivr 镜像 |
|---|---|
| v2rayN 系（VLESS ws） | `https://cdn.jsdelivr.net/gh/jyukujyo/vpngate@main/vpngate-v2ray.txt` |
| Clash 系 | `https://cdn.jsdelivr.net/gh/jyukujyo/vpngate@main/vpngate-clash.yaml` |
| VLESS ws（xhttp 文件名） | `https://cdn.jsdelivr.net/gh/jyukujyo/vpngate@main/vpngate-xhttp.txt` |

---

## 📊 数据快照（自动生成）

下面两组数据由 GitHub Actions 自动写入（脚本 `scripts/gen_readme.py`），
**标记行之间请勿手工编辑**。

### 原始库（每 3 小时抓取后更新）

<!-- BEGIN:TOTAL -->
> 更新时间：2027-01-01 14:32 UTC ｜ 原始库累计 **1433** 个节点，覆盖 **30** 个国家/地区
<!-- END:TOTAL -->

### 有效节点（每 3 小时检测后更新）

<!-- BEGIN:TESTED -->
> 检测时间：2027-01-01 14:32 UTC ｜ 实测有效 **783** 个节点，覆盖 **18** 个国家/地区，平均速度 **283 Mbps**

#### 各国有效节点数

| 国家/地区 | 有效节点 | 平均速度 | 最高速度 |
|---|---:|---:|---:|
| Japan | 382 | 346 Mbps | 4089 Mbps |
| Korea Republic of | 346 | 232 Mbps | 913 Mbps |
| Viet Nam | 15 | 174 Mbps | 617 Mbps |
| Russian Federation | 12 | 115 Mbps | 329 Mbps |
| Thailand | 7 | 417 Mbps | 676 Mbps |
| United States | 6 | 121 Mbps | 263 Mbps |
| Canada | 2 | 150 Mbps | 152 Mbps |
| France | 2 | 130 Mbps | 147 Mbps |
| Ukraine | 2 | 65 Mbps | 100 Mbps |
| Australia | 1 | 45 Mbps | 45 Mbps |
| Belarus | 1 | 81 Mbps | 81 Mbps |
| Grenada | 1 | 26 Mbps | 26 Mbps |
| India | 1 | 175 Mbps | 175 Mbps |
| Italy | 1 | 14 Mbps | 14 Mbps |
| Latvia | 1 | 32 Mbps | 32 Mbps |
| Lithuania | 1 | 193 Mbps | 193 Mbps |
| Mexico | 1 | 132 Mbps | 132 Mbps |
| Saudi Arabia | 1 | 37 Mbps | 37 Mbps |

#### 各国最快的链接（每国最多 5 条，不足则全部列出）

<details>
<summary>Japan —— 382 个有效节点（最快 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1dWCAgGAVIFBxdaE1JfXkIDVlAWGgEWSVcTWUBcAwUfBBg%3D%3Fed%3D2560#Japan%7C4088.79
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JXAAMGAVoCDRdaE1JfXkIDVlAWGgEWSVcTWUBcAwcbBRg%3D%3Fed%3D2560#Japan%7C2250.47
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1RSDQgFAlIDBhdaE1JfXkIDVlAWGgEWSVcTWUBcAwcaBBg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A1%7CJapan%7C2159.14%7C%E8%90%BD%E5%9C%B0%3A115.37.214.204
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1dVCQQEAFoGAhdaE1JfXkIDVlAWGgEWSVcTWUBcAwkcBBg%3D%3Fed%3D2560#Japan%7C1543.70
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1RVDwkFDVECDBdaE1JfXkIDVlAWGgEWSVcTWUBcAwQbChg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A74%7CJapan%7C1514.61%7C%E8%90%BD%E5%9C%B0%3A106.161.41.4
  ```

</details>

<details>
<summary>Korea Republic of —— 346 个有效节点（最快 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1BTCwgPB1EEABdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A9%7CKorea%20Republic%20of%7C913.49%7C%E8%90%BD%E5%9C%B0%3A14.41.120.44
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JRCAICBloMBRdaE1JfXkIDVlAWGgEWSVcTWUBcAwYeABg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A4%7CKorea%20Republic%20of%7C884.60%7C%E8%90%BD%E5%9C%B0%3A211.44.188.45
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1RcCAEEA1QGAxdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A8%7CKorea%20Republic%20of%7C865.27%7C%E8%90%BD%E5%9C%B0%3A116.36.223.105
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1VSDwgDAFYEBRdaE1JfXkIDVlAWGgEWSVcTWUBcAwIeBBg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A2%7CKorea%20Republic%20of%7C834.41%7C%E8%90%BD%E5%9C%B0%3A182.226.193.209
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1VWDgcBAVABAxdaE1JfXkIDVlAWGgEWSVcTWUBcAwUbAhg%3D%3Fed%3D2560#Korea%20Republic%20of%7C813.02
  ```

</details>

<details>
<summary>Viet Nam —— 15 个有效节点（最快 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1pQCwAFDFYGABdaE1JfXkIDVlAWGgEWSVcTWUBcAwgaChg%3D%3Fed%3D2560#Viet%20Nam%7C617.11
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JUCwEGAVYBAxdaE1JfXkIDVlAWGgEWSVcTWUBcAwcfAhg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A10%7CViet%20Nam%7C366.72%7C%E8%90%BD%E5%9C%B0%3A1.53.103.4
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1dRCgkPAlADDRdaE1JfXkIDVlAWGgEWSVcTWUBcAwQaARg%3D%3Fed%3D2560#Viet%20Nam%7C337.60
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FVAAECB1INBBdaE1JfXkIDVlAWGgEWSVcTWUBcAwUaBBg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A1%7CViet%20Nam%7C201.20%7C%E8%90%BD%E5%9C%B0%3A113.22.168.214
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1VQAAEPBVMGARdaE1JfXkIDVlAWGgEWSVcTWUBcAwUfAxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A5%7CViet%20Nam%7C173.22%7C%E8%90%BD%E5%9C%B0%3A42.118.133.180
  ```

</details>

<details>
<summary>Russian Federation —— 12 个有效节点（最快 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1BcDggCAFoCAhdaE1JfXkIDVlAWGgEWSVcTWUBcAwkeChg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A7%7CRussian%20Federation%7C329.47%7C%E8%90%BD%E5%9C%B0%3A5.143.57.29
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1RXAQQFB1cBBBdaE1JfXkIDVlAWGgEWSVcTWUBcAwIfBRg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A2%7CRussian%20Federation%7C309.47%7C%E8%90%BD%E5%9C%B0%3A78.29.54.56
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1pVDAYHAFoHARdaE1JfXkIDVlAWGgEWSVcTWUBcAwQeCxg%3D%3Fed%3D2560#Russian%20Federation%7C133.08
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FdCgkDDVYGDBdaE1JfXkIDVlAWGgEWSVcTWUBcAwYUBxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A6%7CRussian%20Federation%7C95.67%7C%E8%90%BD%E5%9C%B0%3A79.105.8.153
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tXAQEEAlsADRdaE1JfXkIDVlAWGgEWSVcTWUBcAwkdBhg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A13%7CRussian%20Federation%7C95.24%7C%E8%90%BD%E5%9C%B0%3A5.143.73.238
  ```

</details>

<details>
<summary>Thailand —— 7 个有效节点（最快 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1ZUDAgBDFQHABdaE1JfXkIDVlAWGgEWSVcTWUBcAwUbABg%3D%3Fed%3D2560#Thailand%7C675.53
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tQAAEGBVIFDRdaE1JfXkIDVlAWGgEWSVcTWUBcAwMUBRg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A49%7CThailand%7C627.43%7C%E8%90%BD%E5%9C%B0%3A223.206.48.169
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tXDQIFAVMCBBdaE1JfXkIDVlAWGgEWSVcTWUBcAwQZBRg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A6%7CThailand%7C464.68%7C%E8%90%BD%E5%9C%B0%3A49.48.146.138
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FdDwIHB1cCARdaE1JfXkIDVlAWGgEWSVcTWUBcAwYVBhg%3D%3Fed%3D2560#Thailand%7C420.32
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1ZTDggCAlUFBhdaE1JfXkIDVlAWGgEWSVcTWUBcAwQaCxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A8%7CThailand%7C280.50%7C%E8%90%BD%E5%9C%B0%3A171.5.189.11
  ```

</details>

<details>
<summary>United States —— 6 个有效节点（最快 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1ZcCAIEAloCARdaE1JfXkIDVlAWGgEWSVcTWUBcAwUYBBg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A6%7CUnited%20States%7C262.97%7C%E8%90%BD%E5%9C%B0%3A66.8.236.243
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tUCQkFDVYBARdaE1JfXkIDVlAWGgEWSVcTWUBcAwgZAxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A10%7CUnited%20States%7C149.88%7C%E8%90%BD%E5%9C%B0%3A47.158.154.33
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tXCQUHAlYMAxdaE1JfXkIDVlAWGgEWSVcTWUBcAwIYChg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A5%7CUnited%20States%7C111.70%7C%E8%90%BD%E5%9C%B0%3A47.195.203.102
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1dRDAcGAlENBBdaE1JfXkIDVlAWGgEWSVcTWUBcAwgZAxg%3D%3Fed%3D2560#United%20States%7C82.89
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1RcCggHBVcFBRdaE1JfXkIDVlAWGgEWSVcTWUBcAwMVBRg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CUnited%20States%7C68.28%7C%E8%90%BD%E5%9C%B0%3A46.110.67.14
  ```

</details>

<details>
<summary>Canada —— 2 个有效节点（全部 2 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1dVAQkEBlIADRdaE1JfXkIDVlAWGgEWSVcTWUBcAwkVCxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CCanada%7C151.81%7C%E8%90%BD%E5%9C%B0%3A142.181.30.91
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FcCQIGBlAFDBdaE1JfXkIDVlAWGgEWSVcTWUBcAwkUBRg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A7%7CCanada%7C148.49%7C%E8%90%BD%E5%9C%B0%3A142.126.218.162
  ```

</details>

<details>
<summary>France —— 2 个有效节点（全部 2 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FSDwEAAVMMBRdaE1JfXkIDVlAWGgEWSVcTWUBcAwgcBBg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CFrance%7C147.47%7C%E8%90%BD%E5%9C%B0%3A82.67.7.224
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBYPVAIXS15ZGw1FUVdSFBlfXEEPFBcSV19AGwJYFFAb%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A8%7CFrance%7C112.14%7C%E8%90%BD%E5%9C%B0%3A45.152.19.83
  ```

</details>

<details>
<summary>Ukraine —— 2 个有效节点（全部 2 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FWCgEFBlMFARdaE1JfXkIDVlAWGgEWSVcTWUBcAwgYChg%3D%3Fed%3D2560#Ukraine%7C99.91
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1ZcAAcOBVoEBRdaE1JfXkIDVlAWGgEWSVcTWUBcAwIaBxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A6%7CUkraine%7C31.01%7C%E8%90%BD%E5%9C%B0%3A109.254.15.176
  ```

</details>

<details>
<summary>Australia —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FdAAgEA1ACBxdaE1JfXkIDVlAWGgEWSVcTWUBcAwcbARg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A9%7CAustralia%7C45.39%7C%E8%90%BD%E5%9C%B0%3A101.185.28.157
  ```

</details>

<details>
<summary>Belarus —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1BVCgYODFQGBhdaE1JfXkIDVlAWGgEWSVcTWUBcAwMVARg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CBelarus%7C81.31%7C%E8%90%BD%E5%9C%B0%3A46.216.29.128
  ```

</details>

<details>
<summary>Grenada —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEAEIWA4KV1VQWwYbW0lQDVBGF1tITBdOGl1bS0xDF1ZSAU0%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A6%7CGrenada%7C25.72%7C%E8%90%BD%E5%9C%B0%3A74.122.88.200
  ```

</details>

<details>
<summary>India —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1BQAAcGBVIMBRdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A20%7CIndia%7C174.73%7C%E8%90%BD%E5%9C%B0%3A103.172.220.133
  ```

</details>

<details>
<summary>Italy —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1BcAQYEA1YNABdaE1JfXkIDVlAWGgEWSVcTWUBcAwcfARg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A53%7CItaly%7C13.56%7C%E8%90%BD%E5%9C%B0%3A45.89.183.66
  ```

</details>

<details>
<summary>Latvia —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tTCQMHAFAHBBdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E6%9C%BA%E6%88%BF%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A54%7CLatvia%7C31.66%7C%E8%90%BD%E5%9C%B0%3A109.248.151.118
  ```

</details>

<details>
<summary>Lithuania —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1ZWAAkHAVIMBxdaE1JfXkIDVlAWGgEWSVcTWUBcAwkaBhg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CLithuania%7C193.35%7C%E8%90%BD%E5%9C%B0%3A77.79.18.229
  ```

</details>

<details>
<summary>Mexico —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FRDwMEBVEMAxdaE1JfXkIDVlAWGgEWSVcTWUBcAwQcABg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A5%7CMexico%7C131.52%7C%E8%90%BD%E5%9C%B0%3A177.239.89.181
  ```

</details>

<details>
<summary>Saudi Arabia —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEAMIVwRLVkFSWwVCGldQFxUdG0VCSkFAAhQNC0U%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A8%7CSaudi%20Arabia%7C36.51%7C%E8%90%BD%E5%9C%B0%3A188.54.50.0
  ```

</details>
<!-- END:TESTED -->

---

## ⭐ 重点速览

| 项目 | 说明 |
|---|---|
| 数据来源 | `http://www.vpngate.net/api/iphone/`（VPNGate 官方实时接口） |
| 原始库 | `vpngate.csv` —— 全部采集节点（只增不减，每周用有效库覆盖清理一次） |
| 全量列表 | `vpngate.txt` —— 原始库全部节点的 VLESS 链接（未经检测），检测的输入 |
| 有效库 | `vpngate_tested.csv` —— xray 实测有效的节点 |
| 订阅文件 | `vpngate-v2ray.txt`（VLESS ws）/ `vpngate-clash.yaml`（Clash）/ `vpngate-xhttp.txt`（VLESS ws，沿用旧文件名），均由有效库生成 |
| 入口地址 | `vpngate-entry.pages.dev:443`（VLESS 链接中的 `@` 后地址） |
| 更新频率 | **每 3 小时**：抓取增量 + 检测有效性 + 重建订阅（由 GitHub Actions 定时触发 `sync.yml`） |
| 每周清理 | **每 7 天**用有效库覆盖原始库，防止无效节点越积越多 |
| 转换原理 | 见 [`vpngate.md`](vpngate.md)（模板拆解、fdip 路径方案详解） |

---

## 📁 文件说明

| 文件 | 说明 |
|---|---|
| `vpngate.csv` | 原始库：全部采集节点，`Country,Hostname,IP,Speed_Mbps,TCP_Port`，只增不减 |
| `vpngate.txt` | 原始库全量链接列表：VLESS 链接每行一条（未经检测），每次检测的输入 |
| `vpngate_tested.csv` | 有效库：xray 实测有效的节点（全量重写）；比原始库多 `IsResidential` / `FraudScore` / `ExitIP` 三列（经节点请求 `my.ippure.com/v1/info` 采集的画像） |
| `vpngate-v2ray.txt` | v2rayN 系订阅：VLESS + WebSocket 分享链接，每行一条（由有效库生成） |
| `vpngate-clash.yaml` | Clash 系订阅：完整 YAML 配置 —— **含国内外分流**（私有网段 + `GEOIP,CN` 直连，其余走代理）、**两个代理组**（手动选择，含 `DIRECT`；`url-test` 自动测速）、**DNS 段**（fake-ip + 国内优先解析）；由有效库生成，可直接作为订阅链接 |
| `vpngate-xhttp.txt` | VLESS + WebSocket 订阅：与 `vpngate-v2ray.txt` 同内容，沿用旧文件名（历史曾为 XHTTP，2026-10-27 起改为 ws） |
| `vpngate-daily.py` | 主脚本：抓取 API → 过滤 TCP 中继 → 增量写原始库；内含订阅生成函数 |
| `vpngate.md` | **转换原理详解**：API 字段、过滤规则、VLESS 模板、`fdip=sstp://…` 路径方案、备注格式 |
| `scripts/test_nodes.py` | 有效性检测脚本：xray 实测每条链接 → 经节点采集 IP 画像（家宽/机房、纯净度、落地 IP）→ 写有效库 → 重建订阅（不碰原始库） |
| `scripts/build_xhttp.py` | 由有效库生成 `vpngate-xhttp.txt`（VLESS + ws，复用统一链接模板） |
| `scripts/sstp_check.py` | 轻量节点探测：直接对节点做 SSTP 握手（纯标准库，无需 xray），用于体检/排查 |
| `scripts/gen_readme.py` | 统计脚本：把总节点、有效节点与各国最快链接写回本文件的自动区块 |
| `.github/workflows/sync.yml` | 主工作流：每 3 小时「抓取 + 检测 + 重建订阅 + 提交」（由 GitHub Actions 定时触发） |
| `.github/workflows/prune.yml` | 每周用有效库覆盖清理原始库工作流 |
| `vpngate-fetch.log` | 抓取运行日志 |

---

## 🔗 VLESS 链接结构（核心原理）

每条链接形如（已解码示意）：

```text
vless://<UUID>@vpngate-entry.pages.dev:443?encryption=none&security=tls
  &sni=snippet.edgeoneai.cc.cd&fp=chrome&alpn=h3,h2&type=ws
  &host=snippet.edgeoneai.cc.cd
  &path=/fdip=sstp://vpn:vpn@vpn228702251.opengw.net:1587?ed=2560
  #家宽|纯净度:7|Japan|241.51|落地:219.100.37.15
```

**两段式设计**，重点理解：

1. **入口（固定）**：`vpngate-entry.pages.dev:443` —— VLESS + TLS + WebSocket 接入点；
   SNI/Host 为 `snippet.edgeoneai.cc.cd`，TLS 指纹伪装 chrome。
2. **出口（每行不同）**：`path` 中的
   `/fdip=sstp://vpn:vpn@{hostname}:{tcp_port}?ed=2560` —— 入口收到连接后，
   用 **SSTP 协议**（账号 `vpn`/`vpn`）拨号到对应的 VPNGate 志愿者节点，
   再把流量桥接回去。

**备注（客户端里显示的节点名）**分两种：

| 情况 | 格式 | 示例 |
|---|---|---|
| 有效节点且画像数据齐全 | `{家宽\|机房}\|纯净度:{fraudScore}\|{国家}\|{速度}\|落地:{ip}` | `家宽\|纯净度:7\|Japan\|241.51\|落地:219.100.37.15` |
| 无画像数据（原始库，或采集失败/触发人机验证） | `{国家}\|{速度}` | `Japan\|241.51` |

- `家宽` / `机房` 由 `isResidential` 决定（`true` = 家宽，`false` = 机房）；
- `纯净度` 取接口返回的 `fraudScore`（越低越干净）；
- `落地` 是经该节点出口查到的公网 IP，可能是 IPv4 或 IPv6；
- `速度` 取 `vpngate.csv` 的 `Speed_Mbps`。

> 完整拆解见 [`vpngate.md`](vpngate.md)。

## 📲 使用方法

1. 复制上方"📡 订阅链接"中对应客户端的链接，填入客户端的订阅设置并更新；
   或打开 `vpngate-v2ray.txt` 复制单条链接粘贴导入（v2rayN 支持从剪贴板导入）；
2. 连接即可。建议在客户端中按延迟排序，优先选择速度快、延迟低的节点。

## 🔄 自动更新机制

数据分三层流转：**原始库 → 有效库 → 订阅文件**。

**主流水线 `.github/workflows/sync.yml`** —— 由 **GitHub Actions** 每 3 小时定时自动运行
（GitHub 原生 `schedule` 定时触发，也可在 Actions 页面手动触发 `workflow_dispatch`；
`schedule` 为 best-effort，高负载时可能延迟）。单次运行依次执行：

1. **抓取更新**：拉取官方 API，只追加新出现的 Hostname 到 `vpngate.csv`（原始库），
   并重建 `vpngate.txt`（全量 VLESS 链接列表）；
2. **检测有效性**：安装最新 xray 内核，逐个实测 `vpngate.txt` 中的链接
   （为每条生成最小配置：socks 入站 + vless 出站），经 SOCKS5 请求
   `https://www.google.com/generate_204`，2xx/3xx 视为有效；
   有效节点写入 `vpngate_tested.csv`（有效库，全量重写），并由有效库重建
   `vpngate-v2ray.txt`、`vpngate-clash.yaml` 与 `vpngate-xhttp.txt`；
   **全程不修改 `vpngate.csv`**，防止网络波动误删原始数据；
   **安全护栏**：检测前先确认入口可达，有效比例低于 20% 视为系统性故障，自动中止且不写文件；
3. **更新 README**：把原始库摘要、有效节点统计与各国最快链接写回本文件「数据快照」区块；
4. **提交并推送**：一次性提交全部产物。
- **检测强制走落地**：入口（Cloudflare Worker）默认会先尝试**直连**目标，
  只有直连失败才回落到 SSTP 节点；而 `google.com:443` 从入口必然直连成功，
  那样测出来的是入口而不是节点（会出现"100% 有效"的假象）。
  因此检测时会在链接的 `path` 后追加 `global=1` 强制入口走 SSTP 落地
  （见 `scripts/test_nodes.py` 的 `FORCE_GLOBAL`），实测有效比例约 45%~55%。
- **每周清理**（`prune.yml`，每周日 04:00 UTC）：用 `vpngate_tested.csv`
  覆盖 `vpngate.csv`，清除累积的下线节点，防止原始库无限膨胀。
- 公开仓库的计划任务在 **60 天无提交时会被 GitHub 自动暂停**，
  本仓库每 3 小时都有提交，因此不会触发该限制。

## ✅ 合规说明（GitHub 使用政策评估）

- 本仓库的 Actions 用途：① 定时读取**公开 API** 并提交数据文件；
  ② 以 xray 作**客户端**进行连通性测试（等价于 CI 集成测试）。
- 不挖矿、不发送垃圾流量、不对外提供代理服务、不做端口扫描，
  单次检测约十几分钟、并发适度，符合 GitHub 可接受使用政策与
  Actions 使用条款。
- 若未来 GitHub 调整政策或仓库收到警告，应优先降级检测频率
  （如改为纯 TCP 连通性检测），必要时暂停 `sync.yml`。

## ⚠️ 风险提示

1. **入口依赖第三方 CDN**：入口 `vpngate-entry.pages.dev`（SNI/Host
   `snippet.edgeoneai.cc.cd`）为第三方 CDN 转发服务，存在服务中断、封禁或
   条款限制风险（2026-10-24 ~ 10-27 曾因旧入口宕机导致订阅停更三天），请自行评估。
2. **节点为志愿者提供**：VPNGate 中继由全球志愿者运行，随时上下线，
   且流量经过第三方节点，**不要传输敏感信息**。
3. **异常节点**：`_unregistered_vpn335506854.opengw.net` 为全表唯一非标准注册
   格式主机名，来源可疑、速度极低（0.99 Mbps），建议不要使用。
4. 各国家/地区对 VPN 的法律规定不同，请遵守当地法律法规。

---

*数据来源：[VPNGate](https://www.vpngate.net/)（筑波大学 SoftEther VPN 项目）。
本仓库仅做公开数据的自动化整理与格式转换。*
