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
> 更新时间：2026-12-23 18:41 UTC ｜ 原始库累计 **1138** 个节点，覆盖 **35** 个国家/地区
<!-- END:TOTAL -->

### 有效节点（每 3 小时检测后更新）

<!-- BEGIN:TESTED -->
> 检测时间：2026-12-23 18:41 UTC ｜ 实测有效 **470** 个节点，覆盖 **23** 个国家/地区，平均速度 **272 Mbps**

#### 各国有效节点数

| 国家/地区 | 有效节点 | 平均速度 | 最高速度 |
|---|---:|---:|---:|
| Japan | 248 | 350 Mbps | 4232 Mbps |
| Korea Republic of | 158 | 207 Mbps | 821 Mbps |
| Russian Federation | 31 | 102 Mbps | 329 Mbps |
| Viet Nam | 6 | 99 Mbps | 159 Mbps |
| United States | 5 | 129 Mbps | 360 Mbps |
| Thailand | 3 | 409 Mbps | 486 Mbps |
| Canada | 2 | 78 Mbps | 138 Mbps |
| Hong Kong | 2 | 224 Mbps | 431 Mbps |
| Australia | 1 | 45 Mbps | 45 Mbps |
| Brazil | 1 | 95 Mbps | 95 Mbps |
| Bulgaria | 1 | 62 Mbps | 62 Mbps |
| Denmark | 1 | 5 Mbps | 5 Mbps |
| France | 1 | 112 Mbps | 112 Mbps |
| India | 1 | 175 Mbps | 175 Mbps |
| Italy | 1 | 14 Mbps | 14 Mbps |
| Latvia | 1 | 32 Mbps | 32 Mbps |
| Lithuania | 1 | 193 Mbps | 193 Mbps |
| Mexico | 1 | 310 Mbps | 310 Mbps |
| Norway | 1 | 135 Mbps | 135 Mbps |
| Portugal | 1 | 162 Mbps | 162 Mbps |
| Singapore | 1 | 370 Mbps | 370 Mbps |
| Taiwan | 1 | 416 Mbps | 416 Mbps |
| Ukraine | 1 | 27 Mbps | 27 Mbps |

#### 各国最快的链接（每国最多 5 条，不足则全部列出）

<details>
<summary>Japan —— 248 个有效节点（最快 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tSDQIBAlABBBdaE1JfXkIDVlAWGgEWSVcTWUBcAwYcBxg%3D%3Fed%3D2560#Japan%7C4232.31
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1ZUDgcOBVcFBhdaE1JfXkIDVlAWGgEWSVcTWUBcAwQbAxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A6%7CJapan%7C4092.69%7C%E8%90%BD%E5%9C%B0%3A118.156.174.68
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1BcCgkHB1AGARdaE1JfXkIDVlAWGgEWSVcTWUBcAwkdChg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A7%7CJapan%7C2293.70%7C%E8%90%BD%E5%9C%B0%3A14.132.22.164
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1dVCQQEAFoGAhdaE1JfXkIDVlAWGgEWSVcTWUBcAwkcBBg%3D%3Fed%3D2560#%E6%9C%BA%E6%88%BF%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A19%7CJapan%7C1543.70%7C%E8%90%BD%E5%9C%B0%3A36.12.244.203
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1BUCgAEA1EAAxdaE1JfXkIDVlAWGgEWSVcTWUBcAwIYARg%3D%3Fed%3D2560#Japan%7C980.47
  ```

</details>

<details>
<summary>Korea Republic of —— 158 个有效节点（最快 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JUCwEPAFEFBhdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A6%7CKorea%20Republic%20of%7C820.91%7C%E8%90%BD%E5%9C%B0%3A58.120.95.244
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1dVDAgHAlICAhdaE1JfXkIDVlAWGgEWSVcTWUBcAwMVBRg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CKorea%20Republic%20of%7C783.50%7C%E8%90%BD%E5%9C%B0%3A119.195.163.98
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1VcCgYBBFoNABdaE1JfXkIDVlAWGgEWSVcTWUBcAwMfABg%3D%3Fed%3D2560#%E6%9C%BA%E6%88%BF%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A9%7CKorea%20Republic%20of%7C782.30%7C%E8%90%BD%E5%9C%B0%3A14.32.102.124
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JSDwUABlANARdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A7%7CKorea%20Republic%20of%7C782.13%7C%E8%90%BD%E5%9C%B0%3A124.80.212.79
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tQAQMHDFAMBxdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A6%7CKorea%20Republic%20of%7C765.11%7C%E8%90%BD%E5%9C%B0%3A14.51.46.88
  ```

</details>

