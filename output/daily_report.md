# AutoNodes 每日报告

生成时间：2026-12-10 13:45:16

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 124818 |
| 去重后节点数 | 59404 |
| TCP 可达数 | 3000 |
| 真测通过数 | 77 |
| verified 输出数 | 77 |
| global 输出数 | 77 |
| all 输出数 | 59404 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 28.3 |
| fetch | 7.2 |
| generate | 23.9 |
| geo | 1.6 |
| probe | 100.3 |
| real_test | 43.2 |
| tcp | 210.1 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 3 | 3 | 0 | 100.0% |
| http | 26 | 26 | 0 | 100.0% |
| hysteria2 | 24 | 20 | 4 | 83.3% |
| shadowsocks | 268 | 213 | 55 | 79.5% |
| socks | 1 | 1 | 0 | 100.0% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 44 |
| speed:TimeoutError | 8 |
| 204:TimeoutError | 3 |
| 204:ProxyError | 2 |
| speed:ClientOSError | 2 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 16810 |
| ConnectionRefusedError | 2588 |
| gaierror | 688 |
| OSError | 365 |
| SSRFBlocked | 4 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.879 | prefer | 297 | 0.801 | 44515 |
| zhangkai | 0.823 | prefer | 16 | 1.0 | 27 |
| ermaozi-get_subscribe | 0.634 | observe | 10 | 1.0 | 371 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4772 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12707 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8288 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5358 |
| barry-far-vless | 0.255 | observe | 0 | None | 5572 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4429 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-ShadowsocksM | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 5 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 495 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 490 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 373 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 351 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 350 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 342 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 320 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 315 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 239 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 226 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.801 | 238 | 59 | 297 |
| ermaozi-get_subscribe | 1.0 | 10 | 0 | 10 |
| zhangkai | 1.0 | 16 | 0 | 16 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44515 | yes | 6.46 | 0 |
| mheidari-all | 16114 | yes | 4.42 | 0 |
| SoliSpirit-all | 12707 | yes | 2.34 | 0 |
| Surfboard-tg-mixed | 8288 | yes | 3.2 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.29 | 0 |
| barry-far-vless | 5572 | yes | 0.55 | 0 |
| Surfboard-tg-vless | 5358 | yes | 2.82 | 0 |
| 10ium-ScrapeCategorize-Vless | 4772 | yes | 1.59 | 0 |
| mahdibland-V2RayAggregator | 4429 | yes | 2.53 | 0 |
| MatinGhanbari-all-sub | 3998 | yes | 1.35 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 44 |
| speed | 10 |
| 204 | 5 |
