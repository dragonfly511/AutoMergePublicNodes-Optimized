# AutoNodes 每日报告

生成时间：2026-12-09 20:20:49

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 88/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 124384 |
| 去重后节点数 | 60525 |
| TCP 可达数 | 3000 |
| 真测通过数 | 61 |
| verified 输出数 | 61 |
| global 输出数 | 61 |
| all 输出数 | 60525 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 23.9 |
| fetch | 8.8 |
| generate | 30.9 |
| geo | 1.5 |
| probe | 112.8 |
| real_test | 61.4 |
| tcp | 204.7 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 5 | 3 | 2 | 60.0% |
| http | 21 | 21 | 0 | 100.0% |
| hysteria2 | 24 | 22 | 2 | 91.7% |
| shadowsocks | 273 | 220 | 53 | 80.6% |
| socks | 4 | 2 | 2 | 50.0% |
| vless | 1 | 0 | 1 | 0.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 50 |
| speed:TimeoutError | 4 |
| 204:ProxyError | 1 |
| 204:ClientOSError | 1 |
| geo:ProxyError | 1 |
| cn-block:ClientOSError | 1 |
| 204:TimeoutError | 1 |
| cn-block:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 16748 |
| ConnectionRefusedError | 2632 |
| gaierror | 940 |
| OSError | 372 |
| ConnectionResetError | 5 |
| SSRFBlocked | 3 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.937 | prefer | 19 | 1.0 | 382 |
| dragon | 0.888 | prefer | 305 | 0.81 | 45171 |
| tg-oneclickvpnkeys | 0.272 | observe | 3 | 0.667 | 96 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4772 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12090 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8175 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5317 |
| barry-far-vless | 0.255 | observe | 0 | None | 5533 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4427 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| ermaozi-get_subscribe | 0.141 | observe | 1 | 0.0 | 0 | 330 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 10 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 494 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 489 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 372 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 350 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 349 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 341 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 319 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 314 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 238 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 225 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| ermaozi-get_subscribe | 0.0 | 0 | 1 | 1 |
| tg-oneclickvpnkeys | 0.667 | 2 | 1 | 3 |
| dragon | 0.81 | 247 | 58 | 305 |
| ermaozi | 1.0 | 19 | 0 | 19 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 45171 | yes | 8.34 | 0 |
| mheidari-all | 15585 | yes | 6.5 | 0 |
| SoliSpirit-all | 12090 | yes | 2.32 | 0 |
| Surfboard-tg-mixed | 8175 | yes | 4.47 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.42 | 0 |
| barry-far-vless | 5533 | yes | 0.75 | 0 |
| Surfboard-tg-vless | 5317 | yes | 4.0 | 0 |
| 10ium-ScrapeCategorize-Vless | 4772 | yes | 1.7 | 0 |
| mahdibland-V2RayAggregator | 4427 | yes | 3.77 | 0 |
| MatinGhanbari-all-sub | 3997 | yes | 1.47 | 0 |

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
| test_one_timeout | 50 |
| speed | 4 |
| 204 | 3 |
| cn-block | 2 |
| geo | 1 |
