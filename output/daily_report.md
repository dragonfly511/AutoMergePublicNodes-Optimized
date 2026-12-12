# AutoNodes 每日报告

生成时间：2026-12-12 05:33:45

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 88/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 122931 |
| 去重后节点数 | 58982 |
| TCP 可达数 | 3000 |
| 真测通过数 | 67 |
| verified 输出数 | 67 |
| global 输出数 | 68 |
| all 输出数 | 58982 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 28.1 |
| fetch | 8.7 |
| generate | 30.3 |
| geo | 1.8 |
| probe | 105.2 |
| real_test | 62.9 |
| tcp | 207.5 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 4 | 4 | 0 | 100.0% |
| http | 19 | 18 | 1 | 94.7% |
| hysteria2 | 15 | 13 | 2 | 86.7% |
| shadowsocks | 269 | 209 | 60 | 77.7% |
| trojan | 2 | 1 | 1 | 50.0% |
| vless | 14 | 4 | 10 | 28.6% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 48 |
| geo:ClientOSError | 8 |
| speed:TimeoutError | 7 |
| speed:ClientOSError | 3 |
| 204:TimeoutError | 3 |
| 204:ProxyError | 3 |
| cn-block:ClientOSError | 2 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 17008 |
| ConnectionRefusedError | 2537 |
| gaierror | 598 |
| OSError | 345 |
| SSRFBlocked | 5 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.838 | prefer | 304 | 0.76 | 44447 |
| zhangkai | 0.809 | prefer | 17 | 0.941 | 27 |
| ermaozi-get_subscribe | 0.324 | observe | 2 | 1.0 | 326 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4899 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12840 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8258 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5317 |
| barry-far-vless | 0.255 | observe | 0 | None | 5575 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4486 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 8 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |
| tg-ShadowsocksM | 0.175 | observe | 0 | None | 0 | 6 |
| tg-VmessProtocol | 0.175 | observe | 0 | None | 0 | 2 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 497 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 492 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 375 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 353 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 352 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 344 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 322 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 317 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 241 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 228 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.76 | 231 | 73 | 304 |
| zhangkai | 0.941 | 16 | 1 | 17 |
| ermaozi-get_subscribe | 1.0 | 2 | 0 | 2 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44447 | yes | 7.84 | 0 |
| mheidari-all | 14632 | yes | 5.64 | 0 |
| SoliSpirit-all | 12840 | yes | 2.96 | 0 |
| Surfboard-tg-mixed | 8258 | yes | 3.84 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.47 | 0 |
| barry-far-vless | 5575 | yes | 1.79 | 0 |
| Surfboard-tg-vless | 5317 | yes | 3.61 | 0 |
| 10ium-ScrapeCategorize-Vless | 4899 | yes | 2.03 | 0 |
| mahdibland-V2RayAggregator | 4486 | yes | 3.19 | 0 |
| MatinGhanbari-all-sub | 3997 | yes | 1.6 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 48 |
| speed | 10 |
| geo | 8 |
| 204 | 6 |
| cn-block | 2 |
