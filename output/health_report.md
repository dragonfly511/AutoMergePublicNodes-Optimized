# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-01 01:31:42 |
| 运行耗时 | 401.8s |
| 订阅源总数 | 108 |
| 健康订阅源 | 86 |
| 原始节点 | 122298 |
| 去重后节点 | 57991 |
| TCP 可达 | 3000 |
| 真实可用 | 80 |
| Verified 输出 | 80 |
| Global 输出 | 80 |
| All 输出 | 57991 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 5.7 |
| geo | 1.1 |
| tcp | 192.6 |
| probe | 84.2 |
| real_test | 67.5 |
| china_check | 31.7 |
| write_verified | 0.0 |
| generate | 19.0 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73472 |
| vmess | 20593 |
| shadowsocks | 13794 |
| trojan | 11186 |
| hysteria2 | 2328 |
| tuic | 272 |
| shadowsocksr | 253 |
| socks | 175 |
| http | 121 |
| anytls | 57 |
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
| 78.22 | shadowsocks | 214.3 | 568.3 | 22.82 | 0.0 | 9.8 | 13.64 | 15.96 | dragon | 149.22.95.183 |
| 74.38 | vless | 278.1 | 621.8 | 21.34 | 0.0 | 10.0 | 9.57 | 15.96 | dragon | 216.227.161.95 |
| 74.17 | shadowsocks | 264.1 | 669.7 | 21.67 | 0.0 | 7.4 | 13.64 | 15.96 | dragon | 137.184.89.151 |
| 74.0 | hysteria2 | 249.2 | 621.7 | 22.01 | 0.0 | 3.79 | 13.24 | 15.96 | dragon | 66.94.121.46 |
| 73.38 | http | 260.9 | 673.5 | 21.74 | 0.0 | 0.0 | 14.48 | 19.66 | ermaozi | 172.64.69.89 |
| 72.57 | shadowsocks | 275.0 | 570.1 | 21.41 | 0.0 | 9.52 | 13.64 | 15.96 | dragon | 173.244.56.6 |
| 72.49 | shadowsocks | 281.3 | 593.5 | 21.27 | 0.0 | 9.52 | 13.64 | 15.96 | dragon | 173.244.56.9 |
| 72.31 | shadowsocks | 325.8 | 754.4 | 20.24 | 0.0 | 9.56 | 13.64 | 15.96 | dragon | 169.197.142.68 |
| 72.12 | http | 315.3 | 834.9 | 20.48 | 0.0 | 0.0 | 14.48 | 19.66 | ermaozi | 172.64.68.89 |
| 71.64 | vless | 374.6 | 1050.5 | 19.11 | 0.0 | 10.0 | 9.57 | 15.96 | dragon | 15.204.97.216 |
| 71.49 | shadowsocks | 266.9 | 585.1 | 21.6 | 0.0 | 7.23 | 13.64 | 15.96 | dragon | 95.215.201.18 |
| 70.82 | vless | 272.7 | 612.7 | 21.47 | 0.0 | 10.0 | 9.57 | 15.96 | dragon | 172.67.219.189 |
| 70.19 | hysteria2 | 349.0 | 709.5 | 19.7 | 0.0 | 3.53 | 13.24 | 15.96 | dragon | 172.87.24.53 |
| 69.93 | shadowsocks | 279.1 | 677.0 | 21.32 | 0.0 | 7.42 | 13.64 | 15.96 | dragon | 23.150.152.38 |
| 69.91 | vless | 254.1 | 539.0 | 21.9 | 0.0 | 10.0 | 9.57 | 15.96 | dragon | 205.186.112.19 |
| 69.52 | vless | 379.8 | 1063.6 | 18.99 | 0.0 | 10.0 | 9.57 | 15.96 | dragon | 15.204.97.206 |
| 69.36 | shadowsocks | 211.8 | 481.4 | 22.88 | 0.0 | 7.56 | 13.64 | 15.96 | dragon | 49.51.39.148 |
| 69.25 | shadowsocks | 313.4 | 360.2 | 20.52 | 1.49 | 9.02 | 13.64 | 15.96 | dragon | 149.22.87.204 |
| 69.07 | shadowsocks | 311.3 | 360.4 | 20.57 | 1.48 | 9.0 | 13.64 | 15.96 | dragon | 149.22.87.241 |
| 68.97 | hysteria2 | 259.7 | 659.8 | 21.77 | 0.0 | 0.0 | 13.24 | 15.96 | dragon | 23.94.78.254 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.978 | 1.0 | 24 | 420 | prefer |
| dragon | 0.845 | 0.766 | 449 | 44011 | prefer |
| mheidari-all | 0.335 | 1.0 | 1 | 14042 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4881 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12253 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8271 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5416 | observe |
| barry-far-vless | 0.255 | None | 0 | 5596 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4457 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| Au1rxx-base64 | 0.248 | None | 0 | 1832 | observe |
| Au1rxx-clash | 0.248 | None | 0 | 1832 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 48 |
| speed | ClientOSError | - | 21 |
| speed | TimeoutError | - | 12 |
| speed | status | 403 | 11 |
| geo | ClientOSError | - | 7 |
| 204 | ClientOSError | - | 2 |
| 204 | TimeoutError | - | 2 |
| 204 | ProxyError | - | 1 |
| cn-block | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 46 | 80 | - |
| global | False | 48 | 80 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
