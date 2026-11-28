# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-11-28 19:48:51 |
| 运行耗时 | 433.2s |
| 订阅源总数 | 108 |
| 健康订阅源 | 86 |
| 原始节点 | 122649 |
| 去重后节点 | 58094 |
| TCP 可达 | 3000 |
| 真实可用 | 80 |
| Verified 输出 | 80 |
| Global 输出 | 82 |
| All 输出 | 58094 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.2 |
| geo | 3.2 |
| tcp | 203.9 |
| probe | 112.4 |
| real_test | 48.0 |
| china_check | 27.4 |
| write_verified | 0.0 |
| generate | 30.2 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73610 |
| vmess | 19997 |
| shadowsocks | 13727 |
| trojan | 12127 |
| hysteria2 | 2498 |
| shadowsocksr | 249 |
| socks | 159 |
| http | 145 |
| anytls | 70 |
| hysteria | 45 |
| tuic | 22 |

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
| 77.49 | hysteria2 | 232.7 | 641.8 | 22.39 | 0.0 | 9.95 | 13.33 | 17.82 | dragon | 206.189.229.48 |
| 77.13 | shadowsocks | 234.2 | 633.0 | 22.36 | 0.0 | 8.74 | 12.21 | 17.82 | dragon | 37.19.198.160 |
| 77.1 | shadowsocks | 235.4 | 641.2 | 22.33 | 0.0 | 8.74 | 12.21 | 17.82 | dragon | 37.19.198.236 |
| 77.06 | shadowsocks | 237.0 | 641.0 | 22.29 | 0.0 | 8.74 | 12.21 | 17.82 | dragon | 37.19.198.244 |
| 76.78 | shadowsocks | 246.0 | 667.7 | 22.08 | 0.0 | 8.67 | 12.21 | 17.82 | dragon | 37.19.198.243 |
| 76.57 | shadowsocks | 238.8 | 666.0 | 22.25 | 0.0 | 8.79 | 12.21 | 17.82 | dragon | 185.230.230.18 |
| 76.42 | shadowsocks | 245.3 | 675.6 | 22.1 | 0.0 | 8.79 | 12.21 | 17.82 | dragon | 45.86.51.18 |
| 75.41 | shadowsocks | 246.7 | 633.8 | 22.07 | 0.0 | 7.81 | 12.21 | 17.82 | dragon | 193.151.163.18 |
| 74.98 | shadowsocks | 304.8 | 799.7 | 20.72 | 0.0 | 8.73 | 12.21 | 17.82 | dragon | 38.91.100.39 |
| 74.47 | shadowsocks | 262.1 | 611.0 | 21.71 | 0.0 | 8.73 | 12.21 | 17.82 | dragon | 38.99.82.34 |
| 74.25 | shadowsocks | 337.7 | 923.1 | 19.96 | 0.0 | 8.76 | 12.21 | 17.82 | dragon | 15.204.246.132 |
| 73.72 | shadowsocks | 316.9 | 824.0 | 20.44 | 0.0 | 7.75 | 12.21 | 17.82 | dragon | 67.220.73.178 |
| 73.7 | shadowsocks | 317.5 | 826.2 | 20.43 | 0.0 | 7.74 | 12.21 | 17.82 | dragon | 38.64.138.135 |
| 72.97 | shadowsocks | 295.4 | 648.9 | 20.94 | 0.0 | 7.52 | 12.21 | 17.82 | dragon | 156.146.38.170 |
| 72.62 | shadowsocks | 321.2 | 840.2 | 20.34 | 0.0 | 7.75 | 12.21 | 17.82 | dragon | 38.128.66.32 |
| 72.6 | shadowsocks | 287.4 | 623.2 | 21.13 | 0.0 | 7.34 | 12.21 | 17.82 | dragon | 156.146.38.168 |
| 72.42 | hysteria2 | 476.8 | 829.6 | 16.74 | 0.0 | 9.52 | 13.33 | 17.82 | dragon | 172.87.24.53 |
| 72.05 | shadowsocks | 307.2 | 633.0 | 20.67 | 0.0 | 7.55 | 12.21 | 17.82 | dragon | 156.146.38.169 |
| 71.42 | shadowsocks | 460.0 | 1028.8 | 17.13 | 0.0 | 8.76 | 12.21 | 17.82 | dragon | 15.204.246.111 |
| 70.68 | shadowsocks | 349.8 | 752.7 | 19.68 | 0.0 | 7.65 | 12.21 | 17.82 | dragon | 38.91.107.19 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.939 | 1.0 | 19 | 430 | prefer |
| dragon | 0.895 | 0.817 | 246 | 44346 | prefer |
| mahdibland-V2RayAggregator | 0.335 | 1.0 | 1 | 4526 | observe |
| mheidari-all | 0.335 | 1.0 | 1 | 14375 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4978 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3996 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11768 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5365 | observe |
| barry-far-vless | 0.255 | None | 0 | 5545 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.245 | None | 0 | 1751 | observe |
| Au1rxx-clash | 0.245 | None | 0 | 1751 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |
| 10ium-HighSpeed | 0.209 | None | 0 | 839 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 28 |
| 204 | ClientOSError | - | 5 |
| cn-block | ClientOSError | - | 4 |
| speed | TimeoutError | - | 3 |
| 204 | TimeoutError | - | 2 |
| sing-box exited 1 |  [31mFATAL[0m[0000] start service: start inbound: start inbound/socks[socks-in]: listen tcp 127.0.0.1:44751: bind: address already in use | - | 1 |
| speed | ClientPayloadError | - | 1 |
| geo | TimeoutError | - | 1 |
| 204 | ProxyError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 68 | 80 | - |
| global | False | 70 | 82 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
