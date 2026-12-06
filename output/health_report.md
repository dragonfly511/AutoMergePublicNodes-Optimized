# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-06 20:07:55 |
| 运行耗时 | 433.8s |
| 订阅源总数 | 108 |
| 健康订阅源 | 86 |
| 原始节点 | 124224 |
| 去重后节点 | 59337 |
| TCP 可达 | 3000 |
| 真实可用 | 85 |
| Verified 输出 | 85 |
| Global 输出 | 85 |
| All 输出 | 59337 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 6.0 |
| geo | 1.2 |
| tcp | 197.9 |
| probe | 109.6 |
| real_test | 65.1 |
| china_check | 30.8 |
| write_verified | 0.0 |
| generate | 23.1 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73084 |
| vmess | 21377 |
| shadowsocks | 14581 |
| trojan | 11292 |
| hysteria2 | 2962 |
| tuic | 290 |
| shadowsocksr | 247 |
| http | 144 |
| socks | 142 |
| anytls | 57 |
| hysteria | 48 |

## 评分权重

| 因子 | 权重 |
| --- | --- |
| latency | 25.0 |
| jitter | 15.0 |
| tcp | 10.0 |
| speed | 10.0 |
| fingerprint_resistance | 5.0 |
| protocol_history | 15.0 |
| source_history | 20.0 |

## Top 节点评分

| 评分 | 协议 | 延迟(ms) | 抖动(ms) | 延迟分 | 抖动分 | TCP分 | 协议历史分 | 来源历史分 | 来源 | 服务器 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 79.38 | shadowsocks | 199.1 | 485.9 | 23.17 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 108.181.9.202 |
| 79.07 | shadowsocks | 212.5 | 529.9 | 22.86 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 173.244.56.6 |
| 79.04 | shadowsocks | 213.7 | 532.9 | 22.83 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 173.244.56.9 |
| 78.9 | shadowsocks | 198.2 | 533.7 | 23.19 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 95.215.201.18 |
| 78.56 | shadowsocks | 213.0 | 498.7 | 22.85 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 169.197.142.68 |
| 78.55 | shadowsocks | 213.4 | 481.3 | 22.84 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 137.184.89.151 |
| 74.59 | http | 221.4 | 534.1 | 22.65 | 0.0 | 0.0 | 14.58 | 19.86 | ermaozi | 172.64.69.89 |
| 74.26 | hysteria2 | 287.1 | 688.8 | 21.13 | 0.0 | 7.84 | 12.86 | 17.94 | dragon | 172.87.24.53 |
| 72.53 | shadowsocks | 257.5 | 703.8 | 21.82 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 23.150.152.38 |
| 70.46 | shadowsocks | 252.7 | 567.0 | 21.93 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 38.143.66.146 |
| 70.34 | http | 216.5 | 496.3 | 22.77 | 0.0 | 0.0 | 14.58 | 19.86 | ermaozi | 172.64.68.89 |
| 69.27 | shadowsocks | 400.2 | 701.8 | 18.51 | 0.0 | 9.47 | 12.27 | 17.94 | dragon | 193.151.160.18 |
| 69.09 | shadowsocks | 395.8 | 696.9 | 18.62 | 0.0 | 9.47 | 12.27 | 17.94 | dragon | 193.151.160.9 |
| 69.08 | shadowsocks | 407.1 | 686.9 | 18.35 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 45.86.51.18 |
| 68.74 | shadowsocks | 408.2 | 687.3 | 18.33 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 185.230.230.18 |
| 68.53 | shadowsocks | 467.8 | 1097.3 | 16.95 | 0.0 | 10.0 | 12.27 | 17.94 | dragon | 38.22.17.129 |
| 68.5 | shadowsocks | 422.0 | 691.8 | 18.01 | 0.0 | 9.52 | 12.27 | 17.94 | dragon | 38.91.107.188 |
| 68.41 | shadowsocks | 432.0 | 973.5 | 17.78 | 0.0 | 9.52 | 12.27 | 17.94 | dragon | 162.251.62.31 |
| 68.06 | shadowsocks | 333.7 | 726.9 | 20.05 | 0.0 | 6.22 | 12.27 | 17.94 | dragon | 185.215.132.18 |
| 67.8 | shadowsocks | 464.2 | 1098.7 | 17.03 | 0.0 | 9.54 | 12.27 | 17.94 | dragon | 38.22.17.219 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.981 | 1.0 | 25 | 441 | prefer |
| dragon | 0.815 | 0.737 | 266 | 45152 | prefer |
| Surfboard-tg-mixed | 0.335 | 1.0 | 1 | 8516 | observe |
| tg-oneclickvpnkeys | 0.314 | 1.0 | 2 | 74 | observe |
| ermaozi-get_subscribe | 0.27 | 1.0 | 1 | 379 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4731 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11987 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5418 | observe |
| barry-far-vless | 0.255 | None | 0 | 5546 | observe |
| mheidari-all | 0.255 | None | 0 | 14917 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.246 | None | 0 | 1781 | observe |
| Au1rxx-clash | 0.246 | None | 0 | 1781 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 52 |
| speed | TimeoutError | - | 5 |
| speed | status | 403 | 4 |
| 204 | ProxyError | - | 3 |
| cn-block | ClientOSError | - | 3 |
| 204 | TimeoutError | - | 1 |
| geo | TimeoutError | - | 1 |
| geo | ClientOSError | - | 1 |
| 204 | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 86 | 85 | - |
| global | False | 89 | 85 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
