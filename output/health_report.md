# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-07 07:03:20 |
| 运行耗时 | 409.0s |
| 订阅源总数 | 108 |
| 健康订阅源 | 86 |
| 原始节点 | 124255 |
| 去重后节点 | 58773 |
| TCP 可达 | 3000 |
| 真实可用 | 68 |
| Verified 输出 | 68 |
| Global 输出 | 70 |
| All 输出 | 58773 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 5.0 |
| geo | 1.7 |
| tcp | 205.7 |
| probe | 89.8 |
| real_test | 58.2 |
| china_check | 30.1 |
| write_verified | 0.0 |
| generate | 18.5 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 72695 |
| vmess | 21808 |
| shadowsocks | 14641 |
| trojan | 11203 |
| hysteria2 | 2914 |
| tuic | 291 |
| shadowsocksr | 247 |
| http | 177 |
| socks | 152 |
| anytls | 78 |
| hysteria | 49 |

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
| 73.98 | http | 211.1 | 503.8 | 22.89 | 0.0 | 0.0 | 13.97 | 19.62 | ermaozi | 172.64.68.89 |
| 73.81 | http | 196.7 | 507.6 | 23.22 | 0.0 | 0.0 | 13.97 | 19.62 | ermaozi | 138.199.35.200 |
| 72.84 | http | 260.2 | 650.7 | 21.75 | 0.0 | 0.0 | 13.97 | 19.62 | ermaozi | 172.64.69.89 |
| 72.34 | http | 260.5 | 699.3 | 21.75 | 0.0 | 0.0 | 13.97 | 19.62 | ermaozi | 138.199.35.219 |
| 71.99 | shadowsocks | 197.7 | 484.8 | 23.2 | 0.0 | 5.58 | 10.91 | 16.3 | dragon | 108.181.9.202 |
| 71.81 | shadowsocks | 220.6 | 540.9 | 22.67 | 0.0 | 5.93 | 10.91 | 16.3 | dragon | 173.244.56.9 |
| 71.6 | shadowsocks | 195.1 | 524.9 | 23.26 | 0.0 | 5.63 | 10.91 | 16.3 | dragon | 95.215.201.18 |
| 69.64 | shadowsocks | 268.8 | 685.9 | 21.56 | 0.0 | 5.37 | 10.91 | 16.3 | dragon | 137.184.89.151 |
| 69.07 | hysteria2 | 251.7 | 556.5 | 21.95 | 0.0 | 0.0 | 12.39 | 16.3 | dragon | 66.94.121.46 |
| 67.67 | http | 241.8 | 637.8 | 22.18 | 0.0 | 0.0 | 13.97 | 19.62 | ermaozi | 138.199.35.208 |
| 67.53 | http | 235.1 | 627.1 | 22.34 | 0.0 | 0.0 | 13.97 | 19.62 | ermaozi | 138.199.35.206 |
| 67.32 | shadowsocks | 250.9 | 672.6 | 21.97 | 0.0 | 5.64 | 10.91 | 16.3 | dragon | 23.150.152.38 |
| 65.94 | hysteria2 | 282.1 | 782.6 | 21.25 | 0.0 | 0.0 | 12.39 | 16.3 | dragon | starlink-ft.251313.xyz |
| 65.41 | hysteria2 | 199.4 | 523.8 | 23.16 | 0.0 | 0.0 | 12.39 | 16.3 | dragon | 172.87.24.53 |
| 64.01 | shadowsocks | 325.8 | 702.8 | 20.24 | 0.0 | 5.2 | 10.91 | 16.3 | dragon | 172.111.36.123 |
| 64.0 | shadowsocks | 322.4 | 681.3 | 20.31 | 0.0 | 5.17 | 10.91 | 16.3 | dragon | 38.22.17.219 |
| 63.65 | shadowsocks | 316.6 | 708.3 | 20.45 | 0.0 | 3.07 | 10.91 | 16.3 | dragon | 108.181.88.2 |
| 62.94 | anytls | 207.5 | 520.8 | 22.97 | 0.0 | 0.0 | 11.67 | 16.3 | dragon | 104.223.109.230 |
| 61.76 | shadowsocks | 324.9 | 692.4 | 20.26 | 0.0 | 3.18 | 10.91 | 16.3 | dragon | 38.121.43.18 |
| 61.75 | shadowsocks | 324.7 | 793.2 | 20.26 | 0.0 | 5.34 | 10.91 | 16.3 | dragon | 38.143.66.146 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.939 | 0.957 | 23 | 475 | prefer |
| dragon | 0.897 | 0.818 | 325 | 44663 | prefer |
| ripaojiedian-freenode | 0.478 | 1.0 | 6 | 16 | observe |
| Au1rxx-base64 | 0.381 | 1.0 | 2 | 1743 | observe |
| tg-oneclickvpnkeys | 0.259 | 1.0 | 1 | 89 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4731 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12174 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8516 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5418 | observe |
| barry-far-vless | 0.255 | None | 0 | 5629 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4473 | observe |
| mheidari-all | 0.255 | None | 0 | 15217 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 39 |
| 204 | ClientOSError | - | 4 |
| speed | status | 403 | 4 |
| 204 | TimeoutError | - | 3 |
| cn-block | ClientOSError | - | 2 |
| cn-block | TimeoutError | - | 2 |
| speed | TimeoutError | - | 2 |
| 204 | ProxyError | - | 2 |
| geo | ClientOSError | - | 1 |
| geo | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 85 | 68 | - |
| global | False | 85 | 70 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