<details>
<summary>Russian Federation —— 31 个有效节点（最快 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1BcDggCAFoCAhdaE1JfXkIDVlAWGgEWSVcTWUBcAwkeChg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A7%7CRussian%20Federation%7C329.47%7C%E8%90%BD%E5%9C%B0%3A5.143.57.29
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1BQCgADA1AGBhdaE1JfXkIDVlAWGgEWSVcTWUBcAwkUBxg%3D%3Fed%3D2560#Russian%20Federation%7C318.23
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tSDAQFA1UBAxdaE1JfXkIDVlAWGgEWSVcTWUBcAwIUABg%3D%3Fed%3D2560#Russian%20Federation%7C238.68
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1pSDwIHAlcABRdaE1JfXkIDVlAWGgEWSVcTWUBcAwkaBBg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A4%7CRussian%20Federation%7C191.04%7C%E8%90%BD%E5%9C%B0%3A37.21.169.175
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JVCgkEB1cGAxdaE1JfXkIDVlAWGgEWSVcTWUBcAwMZBRg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CRussian%20Federation%7C184.16%7C%E8%90%BD%E5%9C%B0%3A2.63.84.163
  ```

</details>

<details>
<summary>Viet Nam —— 6 个有效节点（最快 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tRCwgGAVIEABdaE1JfXkIDVlAWGgEWSVcTWUBcAwMfCxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A34%7CViet%20Nam%7C158.82%7C%E8%90%BD%E5%9C%B0%3A183.80.218.11
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1pRAAACDVoGBRdaE1JfXkIDVlAWGgEWSVcTWUBcAwYbAhg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CViet%20Nam%7C120.89%7C%E8%90%BD%E5%9C%B0%3A42.118.231.23
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1VTDAACAFcNBhdaE1JfXkIDVlAWGgEWSVcTWUBcAwMeBRg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A34%7CViet%20Nam%7C108.08%7C%E8%90%BD%E5%9C%B0%3A183.80.218.11
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FSAAAOBVADARdaE1JfXkIDVlAWGgEWSVcTWUBcAwkdAxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A34%7CViet%20Nam%7C84.52%7C%E8%90%BD%E5%9C%B0%3A183.80.218.11
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1ZUDwcDB1AFBxdaE1JfXkIDVlAWGgEWSVcTWUBcAwUZChg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A34%7CViet%20Nam%7C84.04%7C%E8%90%BD%E5%9C%B0%3A183.80.218.11
  ```

</details>

<details>
<summary>United States —— 5 个有效节点（全部 5 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tUCQkPAFAFDRdaE1JfXkIDVlAWGgEWSVcTWUBcAwUbBhg%3D%3Fed%3D2560#%E6%9C%BA%E6%88%BF%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A10%7CUnited%20States%7C360.30%7C%E8%90%BD%E5%9C%B0%3A24.160.32.129
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JWCwgDDFYHDRdaE1JfXkIDVlAWGgEWSVcTWUBcAwMYAhg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CUnited%20States%7C159.84%7C%E8%90%BD%E5%9C%B0%3A47.152.34.147
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tXCQUHAlYMAxdaE1JfXkIDVlAWGgEWSVcTWUBcAwIYChg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A5%7CUnited%20States%7C111.70%7C%E8%90%BD%E5%9C%B0%3A47.195.203.102
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1RTCgQCB1QCBhdaE1JfXkIDVlAWGgEWSVcTWUBcAwUUBRg%3D%3Fed%3D2560#%E6%9C%BA%E6%88%BF%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CUnited%20States%7C13.80%7C%E8%90%BD%E5%9C%B0%3A50.24.129.93
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tVCAUOAVAABRdaE1JfXkIDVlAWGgEWSVcTWUBcAwkfCxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A10%7CUnited%20States%7C0.00%7C%E8%90%BD%E5%9C%B0%3A47.188.79.92
  ```

</details>

<details>
<summary>Thailand —— 3 个有效节点（全部 3 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tQDAcPDVcHBhdaE1JfXkIDVlAWGgEWSVcTWUBcAwQfChg%3D%3Fed%3D2560#Thailand%7C486.10
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JXDgQPA1EMBBdaE1JfXkIDVlAWGgEWSVcTWUBcAwcaBRg%3D%3Fed%3D2560#Thailand%7C410.84
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1pRCgcFBlUGBRdaE1JfXkIDVlAWGgEWSVcTWUBcAwkdBxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A35%7CThailand%7C330.75%7C%E8%90%BD%E5%9C%B0%3A183.89.25.39
  ```

</details>

<details>
<summary>Canada —— 2 个有效节点（全部 2 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1dXCAUGA1INAxdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A1%7CCanada%7C138.32%7C%E8%90%BD%E5%9C%B0%3A70.79.246.53
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1dcCAIDDVcCARdaE1JfXkIDVlAWGgEWSVcTWUBcAwYUBRg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A84%7CCanada%7C17.42%7C%E8%90%BD%E5%9C%B0%3A184.68.30.115
  ```

</details>

<details>
<summary>Hong Kong —— 2 个有效节点（全部 2 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JdDgUEBVsEDRdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A9%7CHong%20Kong%7C431.04%7C%E8%90%BD%E5%9C%B0%3A203.218.163.215
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1pdDwYCAFYNABdaE1JfXkIDVlAWGgEWSVcTWUBcAwgYABg%3D%3Fed%3D2560#Hong%20Kong%7C17.73
  ```

