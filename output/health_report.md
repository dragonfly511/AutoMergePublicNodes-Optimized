# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-03 06:41:05 |
| 运行耗时 | 403.9s |
| 订阅源总数 | 108 |
| 健康订阅源 | 85 |
| 原始节点 | 123911 |
| 去重后节点 | 59639 |
| TCP 可达 | 3000 |
| 真实可用 | 81 |
| Verified 输出 | 81 |
| Global 输出 | 82 |
| All 输出 | 59639 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 5.3 |
| geo | 1.5 |
| tcp | 183.9 |
| probe | 108.6 |
| real_test | 56.5 |
| china_check | 30.0 |
| write_verified | 0.0 |
| generate | 18.2 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 74671 |
| vmess | 20404 |
| shadowsocks | 14233 |
| trojan | 10776 |
| hysteria2 | 2916 |
| tuic | 286 |
| shadowsocksr | 214 |
| http | 158 |
| socks | 147 |
| anytls | 59 |
| hysteria | 47 |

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
| 80.57 | shadowsocks | 244.9 | 674.3 | 22.11 | 0.0 | 10.0 | 13.44 | 19.02 | dragon | 37.19.198.236 |
| 79.54 | shadowsocks | 289.2 | 721.3 | 21.08 | 0.0 | 10.0 | 13.44 | 19.02 | dragon | 38.99.82.34 |
| 79.29 | shadowsocks | 278.5 | 734.6 | 21.33 | 0.0 | 10.0 | 13.44 | 19.02 | dragon | 149.40.57.133 |
| 77.29 | shadowsocks | 225.6 | 649.6 | 22.55 | 0.0 | 6.78 | 13.44 | 19.02 | dragon | 172.111.38.72 |
| 76.9 | shadowsocks | 249.1 | 611.1 | 22.01 | 0.0 | 7.04 | 13.44 | 19.02 | dragon | 38.128.66.32 |
| 76.67 | shadowsocks | 303.3 | 740.6 | 20.76 | 0.0 | 8.55 | 13.44 | 19.02 | dragon | 51.222.136.236 |
| 76.08 | shadowsocks | 288.3 | 736.5 | 21.1 | 0.0 | 7.02 | 13.44 | 19.02 | dragon | 169.197.140.247 |
| 75.66 | shadowsocks | 278.2 | 679.9 | 21.34 | 0.0 | 7.01 | 13.44 | 19.02 | dragon | 67.220.73.178 |
| 75.02 | hysteria2 | 232.4 | 642.8 | 22.4 | 0.0 | 1.21 | 13.39 | 19.02 | dragon | 206.189.229.48 |
| 75.02 | shadowsocks | 337.0 | 876.6 | 19.98 | 0.0 | 7.08 | 13.44 | 19.02 | dragon | 185.215.132.9 |
| 75.01 | shadowsocks | 335.7 | 863.3 | 20.01 | 0.0 | 7.04 | 13.44 | 19.02 | dragon | 216.106.178.169 |
| 74.97 | shadowsocks | 358.7 | 909.4 | 19.47 | 0.0 | 7.04 | 13.44 | 19.02 | dragon | 67.220.73.247 |
| 74.51 | shadowsocks | 359.6 | 933.2 | 19.45 | 0.0 | 7.1 | 13.44 | 19.02 | dragon | 38.121.43.231 |
| 74.4 | shadowsocks | 284.5 | 810.6 | 21.19 | 0.0 | 7.25 | 13.44 | 19.02 | dragon | 40.160.86.43 |
| 74.26 | shadowsocks | 283.3 | 750.2 | 21.22 | 0.0 | 7.08 | 13.44 | 19.02 | dragon | 149.40.57.134 |
| 74.11 | shadowsocks | 373.0 | 968.2 | 19.14 | 0.0 | 7.01 | 13.44 | 19.02 | dragon | 66.163.125.120 |
| 74.05 | shadowsocks | 325.5 | 834.7 | 20.24 | 0.0 | 8.3 | 13.44 | 19.02 | dragon | 172.111.36.123 |
| 74.01 | shadowsocks | 319.4 | 874.5 | 20.38 | 0.0 | 5.67 | 13.44 | 19.02 | dragon | 15.204.246.108 |
| 73.93 | shadowsocks | 255.5 | 636.5 | 21.86 | 0.0 | 7.11 | 13.44 | 19.02 | dragon | 38.121.43.18 |
| 73.86 | shadowsocks | 373.6 | 1027.7 | 19.13 | 0.0 | 6.77 | 13.44 | 19.02 | dragon | 15.204.233.41 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.969 | 0.973 | 37 | 506 | prefer |
| dragon | 0.903 | 0.825 | 325 | 45407 | prefer |
| mheidari-all | 0.335 | 1.0 | 1 | 14961 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4718 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11779 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8004 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5494 | observe |
| barry-far-vless | 0.255 | None | 0 | 5767 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4461 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.245 | None | 0 | 1750 | observe |
| Au1rxx-clash | 0.245 | None | 0 | 1750 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 41 |
| geo | ClientOSError | - | 6 |
| speed | TimeoutError | - | 4 |
| cn-block | ClientOSError | - | 3 |
| speed | ClientOSError | - | 3 |
| speed | ProxyError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 79 | 81 | - |
| global | False | 80 | 82 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
