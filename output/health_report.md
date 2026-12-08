# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-08 17:58:40 |
| 运行耗时 | 437.5s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 123979 |
| 去重后节点 | 59595 |
| TCP 可达 | 3000 |
| 真实可用 | 62 |
| Verified 输出 | 62 |
| Global 输出 | 63 |
| All 输出 | 59595 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 9.0 |
| geo | 1.6 |
| tcp | 200.5 |
| probe | 112.1 |
| real_test | 52.6 |
| china_check | 31.1 |
| write_verified | 0.0 |
| generate | 30.6 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73506 |
| vmess | 21804 |
| shadowsocks | 13901 |
| trojan | 11611 |
| hysteria2 | 2536 |
| shadowsocksr | 210 |
| http | 136 |
| socks | 134 |
| anytls | 69 |
| hysteria | 37 |
| tuic | 35 |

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
| 78.54 | shadowsocks | 282.3 | 631.0 | 21.24 | 0.0 | 9.83 | 13.79 | 19.94 | dragon | 108.181.88.2 |
| 77.88 | shadowsocks | 225.7 | 562.6 | 22.55 | 0.0 | 5.6 | 13.79 | 19.94 | dragon | 173.244.56.6 |
| 77.59 | shadowsocks | 247.6 | 580.2 | 22.05 | 0.0 | 9.83 | 13.79 | 19.94 | dragon | 137.184.89.151 |
| 77.54 | shadowsocks | 240.5 | 607.6 | 22.21 | 0.0 | 5.6 | 13.79 | 19.94 | dragon | 173.244.56.9 |
| 76.85 | shadowsocks | 205.6 | 539.8 | 23.02 | 0.0 | 5.6 | 13.79 | 19.94 | dragon | 23.150.152.38 |
| 75.96 | shadowsocks | 302.0 | 653.0 | 20.79 | 0.0 | 9.7 | 13.79 | 19.94 | dragon | 216.106.178.169 |
| 75.12 | shadowsocks | 320.3 | 779.2 | 20.36 | 0.0 | 5.53 | 13.79 | 19.94 | dragon | 169.197.142.68 |
| 74.8 | trojan | 195.4 | 492.0 | 23.25 | 0.0 | 8.4 | 10.71 | 19.94 | dragon | 176.122.173.224 |
| 73.62 | shadowsocks | 203.4 | 538.7 | 23.07 | 0.0 | 5.61 | 13.79 | 19.94 | dragon | 95.215.201.18 |
| 73.18 | shadowsocks | 369.6 | 713.8 | 19.22 | 0.0 | 9.7 | 13.79 | 19.94 | dragon | 67.220.73.247 |
| 72.0 | shadowsocks | 237.8 | 607.5 | 22.27 | 0.0 | 0.0 | 13.79 | 19.94 | dragon | 108.181.9.202 |
| 71.77 | vless | 233.8 | 562.4 | 22.37 | 0.0 | 10.0 | 5.0 | 19.94 | dragon | 18.144.176.31 |
| 71.07 | http | 333.3 | 833.7 | 20.06 | 0.0 | 0.0 | 14.17 | 19.34 | ermaozi | 172.64.69.89 |
| 70.6 | hysteria2 | 224.2 | 510.9 | 22.59 | 0.0 | 0.0 | 14.17 | 19.94 | dragon | 179.254.186.152 |
| 70.39 | shadowsocks | 328.4 | 709.5 | 20.18 | 0.0 | 5.4 | 13.79 | 19.94 | dragon | 185.215.132.18 |
| 70.36 | vless | 317.8 | 816.9 | 20.42 | 0.0 | 10.0 | 5.0 | 19.94 | dragon | 192.255.149.219 |
| 69.93 | shadowsocks | 362.3 | 827.5 | 19.39 | 0.0 | 9.65 | 13.79 | 19.94 | dragon | 38.64.138.135 |
| 69.79 | hysteria2 | 415.9 | 237.0 | 18.15 | 6.11 | 0.0 | 14.17 | 19.94 | dragon | 66.90.116.144 |
| 69.0 | shadowsocks | 355.4 | 762.2 | 19.55 | 0.0 | 5.29 | 13.79 | 19.94 | dragon | 185.230.230.18 |
| 68.29 | hysteria2 | 277.7 | 758.3 | 21.35 | 0.0 | 0.0 | 14.17 | 19.94 | dragon | 64.83.0.161 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.87 | 1.0 | 17 | 384 | prefer |
| dragon | 0.79 | 0.711 | 291 | 44807 | prefer |
| mheidari-all | 0.335 | 1.0 | 1 | 15261 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4804 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3999 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12257 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8334 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5244 | observe |
| barry-far-vless | 0.255 | None | 0 | 5458 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4516 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.244 | None | 0 | 1737 | observe |
| Au1rxx-clash | 0.244 | None | 0 | 1737 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 68 |
| speed | TimeoutError | - | 6 |
| 204 | TimeoutError | - | 4 |
| cn-block | ClientOSError | - | 3 |
| 204 | ProxyError | - | 2 |
| geo | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 114 | 62 | - |
| global | False | 114 | 63 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
