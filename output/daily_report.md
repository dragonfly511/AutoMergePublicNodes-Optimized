# AutoNodes 每日报告

生成时间：2026-12-01 01:32:16

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 86/108 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 2/87 |
| 原始节点数 | 122298 |
| 去重后节点数 | 57991 |
| TCP 可达数 | 3000 |
| 真测通过数 | 80 |
| verified 输出数 | 80 |
| global 输出数 | 80 |
| all 输出数 | 57991 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 31.7 |
| fetch | 5.7 |
| generate | 19.0 |
| geo | 1.1 |
| probe | 84.2 |
| real_test | 67.5 |
| tcp | 192.6 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| http | 20 | 20 | 0 | 100.0% |
| hysteria2 | 17 | 17 | 0 | 100.0% |
| shadowsocks | 321 | 268 | 53 | 83.5% |
| vless | 116 | 64 | 52 | 55.2% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 48 |
| speed:ClientOSError | 21 |
| speed:TimeoutError | 12 |
| speed:status | 11 |
| geo:ClientOSError | 7 |
| 204:ClientOSError | 2 |
| 204:TimeoutError | 2 |
| 204:ProxyError | 1 |
| cn-block:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 15118 |
| ConnectionRefusedError | 2574 |
| gaierror | 1280 |
| OSError | 573 |
| SSRFBlocked | 4 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.978 | prefer | 24 | 1.0 | 420 |
| dragon | 0.845 | prefer | 449 | 0.766 | 44011 |
| mheidari-all | 0.335 | observe | 1 | 1.0 | 14042 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4881 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12253 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8271 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5416 |
| barry-far-vless | 0.255 | observe | 0 | None | 5596 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4457 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 481 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 476 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 359 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 337 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 336 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 328 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 306 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 301 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 225 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 212 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.766 | 344 | 105 | 449 |
| mheidari-all | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 24 | 0 | 24 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44011 | yes | 4.91 | 0 |
| mheidari-all | 14042 | yes | 3.71 | 0 |
| SoliSpirit-all | 12253 | yes | 2.58 | 0 |
| Surfboard-tg-mixed | 8271 | yes | 2.32 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.3 | 0 |
| barry-far-vless | 5596 | yes | 1.74 | 0 |
| Surfboard-tg-vless | 5416 | yes | 2.46 | 0 |
| 10ium-ScrapeCategorize-Vless | 4881 | yes | 1.33 | 0 |
| mahdibland-V2RayAggregator | 4457 | yes | 0.9 | 0 |
| MatinGhanbari-all-sub | 3998 | yes | 1.79 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 48 |
| speed | 44 |
| geo | 7 |
| 204 | 5 |
| cn-block | 1 |
