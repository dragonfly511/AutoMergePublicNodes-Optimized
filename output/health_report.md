# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-05 06:48:43 |
| 运行耗时 | 474.2s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 123457 |
| 去重后节点 | 59021 |
| TCP 可达 | 3000 |
| 真实可用 | 96 |
| Verified 输出 | 96 |
| Global 输出 | 102 |
| All 输出 | 59021 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.4 |
| geo | 1.7 |
| tcp | 200.4 |
| probe | 121.4 |
| real_test | 79.0 |
| china_check | 32.7 |
| write_verified | 0.0 |
| generate | 30.5 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 72723 |
| vmess | 21744 |
| shadowsocks | 14042 |
| trojan | 10992 |
| hysteria2 | 2974 |
| tuic | 293 |
| shadowsocksr | 249 |
| http | 175 |
| socks | 162 |
| anytls | 57 |
| hysteria | 46 |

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
| 76.97 | hysteria2 | 200.6 | 512.8 | 23.13 | 0.0 | 6.29 | 12.27 | 16.38 | dragon | 172.87.24.53 |
| 76.47 | shadowsocks | 205.6 | 485.8 | 23.02 | 0.0 | 9.99 | 11.08 | 16.38 | dragon | 108.181.9.202 |
| 76.28 | shadowsocks | 192.0 | 496.1 | 23.33 | 0.0 | 9.99 | 11.08 | 16.38 | dragon | 23.150.152.38 |
| 75.92 | hysteria2 | 229.7 | 228.3 | 22.46 | 6.44 | 8.68 | 12.27 | 16.38 | dragon | 209.33.171.73 |
| 75.43 | shadowsocks | 229.2 | 592.7 | 22.47 | 0.0 | 10.0 | 11.08 | 16.38 | dragon | 169.197.142.68 |
| 75.32 | shadowsocks | 234.7 | 545.5 | 22.34 | 0.0 | 9.72 | 11.08 | 16.38 | dragon | 173.244.56.6 |
| 75.24 | shadowsocks | 233.7 | 555.9 | 22.37 | 0.0 | 9.91 | 11.08 | 16.38 | dragon | 95.215.201.18 |
| 74.01 | shadowsocks | 236.0 | 549.0 | 22.31 | 0.0 | 9.94 | 11.08 | 16.38 | dragon | 173.244.56.9 |
| 71.95 | http | 192.6 | 484.7 | 23.32 | 0.0 | 0.0 | 14.21 | 17.42 | ermaozi | 138.199.35.214 |
| 71.88 | http | 195.4 | 491.0 | 23.25 | 0.0 | 0.0 | 14.21 | 17.42 | ermaozi | 138.199.35.208 |
| 71.84 | vless | 196.9 | 494.7 | 23.22 | 0.0 | 8.86 | 9.38 | 16.38 | dragon | 144.34.171.49 |
| 71.78 | http | 199.9 | 506.4 | 23.15 | 0.0 | 0.0 | 14.21 | 17.42 | ermaozi | 138.199.35.198 |
| 71.12 | http | 228.3 | 582.7 | 22.49 | 0.0 | 0.0 | 14.21 | 17.42 | ermaozi | 138.199.35.212 |
| 70.95 | http | 236.0 | 616.1 | 22.32 | 0.0 | 0.0 | 14.21 | 17.42 | ermaozi | 138.199.35.211 |
| 70.8 | http | 199.2 | 506.8 | 23.17 | 0.0 | 0.0 | 14.21 | 17.42 | ermaozi | 138.199.35.219 |
| 70.58 | http | 251.8 | 643.7 | 21.95 | 0.0 | 0.0 | 14.21 | 17.42 | ermaozi | 38.95.111.226 |
| 68.84 | vless | 332.5 | 843.1 | 20.08 | 0.0 | 10.0 | 9.38 | 16.38 | dragon | 172.67.128.201 |
| 68.29 | hysteria2 | 231.6 | 233.1 | 22.42 | 6.26 | 0.0 | 12.27 | 16.38 | dragon | 156.246.93.237 |
| 68.14 | shadowsocks | 342.1 | 651.3 | 19.86 | 0.0 | 9.58 | 11.08 | 16.38 | dragon | 108.181.88.2 |
| 68.09 | http | 194.2 | 462.0 | 23.28 | 0.0 | 0.0 | 14.21 | 17.42 | ermaozi | 172.64.69.89 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.974 | 0.977 | 44 | 428 | prefer |
| dragon | 0.75 | 0.671 | 347 | 45153 | prefer |
| xiaoji235-airport-v2ray-all | 0.335 | 1.0 | 1 | 6752 | observe |
| ripaojiedian-freenode | 0.256 | 1.0 | 1 | 23 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4685 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12003 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8216 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5315 | observe |
| barry-far-vless | 0.255 | None | 0 | 5528 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4437 | observe |
| mheidari-all | 0.255 | None | 0 | 14776 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.244 | None | 0 | 1717 | observe |
| Au1rxx-clash | 0.244 | None | 0 | 1717 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 78 |
| speed | TimeoutError | - | 11 |
| 204 | ProxyError | - | 7 |
| geo | ClientOSError | - | 7 |
| cn-block | TimeoutError | - | 4 |
| cn-block | ClientOSError | - | 3 |
| speed | ClientOSError | - | 3 |
| 204 | ClientOSError | - | 1 |
| 204 | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 13 | 96 | - |
| global | False | 15 | 102 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
