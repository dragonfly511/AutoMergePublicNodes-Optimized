# AutoNodes 每日报告

生成时间：2026-12-04 20:35:59

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 2/87 |
| 原始节点数 | 123875 |
| 去重后节点数 | 59858 |
| TCP 可达数 | 3000 |
| 真测通过数 | 13 |
| verified 输出数 | 13 |
| global 输出数 | 15 |
| all 输出数 | 59858 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 21.8 |
| fetch | 5.4 |
| generate | 19.5 |
| geo | 0.8 |
| probe | 107.2 |
| real_test | 47.2 |
| tcp | 180.5 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 7 | 5 | 2 | 71.4% |
| http | 17 | 17 | 0 | 100.0% |
| hysteria2 | 9 | 8 | 1 | 88.9% |
| shadowsocks | 239 | 177 | 62 | 74.1% |
| vless | 6 | 4 | 2 | 66.7% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 58 |
| speed:TimeoutError | 5 |
| geo:ClientOSError | 1 |
| cn-block:ClientOSError | 1 |
| cn-block:TimeoutError | 1 |
| geo:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 14889 |
| ConnectionRefusedError | 2998 |
| gaierror | 1587 |
| OSError | 660 |
| SSRFBlocked | 6 |
| ConnectionResetError | 4 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.871 | prefer | 17 | 1.0 | 389 |
| dragon | 0.819 | prefer | 259 | 0.741 | 45596 |
| mheidari-all | 0.391 | observe | 2 | 1.0 | 14595 |
| xiaoji235-airport-v2ray-all | 0.335 | observe | 1 | 1.0 | 6752 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4685 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11978 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8051 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5477 |
| barry-far-vless | 0.255 | observe | 0 | None | 5685 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 6 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 485 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 480 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 363 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 341 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 340 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 332 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 310 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 305 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 229 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 216 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.741 | 192 | 67 | 259 |
| xiaoji235-airport-v2ray-all | 1.0 | 1 | 0 | 1 |
| mheidari-all | 1.0 | 2 | 0 | 2 |
| ermaozi | 1.0 | 17 | 0 | 17 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 45596 | yes | 4.85 | 0 |
| mheidari-all | 14595 | yes | 2.94 | 0 |
| SoliSpirit-all | 11978 | yes | 1.45 | 0 |
| Surfboard-tg-mixed | 8051 | yes | 2.21 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.81 | 0 |
| barry-far-vless | 5685 | yes | 0.83 | 0 |
| Surfboard-tg-vless | 5477 | yes | 2.01 | 0 |
| 10ium-ScrapeCategorize-Vless | 4685 | yes | 0.68 | 0 |
| mahdibland-V2RayAggregator | 4437 | yes | 1.77 | 0 |
| MatinGhanbari-all-sub | 3998 | yes | 0.88 | 0 |

## 趋势报警

| 类型 | 信息 |
| --- | --- |
| verified_drop_50pct | verified output dropped from 79 to 13 |
| real_ok_drop_50pct | real-test ok dropped from 79 to 13 |

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 58 |
| speed | 5 |
| geo | 2 |
| cn-block | 2 |
