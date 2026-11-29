# AutoNodes 每日报告

生成时间：2026-11-29 06:24:21

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 2/87 |
| 原始节点数 | 122583 |
| 去重后节点数 | 58448 |
| TCP 可达数 | 3000 |
| 真测通过数 | 66 |
| verified 输出数 | 66 |
| global 输出数 | 78 |
| all 输出数 | 58448 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 24.3 |
| fetch | 6.0 |
| generate | 23.2 |
| geo | 1.4 |
| probe | 97.0 |
| real_test | 61.6 |
| tcp | 203.1 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| http | 27 | 27 | 0 | 100.0% |
| hysteria2 | 12 | 10 | 2 | 83.3% |
| shadowsocks | 287 | 216 | 71 | 75.3% |
| socks | 5 | 5 | 0 | 100.0% |
| vless | 36 | 29 | 7 | 80.6% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 53 |
| cn-block:TimeoutError | 9 |
| cn-block:ClientOSError | 7 |
| speed:TimeoutError | 5 |
| 204:TimeoutError | 3 |
| 204:ClientOSError | 2 |
| 204:ProxyError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 16543 |
| ConnectionRefusedError | 2566 |
| gaierror | 797 |
| OSError | 386 |
| SSRFBlocked | 5 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.983 | prefer | 27 | 1.0 | 429 |
| dragon | 0.842 | prefer | 339 | 0.764 | 44682 |
| Surfboard-tg-mixed | 0.335 | observe | 1 | 1.0 | 8292 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4978 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3999 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11744 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5426 |
| barry-far-vless | 0.255 | observe | 0 | None | 5647 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4411 |
| mheidari-all | 0.255 | observe | 0 | None | 14042 |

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
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |
| tg-ShadowsocksM | 0.175 | observe | 0 | None | 0 | 4 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 478 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 473 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 356 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 334 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 333 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 325 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 303 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 298 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 222 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 209 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.764 | 259 | 80 | 339 |
| Surfboard-tg-mixed | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 27 | 0 | 27 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44682 | yes | 5.51 | 0 |
| mheidari-all | 14042 | yes | 2.73 | 0 |
| SoliSpirit-all | 11744 | yes | 1.57 | 0 |
| Surfboard-tg-mixed | 8292 | yes | 3.32 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.13 | 0 |
| barry-far-vless | 5647 | yes | 0.87 | 0 |
| Surfboard-tg-vless | 5426 | yes | 2.37 | 0 |
| 10ium-ScrapeCategorize-Vless | 4978 | yes | 1.07 | 0 |
| mahdibland-V2RayAggregator | 4411 | yes | 2.06 | 0 |
| MatinGhanbari-all-sub | 3999 | yes | 0.92 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 53 |
| cn-block | 16 |
| 204 | 6 |
| speed | 5 |
