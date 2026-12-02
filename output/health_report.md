# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-02 01:43:12 |
| 运行耗时 | 430.9s |
| 订阅源总数 | 108 |
| 健康订阅源 | 86 |
| 原始节点 | 125109 |
| 去重后节点 | 60305 |
| TCP 可达 | 3000 |
| 真实可用 | 79 |
| Verified 输出 | 79 |
| Global 输出 | 80 |
| All 输出 | 60305 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 7.0 |
| geo | 1.6 |
| tcp | 215.6 |
| probe | 108.0 |
| real_test | 49.0 |
| china_check | 25.4 |
| write_verified | 0.0 |
| generate | 24.3 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 75685 |
| vmess | 20095 |
| shadowsocks | 14263 |
| trojan | 11225 |
| hysteria2 | 3223 |
| shadowsocksr | 214 |
| http | 135 |
| socks | 133 |
| anytls | 61 |
| hysteria | 46 |
| tuic | 29 |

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
| 76.4 | shadowsocks | 232.2 | 599.1 | 22.4 | 0.0 | 8.61 | 12.49 | 16.9 | dragon | 156.146.38.168 |
| 72.15 | http | 302.8 | 696.0 | 20.77 | 0.0 | 0.0 | 14.32 | 19.56 | ermaozi | 172.64.69.89 |
| 71.9 | hysteria2 | 282.7 | 677.6 | 21.23 | 0.0 | 0.56 | 14.21 | 16.9 | dragon | 206.189.229.48 |
| 71.37 | shadowsocks | 297.1 | 662.7 | 20.9 | 0.0 | 8.42 | 12.49 | 16.9 | dragon | 185.215.132.18 |
| 71.34 | shadowsocks | 235.4 | 602.0 | 22.33 | 0.0 | 8.62 | 12.49 | 16.9 | dragon | 156.146.38.170 |
| 71.2 | shadowsocks | 300.3 | 702.9 | 20.83 | 0.0 | 6.94 | 12.49 | 16.9 | dragon | 138.197.89.234 |
| 70.46 | shadowsocks | 310.9 | 658.8 | 20.58 | 0.0 | 8.21 | 12.49 | 16.9 | dragon | 184.107.106.77 |
| 70.14 | vless | 294.3 | 673.5 | 20.97 | 0.0 | 10.0 | 8.26 | 16.9 | dragon | 176.126.122.236 |
| 69.18 | hysteria2 | 294.9 | 635.3 | 20.95 | 0.0 | 0.4 | 14.21 | 16.9 | dragon | 172.87.24.53 |
| 69.13 | shadowsocks | 293.1 | 691.9 | 20.99 | 0.0 | 4.1 | 12.49 | 16.9 | dragon | 37.19.198.160 |
| 69.0 | hysteria2 | 319.6 | 764.5 | 20.38 | 0.0 | 0.0 | 14.21 | 16.9 | dragon | 23.94.78.254 |
| 68.61 | shadowsocks | 266.5 | 618.0 | 21.61 | 0.0 | 3.02 | 12.49 | 16.9 | dragon | 67.220.73.178 |
| 68.54 | http | 412.7 | 972.0 | 18.22 | 0.0 | 0.0 | 14.32 | 19.56 | ermaozi | 206.223.183.13 |
| 67.59 | shadowsocks | 376.0 | 902.8 | 19.08 | 0.0 | 8.42 | 12.49 | 16.9 | dragon | 38.22.17.139 |
| 67.55 | shadowsocks | 242.7 | 582.8 | 22.16 | 0.0 | 8.61 | 12.49 | 16.9 | dragon | 108.181.88.2 |
| 67.08 | shadowsocks | 398.2 | 935.5 | 18.56 | 0.0 | 7.36 | 12.49 | 16.9 | dragon | 162.251.62.31 |
| 66.91 | shadowsocks | 270.2 | 714.5 | 21.52 | 0.0 | 0.0 | 12.49 | 16.9 | dragon | 156.146.38.169 |
| 66.87 | shadowsocks | 285.6 | 683.7 | 21.17 | 0.0 | 1.51 | 12.49 | 16.9 | dragon | 37.19.198.244 |
| 66.82 | shadowsocks | 405.9 | 921.7 | 18.38 | 0.0 | 7.58 | 12.49 | 16.9 | dragon | 38.99.82.34 |
| 66.24 | vless | 368.9 | 799.5 | 19.24 | 0.0 | 10.0 | 8.26 | 16.9 | dragon | 66.70.179.198 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.984 | 1.0 | 27 | 466 | prefer |
| dragon | 0.951 | 0.873 | 386 | 45850 | prefer |
| tg-oneclickvpnkeys | 0.362 | 1.0 | 3 | 92 | observe |
| Surfboard-tg-mixed | 0.335 | 1.0 | 1 | 8032 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4883 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11936 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5472 | observe |
| barry-far-vless | 0.255 | None | 0 | 5652 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4461 | observe |
| mheidari-all | 0.255 | None | 0 | 15274 | observe |
| Au1rxx-base64 | 0.251 | None | 0 | 1889 | observe |
| Au1rxx-clash | 0.251 | None | 0 | 1889 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 26 |
| speed | TimeoutError | - | 8 |
| geo | ClientOSError | - | 5 |
| speed | ClientOSError | - | 4 |
| 204 | ClientOSError | - | 3 |
| 204 | TimeoutError | - | 2 |
| 204 | ProxyError | - | 1 |
| cn-block | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 80 | 79 | - |
| global | False | 80 | 80 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
