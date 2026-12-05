# AutoNodes 每日报告

生成时间：2026-12-05 06:49:38

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 123457 |
| 去重后节点数 | 59021 |
| TCP 可达数 | 3000 |
| 真测通过数 | 96 |
| verified 输出数 | 96 |
| global 输出数 | 102 |
| all 输出数 | 59021 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 32.7 |
| fetch | 8.4 |
| generate | 30.5 |
| geo | 1.7 |
| probe | 121.4 |
| real_test | 79.0 |
| tcp | 200.4 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 6 | 2 | 4 | 33.3% |
| http | 44 | 43 | 1 | 97.7% |
| hysteria2 | 14 | 12 | 2 | 85.7% |
| shadowsocks | 281 | 205 | 76 | 73.0% |
| socks | 2 | 0 | 2 | 0.0% |
| trojan | 1 | 0 | 1 | 0.0% |
| vless | 44 | 15 | 29 | 34.1% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 78 |
| speed:TimeoutError | 11 |
| 204:ProxyError | 7 |
| geo:ClientOSError | 7 |
| cn-block:TimeoutError | 4 |
| cn-block:ClientOSError | 3 |
| speed:ClientOSError | 3 |
| 204:ClientOSError | 1 |
| 204:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 16088 |
| ConnectionRefusedError | 2610 |
| gaierror | 954 |
| OSError | 329 |
| SSRFBlocked | 4 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.974 | prefer | 44 | 0.977 | 428 |
| dragon | 0.75 | prefer | 347 | 0.671 | 45153 |
| xiaoji235-airport-v2ray-all | 0.335 | observe | 1 | 1.0 | 6752 |
| ripaojiedian-freenode | 0.256 | observe | 1 | 1.0 | 23 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4685 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12003 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8216 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5315 |
| barry-far-vless | 0.255 | observe | 0 | None | 5528 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 11 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |
| tg-ShadowsocksM | 0.175 | observe | 0 | None | 0 | 4 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 486 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 481 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 364 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 342 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 341 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 333 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 311 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 306 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 230 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 217 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.671 | 233 | 114 | 347 |
| ermaozi | 0.977 | 43 | 1 | 44 |
| xiaoji235-airport-v2ray-all | 1.0 | 1 | 0 | 1 |
| ripaojiedian-freenode | 1.0 | 1 | 0 | 1 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 45153 | yes | 7.71 | 0 |
| mheidari-all | 14776 | yes | 5.11 | 0 |
| SoliSpirit-all | 12003 | yes | 2.24 | 0 |
| Surfboard-tg-mixed | 8216 | yes | 3.45 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.87 | 0 |
| barry-far-vless | 5528 | yes | 1.87 | 0 |
| Surfboard-tg-vless | 5315 | yes | 3.66 | 0 |
| 10ium-ScrapeCategorize-Vless | 4685 | yes | 1.53 | 0 |
| mahdibland-V2RayAggregator | 4437 | yes | 2.43 | 0 |
| MatinGhanbari-all-sub | 3998 | yes | 1.67 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 低通过率协议
| 协议 | 通过率 |
| --- | --- |
| socks | 0.0 |
| trojan | 0.0 |

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 78 |
| speed | 14 |
| 204 | 9 |
| geo | 7 |
| cn-block | 7 |
