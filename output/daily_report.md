# AutoNodes 每日报告

生成时间：2026-12-08 01:40:03

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | critical |
| 健康检查通过 | False |
| 健康源数量 | 86/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 124314 |
| 去重后节点数 | 59303 |
| TCP 可达数 | 3000 |
| 真测通过数 | 114 |
| verified 输出数 | 114 |
| global 输出数 | 114 |
| all 输出数 | 59303 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 31.0 |
| fetch | 8.3 |
| generate | 30.8 |
| geo | 1.6 |
| probe | 108.3 |
| real_test | 53.2 |
| tcp | 196.5 |
| write_verified | 0.1 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 1 | 1 | 0 | 100.0% |
| http | 34 | 33 | 1 | 97.1% |
| hysteria2 | 16 | 16 | 0 | 100.0% |
| shadowsocks | 332 | 306 | 26 | 92.2% |
| trojan | 5 | 4 | 1 | 80.0% |
| vless | 1 | 0 | 1 | 0.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 22 |
| speed:TimeoutError | 3 |
| geo:ClientOSError | 1 |
| 204:ClientOSError | 1 |
| cn-block:ClientOSError | 1 |
| speed:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 15593 |
| ConnectionRefusedError | 2640 |
| gaierror | 950 |
| OSError | 332 |
| SSRFBlocked | 7 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.997 | prefer | 349 | 0.92 | 44663 |
| ermaozi | 0.967 | prefer | 37 | 0.973 | 446 |
| mheidari-all | 0.391 | observe | 2 | 1.0 | 15548 |
| Surfboard-tg-mixed | 0.335 | observe | 1 | 1.0 | 8395 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4750 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3999 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12341 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5364 |
| barry-far-vless | 0.255 | observe | 0 | None | 5572 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4473 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-golestan_vpn | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 11 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 491 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 486 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 369 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 347 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 346 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 338 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 316 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 311 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 235 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 222 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.92 | 321 | 28 | 349 |
| ermaozi | 0.973 | 36 | 1 | 37 |
| Surfboard-tg-mixed | 1.0 | 1 | 0 | 1 |
| mheidari-all | 1.0 | 2 | 0 | 2 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44663 | yes | 7.73 | 0 |
| mheidari-all | 15548 | yes | 5.91 | 0 |
| SoliSpirit-all | 12341 | yes | 3.42 | 0 |
| Surfboard-tg-mixed | 8395 | yes | 3.97 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.41 | 0 |
| barry-far-vless | 5572 | yes | 1.27 | 0 |
| Surfboard-tg-vless | 5364 | yes | 3.48 | 0 |
| 10ium-ScrapeCategorize-Vless | 4750 | yes | 2.51 | 0 |
| mahdibland-V2RayAggregator | 4473 | yes | 3.07 | 0 |
| MatinGhanbari-all-sub | 3999 | yes | 1.08 | 0 |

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
| test_one_timeout | 22 |
| speed | 4 |
| geo | 1 |
| 204 | 1 |
| cn-block | 1 |
