# AutoNodes 每日报告

生成时间：2026-12-06 06:35:40

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 124089 |
| 去重后节点数 | 58819 |
| TCP 可达数 | 3000 |
| 真测通过数 | 86 |
| verified 输出数 | 86 |
| global 输出数 | 89 |
| all 输出数 | 58819 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 21.6 |
| fetch | 8.3 |
| generate | 30.2 |
| geo | 1.6 |
| probe | 117.4 |
| real_test | 56.5 |
| tcp | 198.4 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 3 | 2 | 1 | 66.7% |
| http | 34 | 34 | 0 | 100.0% |
| hysteria2 | 26 | 23 | 3 | 88.5% |
| shadowsocks | 295 | 242 | 53 | 82.0% |
| socks | 1 | 1 | 0 | 100.0% |
| trojan | 2 | 2 | 0 | 100.0% |
| vless | 4 | 1 | 3 | 25.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 49 |
| speed:TimeoutError | 4 |
| geo:ClientOSError | 2 |
| cn-block:ClientOSError | 2 |
| 204:ClientOSError | 1 |
| cn-block:TimeoutError | 1 |
| 204:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 16273 |
| ConnectionRefusedError | 2665 |
| gaierror | 655 |
| OSError | 335 |
| ConnectionResetError | 1 |
| SSRFBlocked | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.993 | prefer | 35 | 1.0 | 501 |
| dragon | 0.897 | prefer | 326 | 0.819 | 45152 |
| Au1rxx-base64 | 0.38 | observe | 2 | 1.0 | 1727 |
| ermaozi-get_subscribe | 0.272 | observe | 1 | 1.0 | 431 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4657 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3999 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11945 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8311 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5438 |
| barry-far-vless | 0.255 | observe | 0 | None | 5652 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-oneclickvpnkeys | 0.132 | observe | 1 | 0.0 | 0 | 116 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 488 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 483 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 366 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 344 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 343 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 335 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 313 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 308 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 232 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 219 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| tg-oneclickvpnkeys | 0.0 | 0 | 1 | 1 |
| dragon | 0.819 | 267 | 59 | 326 |
| ermaozi-get_subscribe | 1.0 | 1 | 0 | 1 |
| Au1rxx-base64 | 1.0 | 2 | 0 | 2 |
| ermaozi | 1.0 | 35 | 0 | 35 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 45152 | yes | 7.89 | 0 |
| mheidari-all | 14828 | yes | 5.3 | 0 |
| SoliSpirit-all | 11945 | yes | 1.65 | 0 |
| Surfboard-tg-mixed | 8311 | yes | 3.87 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.97 | 0 |
| barry-far-vless | 5652 | yes | 1.03 | 0 |
| Surfboard-tg-vless | 5438 | yes | 3.59 | 0 |
| 10ium-ScrapeCategorize-Vless | 4657 | yes | 1.24 | 0 |
| mahdibland-V2RayAggregator | 4412 | yes | 3.18 | 0 |
| MatinGhanbari-all-sub | 3999 | yes | 1.31 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 49 |
| speed | 4 |
| cn-block | 3 |
| geo | 2 |
| 204 | 2 |
