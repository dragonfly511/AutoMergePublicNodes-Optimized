# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-04 07:45:09 |
| 运行耗时 | 472.2s |
| 订阅源总数 | 108 |
| 健康订阅源 | 85 |
| 原始节点 | 123673 |
| 去重后节点 | 59460 |
| TCP 可达 | 3000 |
| 真实可用 | 79 |
| Verified 输出 | 79 |
| Global 输出 | 83 |
| All 输出 | 59460 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.1 |
| geo | 1.7 |
| tcp | 217.8 |
| probe | 121.0 |
| real_test | 61.2 |
| china_check | 33.7 |
| write_verified | 0.0 |
| generate | 28.6 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73746 |
| vmess | 20733 |
| shadowsocks | 14271 |
| trojan | 10734 |
| hysteria2 | 3263 |
| tuic | 288 |
| shadowsocksr | 211 |
| http | 175 |
| socks | 136 |
| anytls | 58 |
| hysteria | 58 |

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
| 79.71 | hysteria2 | 273.3 | 593.0 | 21.45 | 0.0 | 9.23 | 13.64 | 18.06 | dragon | 23.94.78.254 |
| 76.28 | hysteria2 | 334.1 | 857.3 | 20.04 | 0.0 | 5.64 | 13.64 | 18.06 | dragon | 172.87.24.53 |
| 75.51 | shadowsocks | 270.5 | 632.9 | 21.52 | 0.0 | 7.33 | 13.1 | 18.06 | dragon | 216.106.178.169 |
| 73.99 | shadowsocks | 345.5 | 900.2 | 19.78 | 0.0 | 7.55 | 13.1 | 18.06 | dragon | 38.128.66.32 |
| 73.74 | shadowsocks | 233.9 | 559.0 | 22.36 | 0.0 | 7.44 | 13.1 | 18.06 | dragon | 137.184.89.151 |
| 73.53 | shadowsocks | 359.0 | 934.3 | 19.47 | 0.0 | 7.4 | 13.1 | 18.06 | dragon | 67.220.73.178 |
| 73.19 | hysteria2 | 352.4 | 564.9 | 19.62 | 0.0 | 8.75 | 13.64 | 18.06 | dragon | 66.94.121.46 |
| 73.04 | shadowsocks | 376.9 | 935.1 | 19.05 | 0.0 | 7.26 | 13.1 | 18.06 | dragon | 67.220.73.247 |
| 72.25 | shadowsocks | 267.4 | 561.1 | 21.59 | 0.0 | 7.28 | 13.1 | 18.06 | dragon | 173.244.56.6 |
| 72.25 | shadowsocks | 271.6 | 574.6 | 21.49 | 0.0 | 7.16 | 13.1 | 18.06 | dragon | 173.244.56.9 |
| 72.22 | shadowsocks | 298.4 | 651.4 | 20.87 | 0.0 | 7.26 | 13.1 | 18.06 | dragon | 108.181.88.2 |
| 71.95 | shadowsocks | 273.1 | 575.2 | 21.46 | 0.0 | 7.28 | 13.1 | 18.06 | dragon | 95.215.201.18 |
| 71.61 | http | 314.3 | 748.6 | 20.5 | 0.0 | 0.0 | 14.23 | 19.38 | ermaozi | 172.64.69.89 |
| 71.57 | shadowsocks | 264.5 | 536.2 | 21.66 | 0.0 | 7.09 | 13.1 | 18.06 | dragon | 169.197.142.68 |
| 71.44 | http | 242.5 | 538.4 | 22.17 | 0.0 | 0.0 | 14.23 | 19.38 | ermaozi | 138.199.35.197 |
| 71.31 | shadowsocks | 313.3 | 699.3 | 20.53 | 0.0 | 7.15 | 13.1 | 18.06 | dragon | 38.22.17.129 |
| 70.98 | shadowsocks | 343.2 | 825.6 | 19.83 | 0.0 | 7.27 | 13.1 | 18.06 | dragon | 23.150.152.38 |
| 70.61 | shadowsocks | 330.1 | 721.4 | 20.14 | 0.0 | 6.9 | 13.1 | 18.06 | dragon | 185.230.230.18 |
| 70.57 | shadowsocks | 332.2 | 291.7 | 20.09 | 4.06 | 8.36 | 13.1 | 18.06 | dragon | 168.138.205.100 |
| 70.45 | shadowsocks | 327.1 | 750.2 | 20.21 | 0.0 | 6.86 | 13.1 | 18.06 | dragon | 172.111.38.72 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.834 | 0.755 | 278 | 45596 | prefer |
| ermaozi | 0.75 | 0.744 | 39 | 460 | prefer |
| xiaoji235-airport-v2ray-all | 0.335 | 1.0 | 1 | 6752 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4685 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11979 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8051 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5477 | observe |
| barry-far-vless | 0.255 | None | 0 | 5695 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4457 | observe |
| mheidari-all | 0.255 | None | 0 | 14788 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.243 | None | 0 | 1705 | observe |
| Au1rxx-clash | 0.243 | None | 0 | 1705 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 41 |
| 204 | ProxyError | - | 8 |
| geo | ProxyError | - | 7 |
| speed | TimeoutError | - | 7 |
| cn-block | ClientOSError | - | 4 |
| speed | ProxyError | - | 3 |
| speed | ClientOSError | - | 3 |
| 204 | ClientOSError | - | 2 |
| geo | ClientOSError | - | 1 |
| cn-block | TimeoutError | - | 1 |
| speed | ClientPayloadError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 81 | 79 | - |
| global | False | 82 | 83 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
