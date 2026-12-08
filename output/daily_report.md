# AutoNodes 每日报告

生成时间：2026-12-08 17:59:35

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 123979 |
| 去重后节点数 | 59595 |
| TCP 可达数 | 3000 |
| 真测通过数 | 62 |
| verified 输出数 | 62 |
| global 输出数 | 63 |
| all 输出数 | 59595 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 31.1 |
| fetch | 9.0 |
| generate | 30.6 |
| geo | 1.6 |
| probe | 112.1 |
| real_test | 52.6 |
| tcp | 200.5 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 1 | 1 | 0 | 100.0% |
| http | 17 | 17 | 0 | 100.0% |
| hysteria2 | 22 | 19 | 3 | 86.4% |
| shadowsocks | 264 | 184 | 80 | 69.7% |
| trojan | 3 | 2 | 1 | 66.7% |
| vless | 2 | 2 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 68 |
| speed:TimeoutError | 6 |
| 204:TimeoutError | 4 |
| cn-block:ClientOSError | 3 |
| 204:ProxyError | 2 |
| geo:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 16303 |
| ConnectionRefusedError | 2369 |
| gaierror | 725 |
| OSError | 335 |
| ConnectionResetError | 4 |
| SSRFBlocked | 3 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.87 | prefer | 17 | 1.0 | 384 |
| dragon | 0.79 | prefer | 291 | 0.711 | 44807 |
| mheidari-all | 0.335 | observe | 1 | 1.0 | 15261 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4804 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3999 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12257 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8334 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5244 |
| barry-far-vless | 0.255 | observe | 0 | None | 5458 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4516 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-golestan_vpn | 0.025 | observe | 0 | None | 1 | 0 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 492 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 487 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 370 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 348 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 347 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 339 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 317 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 312 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 236 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 223 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.711 | 207 | 84 | 291 |
| mheidari-all | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 17 | 0 | 17 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44807 | yes | 8.06 | 0 |
| mheidari-all | 15261 | yes | 6.37 | 0 |
| SoliSpirit-all | 12257 | yes | 3.93 | 0 |
| Surfboard-tg-mixed | 8334 | yes | 3.93 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.93 | 0 |
| barry-far-vless | 5458 | yes | 2.36 | 0 |
| Surfboard-tg-vless | 5244 | yes | 4.56 | 0 |
| 10ium-ScrapeCategorize-Vless | 4804 | yes | 2.27 | 0 |
| mahdibland-V2RayAggregator | 4516 | yes | 3.64 | 0 |
| MatinGhanbari-all-sub | 3999 | yes | 2.64 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 68 |
| speed | 6 |
| 204 | 6 |
| cn-block | 3 |
| geo | 1 |
