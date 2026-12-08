# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-08 01:39:10 |
| 运行耗时 | 429.7s |
| 订阅源总数 | 108 |
| 健康订阅源 | 86 |
| 原始节点 | 124314 |
| 去重后节点 | 59303 |
| TCP 可达 | 3000 |
| 真实可用 | 114 |
| Verified 输出 | 114 |
| Global 输出 | 114 |
| All 输出 | 59303 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.3 |
| geo | 1.6 |
| tcp | 196.5 |
| probe | 108.3 |
| real_test | 53.2 |
| china_check | 31.0 |
| write_verified | 0.1 |
| generate | 30.8 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 72946 |
| vmess | 21781 |
| shadowsocks | 14706 |
| trojan | 11136 |
| hysteria2 | 2746 |
| tuic | 289 |
| shadowsocksr | 245 |
| http | 181 |
| socks | 143 |
| anytls | 92 |
| hysteria | 49 |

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
| 71.49 | shadowsocks | 239.0 | 670.6 | 22.24 | 0.0 | 3.64 | 12.17 | 17.94 | dragon | 185.230.230.18 |
| 71.46 | shadowsocks | 240.3 | 691.4 | 22.21 | 0.0 | 3.64 | 12.17 | 17.94 | dragon | 45.86.51.18 |
| 71.08 | shadowsocks | 251.3 | 616.8 | 21.96 | 0.0 | 3.51 | 12.17 | 17.94 | dragon | 193.151.163.18 |
| 71.0 | shadowsocks | 278.7 | 693.1 | 21.33 | 0.0 | 3.56 | 12.17 | 17.94 | dragon | 38.99.82.34 |
| 69.93 | shadowsocks | 327.9 | 880.2 | 20.19 | 0.0 | 3.63 | 12.17 | 17.94 | dragon | 108.181.133.138 |
| 69.02 | shadowsocks | 341.3 | 876.9 | 19.88 | 0.0 | 3.03 | 12.17 | 17.94 | dragon | 15.204.247.244 |
| 68.98 | shadowsocks | 363.5 | 961.1 | 19.36 | 0.0 | 4.01 | 12.17 | 17.94 | dragon | 149.40.57.134 |
| 68.94 | shadowsocks | 303.6 | 612.8 | 20.75 | 0.0 | 3.58 | 12.17 | 17.94 | dragon | 172.111.38.72 |
| 68.29 | shadowsocks | 315.0 | 715.9 | 20.49 | 0.0 | 3.12 | 12.17 | 17.94 | dragon | 193.151.160.18 |
| 68.14 | shadowsocks | 303.9 | 747.7 | 20.74 | 0.0 | 2.77 | 12.17 | 17.94 | dragon | 169.197.140.247 |
| 68.08 | http | 265.0 | 712.5 | 21.64 | 0.0 | 0.0 | 13.8 | 18.78 | ermaozi | 172.64.69.89 |
| 68.08 | shadowsocks | 317.3 | 732.1 | 20.43 | 0.0 | 3.15 | 12.17 | 17.94 | dragon | 193.151.160.9 |
| 67.99 | http | 261.8 | 681.3 | 21.72 | 0.0 | 0.0 | 13.8 | 18.78 | ermaozi | 172.64.68.89 |
| 67.98 | shadowsocks | 258.4 | 696.1 | 21.8 | 0.0 | 3.57 | 12.17 | 17.94 | dragon | 15.204.246.132 |
| 67.93 | shadowsocks | 393.1 | 1088.3 | 18.68 | 0.0 | 3.64 | 12.17 | 17.94 | dragon | 40.160.86.43 |
| 67.91 | shadowsocks | 379.7 | 889.2 | 18.99 | 0.0 | 3.53 | 12.17 | 17.94 | dragon | 134.195.198.163 |
| 67.67 | shadowsocks | 352.8 | 917.2 | 19.61 | 0.0 | 2.96 | 12.17 | 17.94 | dragon | 216.106.178.169 |
| 67.66 | shadowsocks | 311.0 | 839.6 | 20.58 | 0.0 | 3.47 | 12.17 | 17.94 | dragon | 15.204.246.111 |
| 67.43 | shadowsocks | 325.5 | 737.8 | 20.24 | 0.0 | 3.32 | 12.17 | 17.94 | dragon | 38.91.107.57 |
| 67.29 | shadowsocks | 376.4 | 932.5 | 19.07 | 0.0 | 3.38 | 12.17 | 17.94 | dragon | 149.40.57.135 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.997 | 0.92 | 349 | 44663 | prefer |
| ermaozi | 0.967 | 0.973 | 37 | 446 | prefer |
| mheidari-all | 0.391 | 1.0 | 2 | 15548 | observe |
| Surfboard-tg-mixed | 0.335 | 1.0 | 1 | 8395 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4750 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3999 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12341 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5364 | observe |
| barry-far-vless | 0.255 | None | 0 | 5572 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4473 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.244 | None | 0 | 1716 | observe |
| Au1rxx-clash | 0.244 | None | 0 | 1716 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 22 |
| speed | TimeoutError | - | 3 |
| geo | ClientOSError | - | 1 |
| 204 | ClientOSError | - | 1 |
| cn-block | ClientOSError | - | 1 |
| speed | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 68 | 114 | - |
| global | False | 70 | 114 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
