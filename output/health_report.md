# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-09 03:31:24 |
| 运行耗时 | 363.7s |
| 订阅源总数 | 108 |
| 健康订阅源 | 87 |
| 原始节点 | 124332 |
| 去重后节点 | 59912 |
| TCP 可达 | 3000 |
| 真实可用 | 74 |
| Verified 输出 | 74 |
| Global 输出 | 75 |
| All 输出 | 59912 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 5.5 |
| geo | 1.6 |
| tcp | 204.1 |
| probe | 70.0 |
| real_test | 40.6 |
| china_check | 22.8 |
| write_verified | 0.0 |
| generate | 19.1 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 73861 |
| vmess | 21773 |
| shadowsocks | 13772 |
| trojan | 11348 |
| hysteria2 | 2814 |
| shadowsocksr | 212 |
| socks | 191 |
| http | 173 |
| anytls | 74 |
| tuic | 58 |
| hysteria | 56 |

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
| 71.01 | http | 253.8 | 592.5 | 21.9 | 0.0 | 0.0 | 14.21 | 17.4 | ermaozi | 172.64.69.89 |
| 68.33 | hysteria2 | 284.1 | 553.5 | 21.2 | 0.0 | 8.45 | 12.5 | 15.8 | dragon | 179.254.186.152 |
| 66.15 | vless | 300.4 | 626.1 | 20.83 | 0.0 | 9.29 | 11.25 | 15.8 | dragon | 172.67.128.201 |
| 65.96 | vless | 324.6 | 602.4 | 20.26 | 0.0 | 10.0 | 11.25 | 15.8 | dragon | 104.17.80.176 |
| 65.69 | hysteria2 | 493.1 | 1023.1 | 16.36 | 0.0 | 7.87 | 12.5 | 15.8 | dragon | 5.129.235.85 |
| 65.09 | vless | 337.2 | 580.7 | 19.97 | 0.0 | 10.0 | 11.25 | 15.8 | dragon | 172.67.67.178 |
| 64.83 | vless | 310.2 | 720.4 | 20.6 | 0.0 | 7.21 | 11.25 | 15.8 | dragon | 104.17.120.22 |
| 64.03 | hysteria2 | 516.5 | 1055.8 | 15.82 | 0.0 | 7.95 | 12.5 | 15.8 | dragon | 31.58.118.183 |
| 63.83 | http | 360.7 | 788.9 | 19.43 | 0.0 | 0.0 | 14.21 | 17.4 | ermaozi | 38.95.111.226 |
| 63.18 | vless | 402.9 | 661.7 | 18.45 | 0.0 | 10.0 | 11.25 | 15.8 | dragon | 104.24.30.89 |
| 62.8 | vless | 398.3 | 915.3 | 18.56 | 0.0 | 7.49 | 11.25 | 15.8 | dragon | 206.223.233.65 |
| 62.4 | vless | 301.1 | 605.7 | 20.81 | 0.0 | 5.51 | 11.25 | 15.8 | dragon | 172.64.145.202 |
| 62.34 | hysteria2 | 263.6 | 493.0 | 21.68 | 0.0 | 0.0 | 12.5 | 15.8 | dragon | 64.83.0.161 |
| 62.11 | vless | 460.9 | 713.2 | 17.11 | 0.0 | 10.0 | 11.25 | 15.8 | dragon | 104.21.77.142 |
| 61.88 | vless | 462.0 | 602.0 | 17.08 | 0.0 | 10.0 | 11.25 | 15.8 | dragon | 172.64.88.98 |
| 61.57 | hysteria2 | 513.9 | 1033.4 | 15.88 | 0.0 | 7.69 | 12.5 | 15.8 | dragon | 146.103.102.187 |
| 61.37 | vless | 355.3 | 769.3 | 19.55 | 0.0 | 10.0 | 11.25 | 15.8 | dragon | 104.24.31.89 |
| 61.37 | shadowsocks | 418.4 | 1018.1 | 18.09 | 0.0 | 4.16 | 10.43 | 15.8 | dragon | 15.204.246.108 |
| 61.19 | shadowsocks | 475.5 | 1221.2 | 16.77 | 0.0 | 4.56 | 10.43 | 15.8 | dragon | 15.235.121.109 |
| 61.15 | hysteria2 | 428.6 | 853.3 | 17.86 | 0.0 | 7.92 | 12.5 | 15.8 | dragon | 51.15.19.206 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.629 | 0.55 | 180 | 45171 | observe |
| ermaozi | 0.542 | 0.526 | 38 | 429 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4804 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12169 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8356 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5351 | observe |
| barry-far-vless | 0.255 | None | 0 | 5570 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4516 | observe |
| mheidari-all | 0.255 | None | 0 | 15103 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.243 | None | 0 | 1699 | observe |
| Au1rxx-clash | 0.243 | None | 0 | 1699 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 30 |
| speed | status | 403 | 24 |
| speed | ClientOSError | - | 21 |
| geo | ClientOSError | - | 16 |
| 204 | ProxyError | - | 3 |
| 204 | TimeoutError | - | 1 |
| cn-block | TimeoutError | - | 1 |
| geo | ProxyError | - | 1 |
| 204 | ClientOSError | - | 1 |
| cn-block | ProxyError | - | 1 |
| cn-block | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 62 | 74 | - |
| global | False | 63 | 75 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
