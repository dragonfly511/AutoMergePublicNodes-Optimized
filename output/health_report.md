# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-12 05:32:50 |
| 运行耗时 | 444.6s |
| 订阅源总数 | 108 |
| 健康订阅源 | 88 |
| 原始节点 | 122931 |
| 去重后节点 | 58982 |
| TCP 可达 | 3000 |
| 真实可用 | 67 |
| Verified 输出 | 67 |
| Global 输出 | 68 |
| All 输出 | 58982 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.7 |
| geo | 1.8 |
| tcp | 207.5 |
| probe | 105.2 |
| real_test | 62.9 |
| china_check | 28.1 |
| write_verified | 0.0 |
| generate | 30.3 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73538 |
| vmess | 21562 |
| shadowsocks | 13688 |
| trojan | 11090 |
| hysteria2 | 2222 |
| tuic | 285 |
| shadowsocksr | 214 |
| socks | 136 |
| http | 92 |
| anytls | 69 |
| hysteria | 35 |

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
| 77.3 | hysteria2 | 199.0 | 517.8 | 23.17 | 0.0 | 3.83 | 13.0 | 18.4 | dragon | 172.87.24.53 |
| 71.82 | http | 210.2 | 503.2 | 22.91 | 0.0 | 0.0 | 14.29 | 17.12 | zhangkai | 172.64.69.89 |
| 70.03 | shadowsocks | 206.3 | 510.4 | 23.0 | 0.0 | 0.0 | 12.63 | 18.4 | dragon | 173.244.56.9 |
| 69.91 | shadowsocks | 211.6 | 522.0 | 22.88 | 0.0 | 0.0 | 12.63 | 18.4 | dragon | 173.244.56.6 |
| 69.64 | shadowsocks | 201.5 | 541.8 | 23.11 | 0.0 | 0.0 | 12.63 | 18.4 | dragon | 95.215.201.18 |
| 69.39 | hysteria2 | 282.8 | 546.9 | 21.23 | 0.0 | 3.41 | 13.0 | 18.4 | dragon | 66.94.121.46 |
| 69.26 | shadowsocks | 239.7 | 600.2 | 22.23 | 0.0 | 0.0 | 12.63 | 18.4 | dragon | 108.181.9.202 |
| 68.83 | shadowsocks | 236.7 | 619.9 | 22.3 | 0.0 | 0.0 | 12.63 | 18.4 | dragon | 23.150.152.38 |
| 67.9 | shadowsocks | 276.9 | 690.1 | 21.37 | 0.0 | 0.0 | 12.63 | 18.4 | dragon | 169.197.142.68 |
| 67.59 | anytls | 198.2 | 507.9 | 23.19 | 0.0 | 0.0 | 9.0 | 18.4 | dragon | 104.223.109.230 |
| 66.86 | shadowsocks | 418.3 | 760.0 | 18.1 | 0.0 | 6.74 | 12.63 | 18.4 | dragon | 108.181.133.138 |
| 66.43 | shadowsocks | 284.5 | 640.9 | 21.19 | 0.0 | 0.0 | 12.63 | 18.4 | dragon | 108.181.88.2 |
| 65.52 | hysteria2 | 222.6 | 572.8 | 22.63 | 0.0 | 3.74 | 13.0 | 18.4 | dragon | 173.249.207.119 |
| 65.04 | hysteria2 | 401.7 | 224.8 | 18.48 | 6.57 | 0.0 | 13.0 | 18.4 | dragon | 66.90.116.144 |
| 64.37 | shadowsocks | 334.0 | 721.7 | 20.05 | 0.0 | 3.19 | 12.63 | 18.4 | dragon | 185.215.132.18 |
| 64.34 | shadowsocks | 288.7 | 293.9 | 21.1 | 3.98 | 0.0 | 12.63 | 18.4 | dragon | 8.216.8.0 |
| 64.14 | hysteria2 | 288.8 | 808.8 | 21.09 | 0.0 | 0.0 | 13.0 | 18.4 | dragon | 64.83.0.161 |
| 64.14 | shadowsocks | 321.4 | 685.8 | 20.34 | 0.0 | 3.19 | 12.63 | 18.4 | dragon | 185.215.132.9 |
| 63.98 | shadowsocks | 247.4 | 613.2 | 22.05 | 0.0 | 0.0 | 12.63 | 18.4 | dragon | 16.216.65.71 |
| 62.98 | shadowsocks | 264.7 | 686.4 | 21.65 | 0.0 | 0.0 | 12.63 | 18.4 | dragon | 137.184.89.151 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.838 | 0.76 | 304 | 44447 | prefer |
| zhangkai | 0.809 | 0.941 | 17 | 27 | prefer |
| ermaozi-get_subscribe | 0.324 | 1.0 | 2 | 326 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4899 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12840 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8258 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5317 | observe |
| barry-far-vless | 0.255 | None | 0 | 5575 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4486 | observe |
| mheidari-all | 0.255 | None | 0 | 14632 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.229 | None | 0 | 1347 | observe |
| Au1rxx-clash | 0.229 | None | 0 | 1347 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 48 |
| geo | ClientOSError | - | 8 |
| speed | TimeoutError | - | 7 |
| speed | ClientOSError | - | 3 |
| 204 | TimeoutError | - | 3 |
| 204 | ProxyError | - | 3 |
| cn-block | ClientOSError | - | 2 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 72 | 67 | - |
| global | False | 73 | 68 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
