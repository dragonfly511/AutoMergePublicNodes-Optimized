# AutoNodes 每日报告

生成时间：2026-12-04 07:45:59

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 85/108 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 2/87 |
| 原始节点数 | 123673 |
| 去重后节点数 | 59460 |
| TCP 可达数 | 3000 |
| 真测通过数 | 79 |
| verified 输出数 | 79 |
| global 输出数 | 83 |
| all 输出数 | 59460 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 33.7 |
| fetch | 8.1 |
| generate | 28.6 |
| geo | 1.7 |
| probe | 121.0 |
| real_test | 61.2 |
| tcp | 217.8 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 5 | 3 | 2 | 60.0% |
| http | 38 | 28 | 10 | 73.7% |
| hysteria2 | 7 | 7 | 0 | 100.0% |
| shadowsocks | 260 | 197 | 63 | 75.8% |
| socks | 2 | 1 | 1 | 50.0% |
| trojan | 4 | 3 | 1 | 75.0% |
| vless | 1 | 1 | 0 | 100.0% |
| vmess | 1 | 0 | 1 | 0.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 41 |
| 204:ProxyError | 8 |
| geo:ProxyError | 7 |
| speed:TimeoutError | 7 |
| cn-block:ClientOSError | 4 |
| speed:ProxyError | 3 |
| speed:ClientOSError | 3 |
| 204:ClientOSError | 2 |
| geo:ClientOSError | 1 |
| cn-block:TimeoutError | 1 |
| speed:ClientPayloadError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 17839 |
| ConnectionRefusedError | 2647 |
| gaierror | 493 |
| OSError | 333 |
| ConnectionResetError | 1 |
| SSRFBlocked | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.834 | prefer | 278 | 0.755 | 45596 |
| ermaozi | 0.75 | prefer | 39 | 0.744 | 460 |
| xiaoji235-airport-v2ray-all | 0.335 | observe | 1 | 1.0 | 6752 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4685 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11979 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8051 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5477 |
| barry-far-vless | 0.255 | observe | 0 | None | 5695 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4457 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| chromego_merge | 0.025 | observe | 0 | None | 1 | 0 |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 10 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 484 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 479 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 362 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 340 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 339 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 331 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 309 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 304 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 228 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 215 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| ermaozi | 0.744 | 29 | 10 | 39 |
| dragon | 0.755 | 210 | 68 | 278 |
| xiaoji235-airport-v2ray-all | 1.0 | 1 | 0 | 1 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 45596 | yes | 7.12 | 0 |
| mheidari-all | 14788 | yes | 4.99 | 0 |
| SoliSpirit-all | 11979 | yes | 4.38 | 0 |
| Surfboard-tg-mixed | 8051 | yes | 1.23 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 3.31 | 0 |
| barry-far-vless | 5695 | yes | 2.28 | 0 |
| Surfboard-tg-vless | 5477 | yes | 4.5 | 0 |
| 10ium-ScrapeCategorize-Vless | 4685 | yes | 2.48 | 0 |
| mahdibland-V2RayAggregator | 4457 | yes | 1.33 | 0 |
| MatinGhanbari-all-sub | 3998 | yes | 2.56 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 低通过率协议
| 协议 | 通过率 |
| --- | --- |
| vmess | 0.0 |

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 41 |
| speed | 14 |
| 204 | 10 |
| geo | 8 |
| cn-block | 5 |
