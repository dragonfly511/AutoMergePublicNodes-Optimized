# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-09 20:19:54 |
| 运行耗时 | 444.0s |
| 订阅源总数 | 108 |
| 健康订阅源 | 88 |
| 原始节点 | 124384 |
| 去重后节点 | 60525 |
| TCP 可达 | 3000 |
| 真实可用 | 61 |
| Verified 输出 | 61 |
| Global 输出 | 61 |
| All 输出 | 60525 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.8 |
| geo | 1.5 |
| tcp | 204.7 |
| probe | 112.8 |
| real_test | 61.4 |
| china_check | 23.9 |
| write_verified | 0.0 |
| generate | 30.9 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 74301 |
| vmess | 21799 |
| shadowsocks | 13491 |
| trojan | 11362 |
| hysteria2 | 2766 |
| shadowsocksr | 210 |
| socks | 157 |
| http | 116 |
| anytls | 73 |
| tuic | 57 |
| hysteria | 52 |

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
| 70.43 | shadowsocks | 233.9 | 672.9 | 22.36 | 0.0 | 7.89 | 13.33 | 12.58 | dragon | 172.111.38.72 |
| 69.62 | shadowsocks | 254.0 | 684.1 | 21.9 | 0.0 | 6.31 | 13.33 | 12.58 | dragon | 200.102.179.179 |
| 69.43 | shadowsocks | 312.9 | 787.2 | 20.54 | 0.0 | 7.48 | 13.33 | 12.58 | dragon | 149.40.57.138 |
| 69.36 | shadowsocks | 238.0 | 688.7 | 22.27 | 0.0 | 5.68 | 13.33 | 12.58 | dragon | 185.230.230.18 |
| 69.35 | shadowsocks | 238.1 | 615.8 | 22.27 | 0.0 | 5.67 | 13.33 | 12.58 | dragon | 193.151.163.18 |
| 69.31 | shadowsocks | 301.4 | 722.7 | 20.8 | 0.0 | 7.47 | 13.33 | 12.58 | dragon | 193.151.160.18 |
| 69.26 | shadowsocks | 325.7 | 841.6 | 20.24 | 0.0 | 7.61 | 13.33 | 12.58 | dragon | 216.106.178.169 |
| 69.1 | shadowsocks | 256.3 | 623.2 | 21.84 | 0.0 | 5.35 | 13.33 | 12.58 | dragon | 38.99.82.34 |
| 69.03 | shadowsocks | 261.4 | 698.3 | 21.73 | 0.0 | 7.89 | 13.33 | 12.58 | dragon | 138.197.89.234 |
| 68.87 | shadowsocks | 338.8 | 880.7 | 19.94 | 0.0 | 7.52 | 13.33 | 12.58 | dragon | 149.40.57.134 |
| 68.5 | shadowsocks | 336.8 | 884.4 | 19.98 | 0.0 | 7.72 | 13.33 | 12.58 | dragon | 149.40.57.133 |
| 66.21 | shadowsocks | 387.4 | 962.7 | 18.81 | 0.0 | 7.58 | 13.33 | 12.58 | dragon | 162.251.62.31 |
| 65.15 | shadowsocks | 374.4 | 894.1 | 19.11 | 0.0 | 7.42 | 13.33 | 12.58 | dragon | 38.22.17.219 |
| 65.07 | shadowsocks | 540.4 | 1503.9 | 15.27 | 0.0 | 7.89 | 13.33 | 12.58 | dragon | 15.204.247.244 |
| 64.96 | shadowsocks | 387.5 | 941.7 | 18.81 | 0.0 | 7.41 | 13.33 | 12.58 | dragon | 38.121.43.231 |
| 64.93 | shadowsocks | 381.4 | 921.2 | 18.95 | 0.0 | 7.56 | 13.33 | 12.58 | dragon | 172.111.36.123 |
| 64.91 | shadowsocks | 289.3 | 677.0 | 21.08 | 0.0 | 5.57 | 13.33 | 12.58 | dragon | 84.20.27.183 |
| 64.79 | shadowsocks | 297.2 | 725.1 | 20.9 | 0.0 | 2.51 | 13.33 | 12.58 | dragon | 38.91.107.57 |
| 64.72 | shadowsocks | 302.1 | 606.8 | 20.78 | 0.0 | 7.29 | 13.33 | 12.58 | dragon | 95.215.201.18 |
| 64.47 | shadowsocks | 302.0 | 714.2 | 20.79 | 0.0 | 5.57 | 13.33 | 12.58 | dragon | 193.151.160.9 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.937 | 1.0 | 19 | 382 | prefer |
| dragon | 0.888 | 0.81 | 305 | 45171 | prefer |
| tg-oneclickvpnkeys | 0.272 | 0.667 | 3 | 96 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4772 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12090 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8175 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5317 | observe |
| barry-far-vless | 0.255 | None | 0 | 5533 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4427 | observe |
| mheidari-all | 0.255 | None | 0 | 15585 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| Au1rxx-base64 | 0.247 | None | 0 | 1795 | observe |
| Au1rxx-clash | 0.247 | None | 0 | 1795 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 50 |
| speed | TimeoutError | - | 4 |
| 204 | ProxyError | - | 1 |
| 204 | ClientOSError | - | 1 |
| geo | ProxyError | - | 1 |
| cn-block | ClientOSError | - | 1 |
| 204 | TimeoutError | - | 1 |
| cn-block | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 74 | 61 | - |
| global | False | 75 | 61 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
