# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-11-30 07:02:53 |
| 运行耗时 | 358.5s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 121913 |
| 去重后节点 | 57489 |
| TCP 可达 | 3000 |
| 真实可用 | 46 |
| Verified 输出 | 46 |
| Global 输出 | 48 |
| All 输出 | 57489 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 5.0 |
| geo | 1.3 |
| tcp | 206.7 |
| probe | 69.9 |
| real_test | 32.5 |
| china_check | 23.9 |
| write_verified | 0.0 |
| generate | 19.3 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73051 |
| vmess | 20014 |
| shadowsocks | 13685 |
| trojan | 11874 |
| hysteria2 | 2338 |
| tuic | 272 |
| shadowsocksr | 259 |
| socks | 176 |
| http | 133 |
| anytls | 64 |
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
| 71.12 | hysteria2 | 280.4 | 678.7 | 21.29 | 0.0 | 3.96 | 10.71 | 17.16 | dragon | 206.189.229.48 |
| 70.5 | vless | 405.5 | 848.3 | 18.39 | 0.0 | 6.38 | 12.19 | 17.16 | dragon | 169.40.42.74 |
| 70.32 | vless | 317.6 | 624.3 | 20.43 | 0.0 | 6.27 | 12.19 | 17.16 | dragon | 172.233.139.98 |
| 70.1 | http | 298.6 | 771.7 | 20.87 | 0.0 | 0.0 | 13.45 | 18.28 | ermaozi | 172.64.69.89 |
| 69.69 | http | 316.1 | 800.8 | 20.46 | 0.0 | 0.0 | 13.45 | 18.28 | ermaozi | 23.133.176.14 |
| 69.22 | vless | 398.9 | 910.9 | 18.54 | 0.0 | 5.89 | 12.19 | 17.16 | dragon | 169.40.42.89 |
| 69.09 | vless | 401.8 | 1018.3 | 18.48 | 0.0 | 6.08 | 12.19 | 17.16 | dragon | 185.95.231.156 |
| 67.89 | vless | 274.8 | 624.4 | 21.42 | 0.0 | 4.81 | 12.19 | 17.16 | dragon | 67.220.73.204 |
| 67.73 | vless | 417.2 | 873.0 | 18.12 | 0.0 | 5.92 | 12.19 | 17.16 | dragon | 169.40.42.202 |
| 67.43 | shadowsocks | 288.7 | 699.1 | 21.1 | 0.0 | 5.67 | 7.5 | 17.16 | dragon | 37.19.198.160 |
| 67.39 | vless | 466.9 | 915.0 | 16.97 | 0.0 | 5.2 | 12.19 | 17.16 | dragon | 169.40.42.163 |
| 66.57 | vless | 433.9 | 891.0 | 17.73 | 0.0 | 6.44 | 12.19 | 17.16 | dragon | 169.40.42.229 |
| 66.14 | shadowsocks | 293.2 | 728.9 | 20.99 | 0.0 | 5.7 | 7.5 | 17.16 | dragon | 45.86.51.18 |
| 65.5 | shadowsocks | 304.0 | 714.3 | 20.74 | 0.0 | 5.7 | 7.5 | 17.16 | dragon | 185.230.230.18 |
| 64.99 | shadowsocks | 291.7 | 672.5 | 21.02 | 0.0 | 5.64 | 7.5 | 17.16 | dragon | 185.215.132.9 |
| 64.96 | http | 391.9 | 948.1 | 18.71 | 0.0 | 0.0 | 13.45 | 18.28 | ermaozi | 149.88.21.129 |
| 64.61 | shadowsocks | 289.0 | 654.4 | 21.09 | 0.0 | 5.64 | 7.5 | 17.16 | dragon | 185.215.132.18 |
| 63.98 | hysteria2 | 279.4 | 273.6 | 21.31 | 4.74 | 2.77 | 10.71 | 17.16 | dragon | 8.209.247.109 |
| 63.82 | vless | 649.8 | 1633.8 | 12.74 | 0.0 | 5.73 | 12.19 | 17.16 | dragon | 209.200.246.148 |
| 63.51 | http | 373.5 | 836.7 | 19.13 | 0.0 | 0.0 | 13.45 | 18.28 | ermaozi | 138.199.35.200 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.983 | 1.0 | 27 | 427 | prefer |
| dragon | 0.798 | 0.723 | 83 | 44011 | prefer |
| mheidari-all | 0.335 | 1.0 | 1 | 14114 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4864 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11874 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8271 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5416 | observe |
| barry-far-vless | 0.255 | None | 0 | 5597 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4435 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.245 | None | 0 | 1751 | observe |
| Au1rxx-clash | 0.245 | None | 0 | 1751 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 15 |
| 204 | ProxyError | - | 3 |
| speed | ClientOSError | - | 2 |
| geo | ClientOSError | - | 1 |
| cn-block | ClientOSError | - | 1 |
| cn-block | ProxyError | - | 1 |
| cn-block | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 38 | 46 | - |
| global | False | 38 | 48 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
