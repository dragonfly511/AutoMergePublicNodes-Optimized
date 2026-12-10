# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-10 13:44:36 |
| 运行耗时 | 414.6s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 124818 |
| 去重后节点 | 59404 |
| TCP 可达 | 3000 |
| 真实可用 | 77 |
| Verified 输出 | 77 |
| Global 输出 | 77 |
| All 输出 | 59404 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 7.2 |
| geo | 1.6 |
| tcp | 210.1 |
| probe | 100.3 |
| real_test | 43.2 |
| china_check | 28.3 |
| write_verified | 0.0 |
| generate | 23.9 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 74821 |
| vmess | 21784 |
| shadowsocks | 13551 |
| trojan | 10750 |
| hysteria2 | 2962 |
| tuic | 283 |
| shadowsocksr | 247 |
| http | 154 |
| socks | 153 |
| anytls | 60 |
| hysteria | 53 |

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
| 68.16 | shadowsocks | 267.4 | 623.5 | 21.59 | 0.0 | 2.41 | 12.05 | 17.76 | dragon | 23.150.152.38 |
| 68.05 | shadowsocks | 262.7 | 616.6 | 21.7 | 0.0 | 2.16 | 12.05 | 17.76 | dragon | 169.197.142.68 |
| 67.73 | hysteria2 | 592.0 | 1530.5 | 14.07 | 0.0 | 6.82 | 13.27 | 17.76 | dragon | 179.254.186.152 |
| 66.86 | shadowsocks | 259.1 | 538.5 | 21.78 | 0.0 | 3.26 | 12.05 | 17.76 | dragon | 108.181.9.202 |
| 66.69 | shadowsocks | 363.0 | 766.1 | 19.38 | 0.0 | 7.3 | 12.05 | 17.76 | dragon | 185.230.230.18 |
| 66.58 | shadowsocks | 365.3 | 777.9 | 19.32 | 0.0 | 7.32 | 12.05 | 17.76 | dragon | 45.86.51.18 |
| 66.36 | shadowsocks | 270.3 | 279.7 | 21.52 | 4.51 | 3.14 | 12.05 | 17.76 | dragon | 8.216.8.0 |
| 66.36 | shadowsocks | 360.0 | 758.7 | 19.44 | 0.0 | 7.32 | 12.05 | 17.76 | dragon | 172.111.38.72 |
| 66.0 | shadowsocks | 374.5 | 741.2 | 19.11 | 0.0 | 7.65 | 12.05 | 17.76 | dragon | 193.151.163.18 |
| 65.78 | shadowsocks | 397.4 | 707.1 | 18.58 | 0.0 | 7.61 | 12.05 | 17.76 | dragon | 38.99.82.34 |
| 65.73 | shadowsocks | 279.1 | 578.5 | 21.32 | 0.0 | 2.18 | 12.05 | 17.76 | dragon | 173.244.56.9 |
| 65.61 | shadowsocks | 278.4 | 580.6 | 21.33 | 0.0 | 2.04 | 12.05 | 17.76 | dragon | 173.244.56.6 |
| 65.58 | shadowsocks | 410.0 | 785.5 | 18.29 | 0.0 | 7.17 | 12.05 | 17.76 | dragon | 108.181.133.138 |
| 65.51 | shadowsocks | 265.7 | 277.6 | 21.63 | 4.59 | 4.19 | 12.05 | 17.76 | dragon | 8.209.198.176 |
| 65.39 | hysteria2 | 322.0 | 668.9 | 20.32 | 0.0 | 0.0 | 13.27 | 17.76 | dragon | 66.94.121.46 |
| 64.95 | shadowsocks | 390.5 | 791.0 | 18.74 | 0.0 | 7.97 | 12.05 | 17.76 | dragon | 138.197.89.234 |
| 64.77 | shadowsocks | 262.5 | 274.5 | 21.7 | 4.71 | 0.0 | 12.05 | 17.76 | dragon | jpa.123069.xyz |
| 64.74 | shadowsocks | 459.2 | 1039.0 | 17.15 | 0.0 | 7.31 | 12.05 | 17.76 | dragon | 38.107.226.140 |
| 64.52 | hysteria2 | 471.0 | 1254.5 | 16.88 | 0.0 | 0.0 | 13.27 | 17.76 | dragon | 172.87.24.53 |
| 63.71 | shadowsocks | 269.3 | 277.2 | 21.54 | 4.6 | 4.28 | 12.05 | 17.76 | dragon | 8.209.221.90 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.879 | 0.801 | 297 | 44515 | prefer |
| zhangkai | 0.823 | 1.0 | 16 | 27 | prefer |
| ermaozi-get_subscribe | 0.634 | 1.0 | 10 | 371 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4772 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12707 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8288 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5358 | observe |
| barry-far-vless | 0.255 | None | 0 | 5572 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4429 | observe |
| mheidari-all | 0.255 | None | 0 | 16114 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.245 | None | 0 | 1748 | observe |
| Au1rxx-clash | 0.245 | None | 0 | 1748 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 44 |
| speed | TimeoutError | - | 8 |
| 204 | TimeoutError | - | 3 |
| 204 | ProxyError | - | 2 |
| speed | ClientOSError | - | 2 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 61 | 77 | - |
| global | False | 61 | 77 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
