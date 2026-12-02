# AutoNodes 每日报告

生成时间：2026-12-02 01:43:56

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 86/108 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 2/87 |
| 原始节点数 | 125109 |
| 去重后节点数 | 60305 |
| TCP 可达数 | 3000 |
| 真测通过数 | 79 |
| verified 输出数 | 79 |
| global 输出数 | 80 |
| all 输出数 | 60305 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 25.4 |
| fetch | 7.0 |
| generate | 24.3 |
| geo | 1.6 |
| probe | 108.0 |
| real_test | 49.0 |
| tcp | 215.6 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| http | 28 | 28 | 0 | 100.0% |
| hysteria2 | 26 | 24 | 2 | 92.3% |
| shadowsocks | 335 | 301 | 34 | 89.9% |
| socks | 3 | 2 | 1 | 66.7% |
| trojan | 2 | 0 | 2 | 0.0% |
| vless | 23 | 12 | 11 | 52.2% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 26 |
| speed:TimeoutError | 8 |
| geo:ClientOSError | 5 |
| speed:ClientOSError | 4 |
| 204:ClientOSError | 3 |
| 204:TimeoutError | 2 |
| 204:ProxyError | 1 |
| cn-block:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 17915 |
| ConnectionRefusedError | 2630 |
| gaierror | 437 |
| OSError | 320 |
| SSRFBlocked | 2 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.984 | prefer | 27 | 1.0 | 466 |
| dragon | 0.951 | prefer | 386 | 0.873 | 45850 |
| tg-oneclickvpnkeys | 0.362 | observe | 3 | 1.0 | 92 |
| Surfboard-tg-mixed | 0.335 | observe | 1 | 1.0 | 8032 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4883 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11936 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5472 |
| barry-far-vless | 0.255 | observe | 0 | None | 5652 |
| mahdibland-V2RayAggregator | 0.255 | observe | 0 | None | 4461 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 12 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 482 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 477 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 360 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 338 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 337 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 329 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 307 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 302 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 226 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 213 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| xiaoji235-airport-v2ray-all | 0.0 | 0 | 1 | 1 |
| dragon | 0.873 | 337 | 49 | 386 |
| Surfboard-tg-mixed | 1.0 | 1 | 0 | 1 |
| tg-oneclickvpnkeys | 1.0 | 3 | 0 | 3 |
| ermaozi | 1.0 | 27 | 0 | 27 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 45850 | yes | 6.49 | 0 |
| mheidari-all | 15274 | yes | 4.96 | 0 |
| SoliSpirit-all | 11936 | yes | 3.27 | 0 |
| Surfboard-tg-mixed | 8032 | yes | 3.38 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.94 | 0 |
| barry-far-vless | 5652 | yes | 1.67 | 0 |
| Surfboard-tg-vless | 5472 | yes | 3.54 | 0 |
| 10ium-ScrapeCategorize-Vless | 4883 | yes | 1.85 | 0 |
| mahdibland-V2RayAggregator | 4461 | yes | 0.16 | 0 |
| MatinGhanbari-all-sub | 3998 | yes | 1.96 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 低通过率协议
| 协议 | 通过率 |
| --- | --- |
| trojan | 0.0 |

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 26 |
| speed | 12 |
| 204 | 6 |
| geo | 5 |
| cn-block | 1 |
