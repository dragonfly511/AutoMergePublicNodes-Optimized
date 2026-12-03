# AutoNodes 每日报告

生成时间：2026-12-03 06:41:38

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 85/108 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 2/87 |
| 原始节点数 | 123911 |
| 去重后节点数 | 59639 |
| TCP 可达数 | 3000 |
| 真测通过数 | 81 |
| verified 输出数 | 81 |
| global 输出数 | 82 |
| all 输出数 | 59639 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 30.0 |
| fetch | 5.3 |
| generate | 18.2 |
| geo | 1.5 |
| probe | 108.6 |
| real_test | 56.5 |
| tcp | 183.9 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 6 | 2 | 4 | 33.3% |
| http | 37 | 36 | 1 | 97.3% |
| hysteria2 | 9 | 9 | 0 | 100.0% |
| shadowsocks | 290 | 254 | 36 | 87.6% |
| socks | 1 | 0 | 1 | 0.0% |
| vless | 19 | 3 | 16 | 15.8% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 41 |
| geo:ClientOSError | 6 |
| speed:TimeoutError | 4 |
| cn-block:ClientOSError | 3 |
| speed:ClientOSError | 3 |
| speed:ProxyError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 15021 |
| ConnectionRefusedError | 2873 |
| gaierror | 1629 |
| OSError | 641 |
| SSRFBlocked | 5 |
| ConnectionResetError | 2 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.969 | prefer | 37 | 0.973 | 506 |
| dragon | 0.903 | prefer | 325 | 0.825 | 45407 |
| mheidari-all | 0.335 | observe | 1 | 1.0 | 14961 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4718 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11779 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8004 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5494 |
| barry-far-vless | 0.255 | observe | 0 | None | 5767 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4461 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| tg-proxy_kafee | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 483 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 478 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 361 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 339 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 338 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 330 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 308 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 303 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 227 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 214 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.825 | 268 | 57 | 325 |
| ermaozi | 0.973 | 36 | 1 | 37 |
| mheidari-all | 1.0 | 1 | 0 | 1 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 45407 | yes | 4.8 | 0 |
| mheidari-all | 14961 | yes | 3.66 | 0 |
| SoliSpirit-all | 11779 | yes | 1.83 | 0 |
| Surfboard-tg-mixed | 8004 | yes | 2.42 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.27 | 0 |
| barry-far-vless | 5767 | yes | 1.51 | 0 |
| Surfboard-tg-vless | 5494 | yes | 2.1 | 0 |
| 10ium-ScrapeCategorize-Vless | 4718 | yes | 1.3 | 0 |
| mahdibland-V2RayAggregator | 4461 | yes | 1.01 | 0 |
| MatinGhanbari-all-sub | 3998 | yes | 2.42 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 低通过率协议
| 协议 | 通过率 |
| --- | --- |
| socks | 0.0 |

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 41 |
| speed | 8 |
| geo | 6 |
| cn-block | 3 |
