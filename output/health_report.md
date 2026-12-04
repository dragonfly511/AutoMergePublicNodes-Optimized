# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-04 20:35:25 |
| 运行耗时 | 382.4s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 123875 |
| 去重后节点 | 59858 |
| TCP 可达 | 3000 |
| 真实可用 | 13 |
| Verified 输出 | 13 |
| Global 输出 | 15 |
| All 输出 | 59858 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 5.4 |
| geo | 0.8 |
| tcp | 180.5 |
| probe | 107.2 |
| real_test | 47.2 |
| china_check | 21.8 |
| write_verified | 0.0 |
| generate | 19.5 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73925 |
| vmess | 20943 |
| shadowsocks | 14299 |
| trojan | 10699 |
| hysteria2 | 3185 |
| tuic | 292 |
| shadowsocksr | 204 |
| socks | 125 |
| http | 108 |
| anytls | 48 |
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
| 76.18 | vless | 357.7 | 1000.5 | 19.5 | 0.0 | 10.0 | 10.0 | 16.68 | dragon | 185.95.231.156 |
| 75.96 | shadowsocks | 230.8 | 657.2 | 22.44 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 45.86.51.18 |
| 75.94 | shadowsocks | 231.5 | 668.0 | 22.42 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 185.230.230.18 |
| 75.77 | shadowsocks | 238.6 | 640.9 | 22.25 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 138.197.89.234 |
| 75.64 | shadowsocks | 254.2 | 660.9 | 21.89 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 38.99.82.34 |
| 75.49 | shadowsocks | 250.9 | 652.3 | 21.97 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 193.151.163.18 |
| 75.45 | shadowsocks | 274.1 | 658.4 | 21.43 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 134.195.198.163 |
| 74.94 | shadowsocks | 274.7 | 699.0 | 21.42 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 193.151.160.9 |
| 74.93 | shadowsocks | 274.9 | 648.2 | 21.41 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 185.215.132.18 |
| 74.86 | shadowsocks | 277.9 | 715.2 | 21.34 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 193.151.160.18 |
| 74.71 | shadowsocks | 284.4 | 719.4 | 21.19 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 169.197.140.247 |
| 74.23 | shadowsocks | 305.2 | 803.8 | 20.71 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 149.40.57.134 |
| 74.15 | shadowsocks | 301.2 | 733.5 | 20.8 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 38.91.107.188 |
| 74.03 | shadowsocks | 306.2 | 769.2 | 20.69 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 38.128.66.32 |
| 73.67 | shadowsocks | 329.7 | 835.2 | 20.15 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 172.111.36.123 |
| 73.61 | shadowsocks | 332.3 | 891.8 | 20.09 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 149.40.57.138 |
| 73.57 | shadowsocks | 333.8 | 852.4 | 20.05 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 67.220.73.178 |
| 73.38 | shadowsocks | 342.1 | 879.4 | 19.86 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 149.40.57.133 |
| 73.22 | shadowsocks | 348.8 | 894.4 | 19.7 | 0.0 | 10.0 | 11.34 | 16.68 | dragon | 38.22.17.139 |
| 73.21 | vless | 350.0 | 897.7 | 19.68 | 0.0 | 10.0 | 10.0 | 16.68 | dragon | 169.40.42.202 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.871 | 1.0 | 17 | 389 | prefer |
| dragon | 0.819 | 0.741 | 259 | 45596 | prefer |
| mheidari-all | 0.391 | 1.0 | 2 | 14595 | observe |
| xiaoji235-airport-v2ray-all | 0.335 | 1.0 | 1 | 6752 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4685 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11978 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8051 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5477 | observe |
| barry-far-vless | 0.255 | None | 0 | 5685 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4437 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.246 | None | 0 | 1785 | observe |
| Au1rxx-clash | 0.246 | None | 0 | 1785 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 58 |
| speed | TimeoutError | - | 5 |
| geo | ClientOSError | - | 1 |
| cn-block | ClientOSError | - | 1 |
| cn-block | TimeoutError | - | 1 |
| geo | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 79 | 13 | - |
| global | False | 83 | 15 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
