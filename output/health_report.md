# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-11-29 20:12:28 |
| 运行耗时 | 393.9s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 122773 |
| 去重后节点 | 58747 |
| TCP 可达 | 3000 |
| 真实可用 | 38 |
| Verified 输出 | 38 |
| Global 输出 | 38 |
| All 输出 | 58747 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.6 |
| geo | 1.4 |
| tcp | 210.7 |
| probe | 95.4 |
| real_test | 23.6 |
| china_check | 24.0 |
| write_verified | 0.0 |
| generate | 30.2 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73771 |
| vmess | 19637 |
| shadowsocks | 13592 |
| trojan | 12085 |
| hysteria2 | 2804 |
| tuic | 274 |
| shadowsocksr | 207 |
| socks | 163 |
| http | 132 |
| anytls | 62 |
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
| 73.97 | vless | 349.9 | 819.4 | 19.68 | 0.0 | 10.0 | 11.84 | 16.84 | dragon | 172.233.139.98 |
| 73.17 | http | 269.7 | 690.4 | 21.53 | 0.0 | 0.0 | 14.48 | 19.66 | ermaozi | 172.64.69.89 |
| 70.76 | hysteria2 | 200.8 | 559.2 | 23.13 | 0.0 | 0.0 | 11.79 | 16.84 | dragon | 66.94.121.46 |
| 70.23 | http | 271.4 | 573.5 | 21.5 | 0.0 | 0.0 | 14.48 | 19.66 | ermaozi | usgp1-cdn-route.couldflare-cdn.com |
| 69.72 | http | 268.7 | 570.3 | 21.56 | 0.0 | 0.0 | 14.48 | 19.66 | ermaozi | 138.199.35.200 |
| 68.55 | http | 318.0 | 714.5 | 20.42 | 0.0 | 0.0 | 14.48 | 19.66 | ermaozi | 38.95.111.226 |
| 66.94 | vless | 500.1 | 1038.9 | 16.2 | 0.0 | 10.0 | 11.84 | 16.84 | dragon | 169.40.42.163 |
| 66.86 | hysteria2 | 237.6 | 543.6 | 22.28 | 0.0 | 0.0 | 11.79 | 16.84 | dragon | 172.87.24.53 |
| 66.75 | vless | 467.3 | 977.1 | 16.96 | 0.0 | 10.0 | 11.84 | 16.84 | dragon | 169.40.42.74 |
| 66.58 | vless | 395.4 | 754.1 | 18.63 | 0.0 | 10.0 | 11.84 | 16.84 | dragon | 74.208.55.79 |
| 66.11 | vless | 522.4 | 1081.6 | 15.68 | 0.0 | 10.0 | 11.84 | 16.84 | dragon | 169.40.42.35 |
| 65.06 | vless | 469.7 | 1032.3 | 16.91 | 0.0 | 9.68 | 11.84 | 16.84 | dragon | 45.138.100.248 |
| 65.03 | hysteria2 | 318.5 | 809.5 | 20.4 | 0.0 | 0.0 | 11.79 | 16.84 | dragon | 23.94.78.254 |
| 64.91 | http | 335.9 | 688.8 | 20.0 | 0.0 | 0.0 | 14.48 | 19.66 | ermaozi | 23.133.176.14 |
| 64.14 | vless | 519.1 | 1120.9 | 15.76 | 0.0 | 10.0 | 11.84 | 16.84 | dragon | 169.40.42.231 |
| 63.93 | http | 263.9 | 562.4 | 21.67 | 0.0 | 0.0 | 14.48 | 19.66 | ermaozi | 138.199.35.219 |
| 63.03 | vless | 409.0 | 345.4 | 18.31 | 2.05 | 7.05 | 11.84 | 16.84 | dragon | 8.217.1.203 |
| 62.51 | vless | 766.0 | 1717.5 | 10.05 | 0.0 | 10.0 | 11.84 | 16.84 | dragon | 169.40.42.229 |
| 62.44 | vless | 409.8 | 344.7 | 18.29 | 2.07 | 6.37 | 11.84 | 16.84 | dragon | 8.210.92.38 |
| 62.32 | vless | 583.7 | 590.2 | 14.27 | 0.0 | 9.16 | 11.84 | 16.84 | dragon | 139.162.27.96 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.914 | 0.926 | 27 | 442 | prefer |
| dragon | 0.858 | 0.787 | 61 | 44682 | prefer |
| Surfboard-tg-mixed | 0.335 | 1.0 | 1 | 8271 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4864 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11937 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5416 | observe |
| barry-far-vless | 0.255 | None | 0 | 5597 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4407 | observe |
| mheidari-all | 0.255 | None | 0 | 14300 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.245 | None | 0 | 1751 | observe |
| Au1rxx-clash | 0.245 | None | 0 | 1751 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 11 |
| 204 | ProxyError | - | 1 |
| cn-block | ClientOSError | - | 1 |
| 204 | TimeoutError | - | 1 |
| speed | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 66 | 38 | - |
| global | False | 78 | 38 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