</details>

<details>
<summary>Australia —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1pUCAgGB1IBDRdaE1JfXkIDVlAWGgEWSVcTWUBcAwQZBBg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A1%7CAustralia%7C44.65%7C%E8%90%BD%E5%9C%B0%3A121.221.240.58
  ```

</details>

<details>
<summary>Brazil —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JXDgQEDFMBARdaE1JfXkIDVlAWGgEWSVcTWUBcAwUVAhg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A7%7CBrazil%7C94.87%7C%E8%90%BD%E5%9C%B0%3A191.180.167.209
  ```

</details>

<details>
<summary>Bulgaria —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1pdDQACAFsFAxdaE1JfXkIDVlAWGgEWSVcTWUBcAwYdBxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A10%7CBulgaria%7C61.86%7C%E8%90%BD%E5%9C%B0%3A84.238.233.12
  ```

</details>

<details>
<summary>Denmark —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JdDwQGBFUMBRdaE1JfXkIDVlAWGgEWSVcTWUBcAwceCxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A3%7CDenmark%7C4.82%7C%E8%90%BD%E5%9C%B0%3A2.110.193.215
  ```

</details>

<details>
<summary>France —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBYPVAIXS15ZGw1FUVdSFBlfXEEPFBcSV19AGwJYFFAb%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A8%7CFrance%7C112.14%7C%E8%90%BD%E5%9C%B0%3A45.152.19.83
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
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tTCQMHAFAHBBdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E6%9C%BA%E6%88%BF%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A44%7CLatvia%7C31.66%7C%E8%90%BD%E5%9C%B0%3A109.248.151.118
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
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1JQAQMOAlADAhdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A9%7CMexico%7C309.57%7C%E8%90%BD%E5%9C%B0%3A187.138.106.224
  ```

</details>

<details>
<summary>Norway —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FWAAkBA1cAARdaE1JfXkIDVlAWGgEWSVcTWUBcAwgZARg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A2%7CNorway%7C135.00%7C%E8%90%BD%E5%9C%B0%3A81.191.241.27
  ```

</details>

<details>
<summary>Portugal —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1tTDQEHBVMNDBdaE1JfXkIDVlAWGgEWSVcTWUBcAwIVBRg%3D%3Fed%3D2560#Portugal%7C161.64
  ```

</details>

<details>
<summary>Singapore —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1FTDQAEAlcHARdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E6%9C%BA%E6%88%BF%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A42%7CSingapore%7C369.73%7C%E8%90%BD%E5%9C%B0%3A64.120.92.153
  ```

</details>

<details>
<summary>Taiwan —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1VTDgYDA1EFAhdaE1JfXkIDVlAWGgEWSVcTWUBcCwkYTw%3D%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A9%7CTaiwan%7C416.06%7C%E8%90%BD%E5%9C%B0%3A114.43.136.62
  ```

</details>

<details>
<summary>Ukraine —— 1 个有效节点（全部 1 条）</summary>

  ```text
  vless://495c7195-85b8-498a-bf20-2ea9ce9175b5@vpngate-entry.pages.dev:443?encryption=none&security=tls&sni=vpngate-entry.pages.dev&fp=chrome&alpn=h3%2Ch2&type=ws&host=vpngate-entry.pages.dev&path=%2Fvideo%2FTxtBGkdUGw8PS0YWSA8YG00SSBAIU11IEF9DTxMLGx0VRQNGR05aEVMTAxdbSFtAFA9cVksVQwMLVxIXEBMRV1BUCggPAFMBAhdaE1JfXkIDVlAWGgEWSVcTWUBcBwUYBxg%3D%3Fed%3D2560#%E5%AE%B6%E5%AE%BD%7C%E7%BA%AF%E5%87%80%E5%BA%A6%3A2%7CUkraine%7C26.66%7C%E8%90%BD%E5%9C%B0%3A31.43.129.131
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
| 入口地址 | `singgcdn.singgnetworkcdn.com:443`（VLESS 链接中的 `@` 后地址） |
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
vless://<UUID>@singgcdn.singgnetworkcdn.com:443?encryption=none&security=tls
  &sni=snippet.edgeoneai.cc.cd&fp=chrome&alpn=h3,h2&type=ws
  &host=snippet.edgeoneai.cc.cd
  &path=/fdip=sstp://vpn:vpn@vpn228702251.opengw.net:1587?ed=2560
  #家宽|纯净度:7|Japan|241.51|落地:219.100.37.15
```

**两段式设计**，重点理解：

1. **入口（固定）**：`singgcdn.singgnetworkcdn.com:443` —— VLESS + TLS + WebSocket 接入点；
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

1. **入口依赖第三方 CDN**：入口 `singgcdn.singgnetworkcdn.com`（SNI/Host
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
