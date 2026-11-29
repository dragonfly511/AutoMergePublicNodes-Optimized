# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-11-29 06:23:41 |
| 运行耗时 | 416.6s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 122583 |
| 去重后节点 | 58448 |
| TCP 可达 | 3000 |
| 真实可用 | 66 |
| Verified 输出 | 66 |
| Global 输出 | 78 |
| All 输出 | 58448 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 6.0 |
| geo | 1.4 |
| tcp | 203.1 |
| probe | 97.0 |
| real_test | 61.6 |
| china_check | 24.3 |
| write_verified | 0.0 |
| generate | 23.2 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73464 |
| vmess | 19720 |
| shadowsocks | 13503 |
| trojan | 12209 |
| hysteria2 | 2790 |
| tuic | 274 |
| shadowsocksr | 209 |
| socks | 175 |
| http | 123 |
| anytls | 70 |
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
| 73.7 | vless | 370.9 | 987.8 | 19.19 | 0.0 | 10.0 | 7.5 | 17.9 | dragon | 169.40.42.229 |
| 72.2 | vless | 387.7 | 919.5 | 18.8 | 0.0 | 10.0 | 7.5 | 17.9 | dragon | 169.40.42.35 |
| 71.99 | http | 276.0 | 723.2 | 21.39 | 0.0 | 0.0 | 14.32 | 18.78 | ermaozi | 172.64.69.89 |
| 71.02 | shadowsocks | 267.7 | 638.1 | 21.58 | 0.0 | 4.24 | 12.49 | 17.9 | dragon | 38.99.82.34 |
| 70.57 | vless | 346.2 | 869.5 | 19.76 | 0.0 | 9.44 | 7.5 | 17.9 | dragon | 216.227.161.95 |
| 69.56 | http | 381.1 | 1030.4 | 18.96 | 0.0 | 0.0 | 14.32 | 18.78 | ermaozi | 149.88.21.129 |
| 69.09 | vless | 363.6 | 969.9 | 19.36 | 0.0 | 10.0 | 7.5 | 17.9 | dragon | 169.40.42.74 |
| 68.93 | vless | 363.7 | 833.4 | 19.36 | 0.0 | 10.0 | 7.5 | 17.9 | dragon | 169.40.42.231 |
| 68.61 | shadowsocks | 239.9 | 644.3 | 22.22 | 0.0 | 0.0 | 12.49 | 17.9 | dragon | 37.19.198.244 |
| 68.6 | shadowsocks | 240.7 | 648.0 | 22.21 | 0.0 | 0.0 | 12.49 | 17.9 | dragon | 37.19.198.160 |
| 68.57 | shadowsocks | 241.9 | 653.3 | 22.18 | 0.0 | 0.0 | 12.49 | 17.9 | dragon | 37.19.198.236 |
| 68.54 | shadowsocks | 243.2 | 655.5 | 22.15 | 0.0 | 0.0 | 12.49 | 17.9 | dragon | 37.19.198.243 |
| 68.16 | shadowsocks | 238.0 | 637.4 | 22.27 | 0.0 | 0.0 | 12.49 | 17.9 | dragon | 45.86.51.18 |
| 68.1 | shadowsocks | 362.6 | 887.2 | 19.38 | 0.0 | 4.08 | 12.49 | 17.9 | dragon | 67.220.73.247 |
| 68.01 | shadowsocks | 244.2 | 658.1 | 22.12 | 0.0 | 0.0 | 12.49 | 17.9 | dragon | 185.230.230.18 |
| 67.97 | hysteria2 | 237.4 | 629.3 | 22.28 | 0.0 | 0.0 | 11.79 | 17.9 | dragon | 206.189.229.48 |
| 67.87 | shadowsocks | 250.6 | 639.1 | 21.98 | 0.0 | 0.0 | 12.49 | 17.9 | dragon | 193.151.163.18 |
| 67.52 | shadowsocks | 265.4 | 663.2 | 21.63 | 0.0 | 0.0 | 12.49 | 17.9 | dragon | 38.91.100.39 |
| 67.29 | vless | 326.5 | 700.7 | 20.22 | 0.0 | 10.0 | 7.5 | 17.9 | dragon | 74.208.55.79 |
| 66.63 | shadowsocks | 303.9 | 688.9 | 20.74 | 0.0 | 0.0 | 12.49 | 17.9 | dragon | 193.151.160.18 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.983 | 1.0 | 27 | 429 | prefer |
| dragon | 0.842 | 0.764 | 339 | 44682 | prefer |
| Surfboard-tg-mixed | 0.335 | 1.0 | 1 | 8292 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4978 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3999 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11744 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5426 | observe |
| barry-far-vless | 0.255 | None | 0 | 5647 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4411 | observe |
| mheidari-all | 0.255 | None | 0 | 14042 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.245 | None | 0 | 1751 | observe |
| Au1rxx-clash | 0.245 | None | 0 | 1751 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 53 |
| cn-block | TimeoutError | - | 9 |
| cn-block | ClientOSError | - | 7 |
| speed | TimeoutError | - | 5 |
| 204 | TimeoutError | - | 3 |
| 204 | ClientOSError | - | 2 |
| 204 | ProxyError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 80 | 66 | - |
| global | False | 82 | 78 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
