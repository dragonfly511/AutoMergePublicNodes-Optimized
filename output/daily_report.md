# AutoNodes 每日报告

生成时间：2026-11-30 07:03:25

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 2/87 |
| 原始节点数 | 121913 |
| 去重后节点数 | 57489 |
| TCP 可达数 | 3000 |
| 真测通过数 | 46 |
| verified 输出数 | 46 |
| global 输出数 | 48 |
| all 输出数 | 57489 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 23.9 |
| fetch | 5.0 |
| generate | 19.3 |
| geo | 1.3 |
| probe | 69.9 |
| real_test | 32.5 |
| tcp | 206.7 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 1 | 0 | 1 | 0.0% |
| http | 27 | 27 | 0 | 100.0% |
| hysteria2 | 15 | 14 | 1 | 93.3% |
| shadowsocks | 9 | 9 | 0 | 100.0% |
| socks | 4 | 2 | 2 | 50.0% |
| vless | 56 | 36 | 20 | 64.3% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 15 |
| 204:ProxyError | 3 |
| speed:ClientOSError | 2 |
| geo:ClientOSError | 1 |
| cn-block:ClientOSError | 1 |
| cn-block:ProxyError | 1 |
| cn-block:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 16505 |
| ConnectionRefusedError | 2402 |
| gaierror | 580 |
| OSError | 334 |
| SSRFBlocked | 5 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.983 | prefer | 27 | 1.0 | 427 |
| dragon | 0.798 | prefer | 83 | 0.723 | 44011 |
| mheidari-all | 0.335 | observe | 1 | 1.0 | 14114 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4864 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11874 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8271 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5416 |
| barry-far-vless | 0.255 | observe | 0 | None | 5597 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4435 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| ermaozi-get_subscribe | 0.142 | observe | 1 | 0.0 | 0 | 372 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 11 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 480 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 475 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 358 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 336 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 335 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 327 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 305 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 300 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 224 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 211 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| ermaozi-get_subscribe | 0.0 | 0 | 1 | 1 |
| dragon | 0.723 | 60 | 23 | 83 |
| mheidari-all | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 27 | 0 | 27 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44011 | yes | 4.28 | 0 |
| mheidari-all | 14114 | yes | 3.18 | 0 |
| SoliSpirit-all | 11874 | yes | 0.43 | 0 |
| Surfboard-tg-mixed | 8271 | yes | 2.21 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.34 | 0 |
| barry-far-vless | 5597 | yes | 0.73 | 0 |
| Surfboard-tg-vless | 5416 | yes | 1.83 | 0 |
| 10ium-ScrapeCategorize-Vless | 4864 | yes | 0.84 | 0 |
| mahdibland-V2RayAggregator | 4435 | yes | 0.47 | 0 |
| MatinGhanbari-all-sub | 3997 | yes | 0.5 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 低通过率协议
| 协议 | 通过率 |
| --- | --- |
| anytls | 0.0 |

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 15 |
| 204 | 3 |
| cn-block | 3 |
| speed | 2 |
| geo | 1 |
