# AutoNodes 每日报告

生成时间：2026-12-09 03:31:58

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 0/88 |
| 原始节点数 | 124332 |
| 去重后节点数 | 59912 |
| TCP 可达数 | 3000 |
| 真测通过数 | 74 |
| verified 输出数 | 74 |
| global 输出数 | 75 |
| all 输出数 | 59912 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 22.8 |
| fetch | 5.5 |
| generate | 19.1 |
| geo | 1.6 |
| probe | 70.0 |
| real_test | 40.6 |
| tcp | 204.1 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 3 | 3 | 0 | 100.0% |
| http | 38 | 20 | 18 | 52.6% |
| hysteria2 | 24 | 20 | 4 | 83.3% |
| shadowsocks | 16 | 15 | 1 | 93.8% |
| socks | 6 | 1 | 5 | 16.7% |
| vless | 133 | 61 | 72 | 45.9% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 30 |
| speed:status | 24 |
| speed:ClientOSError | 21 |
| geo:ClientOSError | 16 |
| 204:ProxyError | 3 |
| 204:TimeoutError | 1 |
| cn-block:TimeoutError | 1 |
| geo:ProxyError | 1 |
| 204:ClientOSError | 1 |
| cn-block:ProxyError | 1 |
| cn-block:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 16741 |
| ConnectionRefusedError | 2545 |
| gaierror | 741 |
| OSError | 371 |
| SSRFBlocked | 5 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.629 | observe | 180 | 0.55 | 45171 |
| ermaozi | 0.542 | observe | 38 | 0.526 | 429 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4804 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12169 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8356 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5351 |
| barry-far-vless | 0.255 | observe | 0 | None | 5570 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4516 |
| mheidari-all | 0.255 | observe | 0 | None | 15103 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-golestan_vpn | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 12 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 493 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 488 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 371 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 349 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 348 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 340 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 318 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 313 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 237 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 224 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| tg-oneclickvpnkeys | 0.5 | 1 | 1 | 2 |
| ermaozi | 0.526 | 20 | 18 | 38 |
| dragon | 0.55 | 99 | 81 | 180 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 45171 | yes | 5.14 | 0 |
| mheidari-all | 15103 | yes | 2.65 | 0 |
| SoliSpirit-all | 12169 | yes | 1.81 | 0 |
| Surfboard-tg-mixed | 8356 | yes | 2.23 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.33 | 0 |
| barry-far-vless | 5570 | yes | 0.84 | 0 |
| Surfboard-tg-vless | 5351 | yes | 2.77 | 0 |
| 10ium-ScrapeCategorize-Vless | 4804 | yes | 1.52 | 0 |
| mahdibland-V2RayAggregator | 4516 | yes | 0.66 | 0 |
| MatinGhanbari-all-sub | 3997 | yes | 1.39 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| speed | 45 |
| test_one_timeout | 30 |
| geo | 17 |
| 204 | 5 |
| cn-block | 3 |
