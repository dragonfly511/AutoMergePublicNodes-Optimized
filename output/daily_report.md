# AutoNodes 每日报告

生成时间：2026-12-11 09:07:43

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 124023 |
| 去重后节点数 | 59158 |
| TCP 可达数 | 3000 |
| 真测通过数 | 72 |
| verified 输出数 | 72 |
| global 输出数 | 73 |
| all 输出数 | 59158 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 33.0 |
| fetch | 7.7 |
| generate | 28.4 |
| geo | 1.8 |
| probe | 107.0 |
| real_test | 63.5 |
| tcp | 213.0 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 3 | 2 | 1 | 66.7% |
| http | 19 | 19 | 0 | 100.0% |
| hysteria2 | 28 | 25 | 3 | 89.3% |
| shadowsocks | 257 | 217 | 40 | 84.4% |
| trojan | 2 | 1 | 1 | 50.0% |
| vless | 2 | 1 | 1 | 50.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 37 |
| speed:TimeoutError | 5 |
| cn-block:TimeoutError | 3 |
| geo:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 17378 |
| ConnectionRefusedError | 2511 |
| gaierror | 426 |
| OSError | 336 |
| SSRFBlocked | 4 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.92 | prefer | 292 | 0.842 | 44447 |
| zhangkai | 0.856 | prefer | 17 | 1.0 | 27 |
| ermaozi-get_subscribe | 0.325 | observe | 2 | 1.0 | 344 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4901 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12694 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8288 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5358 |
| barry-far-vless | 0.255 | observe | 0 | None | 5580 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4486 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-ShadowsocksM | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 7 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 496 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 491 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 374 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 352 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 351 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 343 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 321 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 316 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 240 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 227 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.842 | 246 | 46 | 292 |
| ermaozi-get_subscribe | 1.0 | 2 | 0 | 2 |
| zhangkai | 1.0 | 17 | 0 | 17 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44447 | yes | 7.33 | 0 |
| mheidari-all | 15473 | yes | 5.72 | 0 |
| SoliSpirit-all | 12694 | yes | 2.8 | 0 |
| Surfboard-tg-mixed | 8288 | yes | 4.74 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.58 | 0 |
| barry-far-vless | 5580 | yes | 1.2 | 0 |
| Surfboard-tg-vless | 5358 | yes | 3.78 | 0 |
| 10ium-ScrapeCategorize-Vless | 4901 | yes | 1.03 | 0 |
| mahdibland-V2RayAggregator | 4486 | yes | 3.05 | 0 |
| MatinGhanbari-all-sub | 3998 | yes | 1.49 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 37 |
| speed | 5 |
| cn-block | 3 |
| geo | 1 |
