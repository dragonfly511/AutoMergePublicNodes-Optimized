# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-06 06:34:46 |
| 运行耗时 | 434.1s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 124089 |
| 去重后节点 | 58819 |
| TCP 可达 | 3000 |
| 真实可用 | 86 |
| Verified 输出 | 86 |
| Global 输出 | 89 |
| All 输出 | 58819 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.3 |
| geo | 1.6 |
| tcp | 198.4 |
| probe | 117.4 |
| real_test | 56.5 |
| china_check | 21.6 |
| write_verified | 0.0 |
| generate | 30.2 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 72933 |
| vmess | 21391 |
| shadowsocks | 14525 |
| trojan | 11420 |
| hysteria2 | 2861 |
| tuic | 290 |
| shadowsocksr | 246 |
| http | 164 |
| socks | 157 |
| anytls | 54 |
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
| 73.83 | shadowsocks | 271.3 | 685.4 | 21.5 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 38.107.226.140 |
| 73.82 | shadowsocks | 271.6 | 687.5 | 21.49 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 185.230.230.18 |
| 73.72 | shadowsocks | 275.9 | 710.7 | 21.39 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 45.86.51.18 |
| 73.69 | shadowsocks | 299.0 | 611.0 | 20.86 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 67.220.73.247 |
| 73.68 | shadowsocks | 277.8 | 675.7 | 21.35 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 193.151.163.18 |
| 73.55 | shadowsocks | 283.2 | 697.7 | 21.22 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 138.197.89.234 |
| 72.31 | shadowsocks | 291.0 | 645.9 | 21.04 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 38.99.82.34 |
| 71.85 | shadowsocks | 295.2 | 690.4 | 20.95 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 149.40.57.138 |
| 71.84 | shadowsocks | 270.6 | 644.7 | 21.51 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 38.91.100.39 |
| 71.68 | shadowsocks | 364.3 | 933.2 | 19.35 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 40.160.86.43 |
| 71.24 | http | 213.8 | 552.6 | 22.83 | 0.0 | 0.0 | 14.17 | 16.74 | ermaozi | 172.64.69.89 |
| 71.15 | shadowsocks | 306.7 | 740.1 | 20.68 | 0.0 | 9.15 | 10.97 | 15.86 | dragon | 193.151.160.18 |
| 70.98 | http | 224.8 | 564.1 | 22.57 | 0.0 | 0.0 | 14.17 | 16.74 | ermaozi | 172.64.68.89 |
| 70.36 | shadowsocks | 303.3 | 724.2 | 20.76 | 0.0 | 9.14 | 10.97 | 15.86 | dragon | 193.151.160.9 |
| 70.2 | shadowsocks | 298.4 | 835.3 | 20.87 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 216.106.178.169 |
| 70.0 | shadowsocks | 297.4 | 682.0 | 20.89 | 0.0 | 9.13 | 10.97 | 15.86 | dragon | 38.121.43.18 |
| 69.88 | shadowsocks | 307.2 | 731.5 | 20.67 | 0.0 | 9.08 | 10.97 | 15.86 | dragon | 162.251.62.31 |
| 69.55 | shadowsocks | 293.6 | 594.0 | 20.98 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 95.215.201.18 |
| 69.23 | shadowsocks | 300.6 | 602.6 | 20.82 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 173.244.56.9 |
| 68.85 | shadowsocks | 270.5 | 702.6 | 21.52 | 0.0 | 10.0 | 10.97 | 15.86 | dragon | 172.111.38.72 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.993 | 1.0 | 35 | 501 | prefer |
| dragon | 0.897 | 0.819 | 326 | 45152 | prefer |
| Au1rxx-base64 | 0.38 | 1.0 | 2 | 1727 | observe |
| ermaozi-get_subscribe | 0.272 | 1.0 | 1 | 431 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4657 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3999 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11945 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8311 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5438 | observe |
| barry-far-vless | 0.255 | None | 0 | 5652 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4412 | observe |
| mheidari-all | 0.255 | None | 0 | 14828 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-clash | 0.244 | None | 0 | 1727 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 49 |
| speed | TimeoutError | - | 4 |
| geo | ClientOSError | - | 2 |
| cn-block | ClientOSError | - | 2 |
| 204 | ClientOSError | - | 1 |
| cn-block | TimeoutError | - | 1 |
| 204 | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 71 | 86 | - |
| global | False | 73 | 89 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
