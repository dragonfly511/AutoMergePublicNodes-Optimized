# AutoNodes 每日报告

生成时间：2026-11-29 20:13:22

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 2/87 |
| 原始节点数 | 122773 |
| 去重后节点数 | 58747 |
| TCP 可达数 | 3000 |
| 真测通过数 | 38 |
| verified 输出数 | 38 |
| global 输出数 | 38 |
| all 输出数 | 58747 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 24.0 |
| fetch | 8.6 |
| generate | 30.2 |
| geo | 1.4 |
| probe | 95.4 |
| real_test | 23.6 |
| tcp | 210.7 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| http | 27 | 25 | 2 | 92.6% |
| hysteria2 | 12 | 9 | 3 | 75.0% |
| socks | 4 | 2 | 2 | 50.0% |
| vless | 46 | 38 | 8 | 82.6% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 11 |
| 204:ProxyError | 1 |
| cn-block:ClientOSError | 1 |
| 204:TimeoutError | 1 |
| speed:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 17176 |
| ConnectionRefusedError | 2572 |
| gaierror | 579 |
| OSError | 375 |
| SSRFBlocked | 4 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.914 | prefer | 27 | 0.926 | 442 |
| dragon | 0.858 | prefer | 61 | 0.787 | 44682 |
| Surfboard-tg-mixed | 0.335 | observe | 1 | 1.0 | 8271 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4864 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11937 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5416 |
| barry-far-vless | 0.255 | observe | 0 | None | 5597 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4407 |
| mheidari-all | 0.255 | observe | 0 | None | 14300 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-DirectVPN | 0.175 | observe | 0 | None | 0 | 12 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 479 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 474 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 357 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 335 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 334 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 326 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 304 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 299 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 223 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 210 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.787 | 48 | 13 | 61 |
| ermaozi | 0.926 | 25 | 2 | 27 |
| Surfboard-tg-mixed | 1.0 | 1 | 0 | 1 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44682 | yes | 7.73 | 0 |
| mheidari-all | 14300 | yes | 5.53 | 0 |
| SoliSpirit-all | 11937 | yes | 2.95 | 0 |
| Surfboard-tg-mixed | 8271 | yes | 4.17 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.98 | 0 |
| barry-far-vless | 5597 | yes | 0.73 | 0 |
| Surfboard-tg-vless | 5416 | yes | 3.44 | 0 |
| 10ium-ScrapeCategorize-Vless | 4864 | yes | 0.95 | 0 |
| mahdibland-V2RayAggregator | 4407 | yes | 3.05 | 0 |
| MatinGhanbari-all-sub | 3997 | yes | 2.06 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 11 |
| 204 | 2 |
| cn-block | 1 |
| speed | 1 |
