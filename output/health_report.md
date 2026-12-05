# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-05 20:08:27 |
| 运行耗时 | 383.6s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 123821 |
| 去重后节点 | 59376 |
| TCP 可达 | 3000 |
| 真实可用 | 71 |
| Verified 输出 | 71 |
| Global 输出 | 73 |
| All 输出 | 59376 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 5.4 |
| geo | 0.9 |
| tcp | 177.7 |
| probe | 96.7 |
| real_test | 58.4 |
| china_check | 25.8 |
| write_verified | 0.0 |
| generate | 18.6 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73247 |
| vmess | 21720 |
| shadowsocks | 13955 |
| trojan | 11199 |
| hysteria2 | 2797 |
| tuic | 291 |
| shadowsocksr | 249 |
| socks | 148 |
| http | 110 |
| anytls | 58 |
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
| 73.72 | shadowsocks | 236.5 | 654.4 | 22.3 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 138.197.89.234 |
| 73.6 | shadowsocks | 263.6 | 631.5 | 21.68 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 38.99.82.34 |
| 73.18 | shadowsocks | 260.1 | 645.9 | 21.76 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 167.88.63.99 |
| 72.72 | shadowsocks | 279.8 | 711.2 | 21.3 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 38.91.107.57 |
| 72.63 | shadowsocks | 283.4 | 699.8 | 21.22 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 169.197.140.247 |
| 72.6 | shadowsocks | 285.1 | 712.1 | 21.18 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 193.151.160.9 |
| 72.44 | shadowsocks | 291.9 | 734.6 | 21.02 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 193.151.160.18 |
| 72.22 | shadowsocks | 265.9 | 655.8 | 21.62 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 172.111.36.123 |
| 72.21 | hysteria2 | 284.8 | 577.9 | 21.19 | 0.0 | 7.62 | 12.19 | 15.0 | dragon | 172.87.24.53 |
| 71.63 | http | 323.0 | 874.0 | 20.3 | 0.0 | 0.0 | 14.35 | 19.48 | ermaozi | 172.64.69.89 |
| 71.63 | shadowsocks | 326.8 | 819.1 | 20.21 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 38.22.17.214 |
| 71.5 | shadowsocks | 230.3 | 664.4 | 22.45 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 185.230.230.18 |
| 71.3 | shadowsocks | 341.3 | 877.3 | 19.88 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 38.22.17.129 |
| 71.13 | shadowsocks | 348.4 | 900.9 | 19.71 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 167.88.63.39 |
| 71.13 | shadowsocks | 348.6 | 903.9 | 19.71 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 38.22.17.219 |
| 71.0 | shadowsocks | 354.3 | 875.6 | 19.58 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 38.121.43.225 |
| 70.44 | shadowsocks | 359.5 | 902.3 | 19.46 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 38.91.107.19 |
| 70.31 | shadowsocks | 383.9 | 985.5 | 18.89 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 38.91.107.188 |
| 70.28 | shadowsocks | 385.3 | 991.2 | 18.86 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 66.163.125.120 |
| 69.81 | shadowsocks | 427.1 | 1129.5 | 17.89 | 0.0 | 10.0 | 10.92 | 15.0 | dragon | 15.204.247.244 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.837 | 1.0 | 16 | 385 | prefer |
| dragon | 0.793 | 0.714 | 280 | 45153 | prefer |
| ermaozi-get_subscribe | 0.324 | 1.0 | 2 | 311 | observe |
| tg-oneclickvpnkeys | 0.259 | 1.0 | 1 | 108 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4657 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12238 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8216 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5315 | observe |
| barry-far-vless | 0.255 | None | 0 | 5534 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4437 | observe |
| mheidari-all | 0.255 | None | 0 | 14828 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-clash | 0.246 | None | 0 | 1774 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 62 |
| speed | TimeoutError | - | 6 |
| 204 | ClientOSError | - | 3 |
| cn-block | ClientOSError | - | 2 |
| speed | ClientOSError | - | 2 |
| 204 | ProxyError | - | 2 |
| sing-box exited 1 |  [31mFATAL[0m[0000] start service: start inbound: start inbound/socks[socks-in]: listen tcp 127.0.0.1:42484: bind: address already in use | - | 1 |
| 204 | TimeoutError | - | 1 |
| cn-block | TimeoutError | - | 1 |
| cn-block | ProxyError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 96 | 71 | - |
| global | False | 102 | 73 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
