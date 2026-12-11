# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-11 09:06:52 |
| 运行耗时 | 454.4s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 124023 |
| 去重后节点 | 59158 |
| TCP 可达 | 3000 |
| 真实可用 | 72 |
| Verified 输出 | 72 |
| Global 输出 | 73 |
| All 输出 | 59158 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 7.7 |
| geo | 1.8 |
| tcp | 213.0 |
| probe | 107.0 |
| real_test | 63.5 |
| china_check | 33.0 |
| write_verified | 0.0 |
| generate | 28.4 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73884 |
| vmess | 21777 |
| shadowsocks | 13839 |
| trojan | 11090 |
| hysteria2 | 2589 |
| tuic | 285 |
| shadowsocksr | 222 |
| socks | 152 |
| http | 87 |
| anytls | 62 |
| hysteria | 36 |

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
| 71.31 | hysteria2 | 259.0 | 555.7 | 21.78 | 0.0 | 0.83 | 12.12 | 17.58 | dragon | 66.94.121.46 |
| 66.96 | shadowsocks | 250.2 | 609.7 | 21.99 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 137.184.89.151 |
| 65.91 | shadowsocks | 267.9 | 629.2 | 21.58 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 108.181.88.2 |
| 65.67 | shadowsocks | 262.1 | 606.1 | 21.71 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 38.64.138.135 |
| 65.23 | shadowsocks | 260.9 | 627.1 | 21.74 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 216.106.178.169 |
| 64.21 | shadowsocks | 269.8 | 570.8 | 21.53 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 95.215.201.18 |
| 63.93 | hysteria2 | 209.4 | 517.5 | 22.93 | 0.0 | 0.0 | 12.12 | 17.58 | dragon | 64.83.0.161 |
| 63.8 | shadowsocks | 274.9 | 586.1 | 21.42 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 173.244.56.6 |
| 63.6 | shadowsocks | 280.3 | 600.0 | 21.29 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 173.244.56.9 |
| 62.66 | http | 279.6 | 611.4 | 21.3 | 0.0 | 0.0 | 14.46 | 16.46 | zhangkai | 172.64.69.89 |
| 62.48 | shadowsocks | 253.3 | 612.7 | 21.91 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 67.220.73.178 |
| 62.34 | shadowsocks | 415.4 | 971.2 | 18.16 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 67.220.73.247 |
| 62.28 | shadowsocks | 323.1 | 766.1 | 20.3 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 23.150.152.38 |
| 62.15 | shadowsocks | 309.6 | 658.1 | 20.61 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 169.197.142.68 |
| 61.86 | shadowsocks | 384.1 | 980.7 | 18.89 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 38.128.66.32 |
| 61.59 | shadowsocks | 446.4 | 1062.8 | 17.44 | 0.0 | 6.49 | 11.89 | 17.58 | dragon | 40.160.86.43 |
| 61.14 | shadowsocks | 334.3 | 699.7 | 20.04 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 200.102.179.179 |
| 61.06 | shadowsocks | 339.8 | 751.9 | 19.91 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 193.151.160.18 |
| 60.94 | shadowsocks | 346.2 | 773.9 | 19.76 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 169.197.140.247 |
| 60.75 | shadowsocks | 343.3 | 767.1 | 19.83 | 0.0 | 0.0 | 11.89 | 17.58 | dragon | 193.151.160.9 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.92 | 0.842 | 292 | 44447 | prefer |
| zhangkai | 0.856 | 1.0 | 17 | 27 | prefer |
| ermaozi-get_subscribe | 0.325 | 1.0 | 2 | 344 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4901 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12694 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8288 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5358 | observe |
| barry-far-vless | 0.255 | None | 0 | 5580 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4486 | observe |
| mheidari-all | 0.255 | None | 0 | 15473 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.238 | None | 0 | 1584 | observe |
| Au1rxx-clash | 0.238 | None | 0 | 1584 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 37 |
| speed | TimeoutError | - | 5 |
| cn-block | TimeoutError | - | 3 |
| geo | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 77 | 72 | - |
| global | False | 77 | 73 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
