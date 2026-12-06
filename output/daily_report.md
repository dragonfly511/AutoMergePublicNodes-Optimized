# AutoNodes 每日报告

生成时间：2026-12-06 20:08:36

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 86/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 124224 |
| 去重后节点数 | 59337 |
| TCP 可达数 | 3000 |
| 真测通过数 | 85 |
| verified 输出数 | 85 |
| global 输出数 | 85 |
| all 输出数 | 59337 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 30.8 |
| fetch | 6.0 |
| generate | 23.1 |
| geo | 1.2 |
| probe | 109.6 |
| real_test | 65.1 |
| tcp | 197.9 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 7 | 6 | 1 | 85.7% |
| http | 27 | 26 | 1 | 96.3% |
| hysteria2 | 21 | 18 | 3 | 85.7% |
| shadowsocks | 240 | 175 | 65 | 72.9% |
| vless | 1 | 0 | 1 | 0.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 52 |
| speed:TimeoutError | 5 |
| speed:status | 4 |
| 204:ProxyError | 3 |
| cn-block:ClientOSError | 3 |
| 204:TimeoutError | 1 |
| geo:TimeoutError | 1 |
| geo:ClientOSError | 1 |
| 204:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 16520 |
| ConnectionRefusedError | 2680 |
| gaierror | 708 |
| OSError | 337 |
| SSRFBlocked | 4 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.981 | prefer | 25 | 1.0 | 441 |
| dragon | 0.815 | prefer | 266 | 0.737 | 45152 |
| Surfboard-tg-mixed | 0.335 | observe | 1 | 1.0 | 8516 |
| tg-oneclickvpnkeys | 0.314 | observe | 2 | 1.0 | 74 |
| ermaozi-get_subscribe | 0.27 | observe | 1 | 1.0 | 379 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4731 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11987 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5418 |
| barry-far-vless | 0.255 | observe | 0 | None | 5546 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-golestan_vpn | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 10 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 489 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 484 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 367 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 345 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 344 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 336 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 314 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 309 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 233 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 220 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| mahdibland-V2RayAggregator | 0.0 | 0 | 1 | 1 |
| dragon | 0.737 | 196 | 70 | 266 |
| Surfboard-tg-mixed | 1.0 | 1 | 0 | 1 |
| ermaozi-get_subscribe | 1.0 | 1 | 0 | 1 |
| tg-oneclickvpnkeys | 1.0 | 2 | 0 | 2 |
| ermaozi | 1.0 | 25 | 0 | 25 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 45152 | yes | 5.56 | 0 |
| mheidari-all | 14917 | yes | 4.19 | 0 |
| SoliSpirit-all | 12272 | yes | 2.18 | 0 |
| Surfboard-tg-mixed | 8516 | yes | 3.25 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.69 | 0 |
| barry-far-vless | 5546 | yes | 1.78 | 0 |
| Surfboard-tg-vless | 5418 | yes | 2.81 | 0 |
| 10ium-ScrapeCategorize-Vless | 4731 | yes | 1.91 | 0 |
| mahdibland-V2RayAggregator | 4449 | yes | 0.09 | 0 |
| MatinGhanbari-all-sub | 3997 | yes | 1.46 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 低通过率协议
| 协议 | 通过率 |
| --- | --- |
| vless | 0.0 |

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 52 |
| speed | 9 |
| 204 | 5 |
| cn-block | 3 |
| geo | 2 |
